Before you continue with the installation process you should be aware of a few prerequisites. 

### Prerequisites
- Must have go installed properly
- Must be on MacOSX or Linux (Sorry Windows)

## Preparing our environment

Before we begin installing all of our dependencies we'll want to clone the repo down.

```
$ git clone git@github.com:skeswa/gophr.git
```

## Installing binaries 

### Install the gophrctl binary

Our environment is based around kubernetes in both production and dev. So there are a few dependencies you will need before continuing. 

### Installing Kubectl

This provides us with the `kubectl` binary that our dev environment will use to manage pod replication and cycling.

Download kubectl from the Kubernetes release artifact site with the curl tool.

#### Download kubectl Linux binary
```sh
$ curl -O https://storage.googleapis.com/kubernetes-release/release/v1.3.4/bin/linux/amd64/kubectl
On an OS X workstation, replace linux in the URL above with darwin:
```

#### Download kubectl MacOSX binary
```sh
$ curl -O https://storage.googleapis.com/kubernetes-release/release/v1.3.4/bin/darwin/amd64/kubectl
After downloading the binary, ensure it is executable and move it into your PATH:
```

#### Permissions and Moving Binary to /bin
```sh
$ chmod +x kubectl
$ mv kubectl /usr/local/bin/kubectl
```

### Install Minikube

Minikube is what lets us actually create a Kubernetes cluster locally and with ease. It provides a `minikube` binary that makes the process very simple and easy.

```
$ install minikube
```