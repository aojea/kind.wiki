Dynamic volume provisioning in kind is being discussed in https://github.com/kubernetes-sigs/kind/issues/118

A provisional solution is using rancher local-path-provisioner:

https://github.com/kubernetes-sigs/kind/issues/118#issuecomment-465988212

An alternative is using an NFS provisioner, but it requires having a kernel version on the host +4.16, more details here:

https://github.com/kubernetes-sigs/kind/issues/118#issuecomment-525457384
