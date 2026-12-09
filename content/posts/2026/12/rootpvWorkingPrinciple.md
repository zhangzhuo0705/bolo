---
title: "RootPV 工作原理"
date: 2026-12-09T17:49:19+08:00
draft: false
description: "分析 RootPV 如何通过准入 Webhook、RuntimeClass 和容器运行时，将容器根目录可写层持久化到 PVC。"
cover: "https://b3logfile.com/bing/20201207.jpg?imageView2/1/w/960/h/540/interlace/1/q/100"
categories: ["Kubernetes"]
tags: ["Kubernetes", "RootPV", "PVC", "containerd"]
toc: true
---

在 Kubernetes 中，给容器挂一个 PVC 很常见。但如果程序把文件写在容器根目录，例如 `/opt/app/config.json`，Pod 删除后再建，这些修改通常不会跟着回来。PVC 只能保存挂载点里的数据，容器自身的可写层仍随容器消失。

RootPV 解决的正是这个问题：**镜像只读层继续由容器运行时管理，根目录的可写层放进 PVC**。新容器再次使用同一 PVC 时，运行时把旧可写层叠回镜像层之上。下面沿着一次 Pod 创建过程看它如何接入 Kubernetes。运行时细节以 containerd、overlayfs 和 runc-v2 为例。

## 先看普通容器的根目录

以 containerd 的 overlayfs snapshotter 为例，容器看到的 `/` 由镜像只读层和一个可写层组合而成：

```text
容器的 /
  ├─ lowerdir：镜像的只读层，由 containerd 管理
  └─ upperdir：本次容器的可写增量
```

应用在 `/` 下新建文件、修改配置或删除镜像中的文件，变化会记录在 `upperdir`。通常这个可写层与容器生命周期绑定。RootPV 保留原有的镜像层管理方式，只改变 `upperdir` 和 OverlayFS 所需的 `workdir` 的位置：

```text
容器的 /
  = OverlayFS(
      lowerdir = containerd 镜像快照,
      upperdir = <PVC>/<rootfs-path>/upper,
      workdir  = <PVC>/<rootfs-path>/work
    )

<PVC>/<rootfs-path>/meta  保存基础镜像和生命周期元数据
```

