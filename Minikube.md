Minikube uses [libmachine](https://github.com/docker/machine/tree/master/libmachine) for provisioning VMs. For more information about minikube, see the [proposal](https://git.k8s.io/community/contributors/design-proposals/local-cluster-ux.md).

## Install Minikube

Install libmachine driver plugin for [xhyve](https://github.com/mist64/xhyve) native macOS Hypervisor:

```
$ brew install docker-machine-driver-xhyve
$ sudo chown root:wheel $(brew --prefix)/opt/docker-machine-driver-xhyve/bin/docker-machine-driver-xhyve
$ sudo chmod u+s $(brew --prefix)/opt/docker-machine-driver-xhyve/bin/docker-machine-driver-xhyve
```

Install `kubectl` and enable shell autocompletion:

```
$ brew install kubernetes-cli
$ grep ^plugins ~/.zshrc
plugins=(git kubectl)
```

Install `minikube`:

```
$ brew cask install minikube

```

## Quickstart

## Reusing the Docker daemon

## Managing your Cluster

## Interacting with Cluster

## Networking

## Persistent Volumes

## Mounted Host Folders

## Private Container Registries

---

- [Install Minikube](https://kubernetes.io/docs/tasks/tools/install-minikube/)
- [Running Kubernetes Locally via Minikube](https://kubernetes.io/docs/getting-started-guides/minikube/)