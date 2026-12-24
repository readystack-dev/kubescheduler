[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fkubescheduler-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/kubescheduler) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/kubescheduler)](https://hub.docker.com/r/readystack/kubescheduler)

# kube-scheduler: ReadyStack build kit

The offline build kit for the Docker image `readystack/kubescheduler:v1.36.6-CE-ubuntu24.04-r11`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v1.36.6-CE-ubuntu24.04-r11](https://github.com/readystack-dev/kubescheduler/releases/tag/v1.36.6-CE-ubuntu24.04-r11)
- Image: [`docker.io/readystack/kubescheduler:v1.36.6-CE-ubuntu24.04-r11`](https://hub.docker.com/r/readystack/kubescheduler/tags), manifest digest `sha256:ca74282cda96be05f3ed31ddfcf301f0b84d8790fff6c4c529b0ed070023a9c4`
- Product page: https://readystack.dev/products/kubescheduler
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=kubescheduler

## The image

One binary per image, as upstream's images: /usr/local/bin/kube-scheduler, started by kubeadm's static Pod manifest /etc/kubernetes/manifests/kube-scheduler.yaml (command: kube-scheduler --kubeconfig=/etc/kubernetes/scheduler.conf ...). The ENTRYPOINT is /go-runner (upstream's kube-log-runner); a Pod command replaces it. In the Kubernetes VM Stack it is mirrored into the local registry as <LOCAL_REGISTRY>/kube-scheduler:v1.36.6 and kubeadm pulls it from there.

## Who uses kube-scheduler and why

Cluster administrators and platform engineers who build and run their own Kubernetes control plane.

kube-scheduler decides where each new pod runs. It filters out nodes that cannot run the pod, scores the rest against resources and constraints such as affinity, and binds the pod to the highest-scoring node.

A typical use: A team deploys a memory-hungry service whose replicas must not share a node. kube-scheduler skips nodes without enough free memory, honours the anti-affinity rule and places each replica on a different suitable node; if no node fits, the pod waits until one does.

From the upstream project's own description: https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/, https://kubernetes.io/docs/reference/command-line-tools-reference/kube-scheduler/.

kube-scheduler is distributed under its upstream licence (Apache-2.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v1.36.6-CE-ubuntu24.04-r11 release](https://github.com/readystack-dev/kubescheduler/releases/tag/v1.36.6-CE-ubuntu24.04-r11): `ReadyStack-kubescheduler-v1.36.6-CE-ubuntu24.04-r11.tar.gz` (505.0 MB), SHA-256 `9a3e520f14c42dbd4e389bf35be15efb943fa1aba3727680de52b07b54643b6e`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-kubescheduler-v1.36.6-CE-ubuntu24.04-r11.rebuild.json.sigstore ReadyStack-kubescheduler-v1.36.6-CE-ubuntu24.04-r11.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-kubescheduler-v1.36.6-CE-ubuntu24.04-r11.tar.gz
cd v1.36.6-CE-ubuntu24.04-r11
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-kubescheduler-v1.36.6-CE-ubuntu24.04-r11.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/kubescheduler/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