因此，PVC 保存的是根目录的**增量**，而非完整镜像。RootPV 不制作镜像，也不替代应用数据备份。[RootPV 项目说明](https://gitcode.com/openFuyao/rootpv/tree/master)

## 一个 Pod 创建时，发生了什么

RootPV 不是单独的存储驱动。它在 Kubernetes 准入、调度、kubelet 挂载和容器运行时四个环节之间传递信息：

```text
提交带 RootPV 注解的 Pod
  ↓
API Server 调用 RootPV Webhook：校验声明、注入 PVC anchor、选择 RuntimeClass
  ↓
Scheduler 将 Pod 放到有对应 RootPV adapter 的节点
  ↓
Kubelet 经 CSI/存储驱动挂载 PVC；containerd 准备镜像快照
  ↓
RootPV runtime adapter 与节点代理协作，准备 PVC 上的 upper/work
  ↓
OverlayFS 组合容器根目录；真实 OCI runtime 启动容器
```

先从用户提交的 Pod 看起。下面是简化示例；PVC `rootpv-data` 需要事先创建：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: rootpv-demo
  annotations:
    openfuyao.cn/persistent-rootfs: "true"
    openfuyao.cn/rootfs-container: app
    openfuyao.cn/rootfs-volume: rootfs-data
    openfuyao.cn/rootfs-path: containers/app
    openfuyao.cn/rootfs-base-image-policy: Strict
spec:
  containers:
    - name: app
      image: ubuntu:24.04
      command: ["sleep", "3600"]
  volumes:
    - name: rootfs-data
      persistentVolumeClaim:
        claimName: rootpv-data
```

这里的 `rootfs-volume` 是 **Pod volume 名**，`rootfs-path` 是 **PVC 内的相对目录**。后者最终包含 `upper`、`work` 和 `meta`，并不是容器里的挂载路径。将来重建 Pod 时，需要复用同一 PVC 和同一 `rootfs-path`，才能找到原来的可写层。`Strict` 策略会检查基础镜像身份，避免旧写层与不兼容的新镜像混用。[官方 Pod 示例](https://gitcode.com/openFuyao/rootpv/blob/master/README.md)

### Webhook 为什么要注入一个只读挂载

API Server 将 Pod 交给 RootPV 的 Mutating 和 Validating Webhook。Webhook 校验目标容器与 PVC 声明，并在最终 Pod 中给目标容器增加一个只读的 **PVC anchor**。它还会设置 RootPV RuntimeClass、节点选择条件，以及供节点侧核对的 adapter 和配置注解。[部署指南](https://gitcode.com/openFuyao/rootpv/blob/master/docs/user-guide/deployment.md)

anchor 容易引起误解。它只用于让 kubelet 挂载 PVC，并让 RootPV 找到该卷在宿主机上的真实路径；**anchor 本身不是 `/`**。例如，目标容器会得到一个类似 `/var/run/rootpv/rootfs-anchor/rootfs-data` 的只读挂载，`subPathExpr` 还会将 Pod 名和容器名纳入路径。提交 Pod 时通常只写 `volumes`，这个 `volumeMount` 由 Webhook 注入。

这也解释了为什么不应把同一个 backing PVC 整体挂到应用的 `/data`：应用可能直接碰到 `upper/work/meta`，破坏 RootPV 管理的状态。确实需要应用数据卷时，另行声明。[官方挂载说明](https://gitcode.com/openFuyao/rootpv/blob/master/README.md)

### RuntimeClass 如何把 Pod 送到正确节点

RuntimeClass 将 Pod 的 `runtimeClassName` 映射为容器运行时 handler。RootPV 根据原始运行时生成对应的 RuntimeClass，并通过节点标签约束调度。节点上的 `persistent-rootfsd` 以 DaemonSet 运行，发现可用 adapter、发布节点能力、管理 PVC 挂载与单写者租约。安装过程还会在选定节点安装 wrapper 或 shim，并配置 containerd handler。[Chart 配置说明](https://gitcode.com/openFuyao/rootpv/blob/master/charts/rootpv/README.md)

以 runc-v2 为例，containerd 仍使用 `io.containerd.runc.v2`，但 RootPV handler 的 `BinaryName` 指向 `rootfs-runtime-wrapper`。wrapper 在调用真正的 runc 前准备持久化根目录。镜像层仍由 containerd snapshotter 提供，PVC 仍由 kubelet 与 CSI 挂载；RootPV 并未替换这些组件。[项目架构](https://gitcode.com/openFuyao/rootpv/tree/master)

## Pod 重建时，哪些东西必须保持一致

重建不是把旧 Pod 原封不动搬回来。新 Pod 要重新经过 Webhook、Scheduler、kubelet 和运行时创建流程；只要引用原 PVC、使用相同 `rootfs-path`，且基础镜像检查通过，就能重新组合之前的可写层。Pod UID 和节点上的临时运行状态可以改变，持久内容依赖 PVC。

RootPV 还用单写者租约避免两个活动实例同时写同一持久根目录。PVC 的 `ReadWriteOnce` 限制与目录级租约处在不同层次，不能只凭 RWO 判断某个 `rootfs-path` 没有并发写入。[项目架构](https://gitcode.com/openFuyao/rootpv/tree/master)

这里有几个实际边界：删除 PVC 会失去 backing 数据；更换镜像可能被 `Strict` 策略拒绝；存储后端必须支持 OverlayFS 对 `upper/work` 的要求。部署指南建议使用 Filesystem + ReadWriteOnce，并验证实际文件系统能力。RootPV 也有 Kata、gVisor 和 CRI-O 等适配路径，但它们的接入点不同，不能直接照搬本文的 runc-v2 配置。[部署与兼容说明](https://gitcode.com/openFuyao/rootpv/blob/master/docs/user-guide/deployment.md)

## 最后

理解 RootPV，关键是分清两条路径：**Kubernetes 和 CSI 负责把 PVC 挂到节点，容器运行时负责把镜像层与 PVC 上的可写层组合成 `/`**。Webhook 与 RuntimeClass 把这两条路径接起来，节点代理管理挂载解析、元数据和单写者租约。这样，Pod 可以被重新创建，根目录的可写增量仍留在 PVC 中。

参考资料：[RootPV README](https://gitcode.com/openFuyao/rootpv/tree/master) · [部署指南](https://gitcode.com/openFuyao/rootpv/blob/master/docs/user-guide/deployment.md) · [Helm Chart 说明](https://gitcode.com/openFuyao/rootpv/blob/master/charts/rootpv/README.md)
