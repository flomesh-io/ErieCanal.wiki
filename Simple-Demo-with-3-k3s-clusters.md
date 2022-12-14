Here is the steps on how to setup a 3 k3s clusters demo. It's the demo used for OSM community call Dec 13.

# Step 1 : Prepare 3 k3s clusters

In this demo, we will use 3 k3s clusters. cluster-1 is for ErieCanal control plane and service-consumer; cluster-2 & cluster-3 are for service-providers. Traffic from service-consumer will be load balanced to cluster-2 & cluster-3 by ErieCanal.

We use three Azure VMs, each runs a single node k3s. Here is how to install k3s on Azure.

~~~bash
root@caishu-test3:~# umount /sys/fs/cgroup/cpu\,cpuacct 
root@caishu-test3:~# curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--disable traefik" sh -s -
[INFO]  Finding release for channel stable
[INFO]  Using v1.25.4+k3s1 as release
[INFO]  Downloading hash https://github.com/k3s-io/k3s/releases/download/v1.25.4+k3s1/sha256sum-amd64.txt
[INFO]  Downloading binary https://github.com/k3s-io/k3s/releases/download/v1.25.4+k3s1/k3s
[INFO]  Verifying binary download
[INFO]  Installing k3s to /usr/local/bin/k3s
[INFO]  Skipping installation of SELinux RPM
[INFO]  Creating /usr/local/bin/kubectl symlink to k3s
[INFO]  Creating /usr/local/bin/crictl symlink to k3s
[INFO]  Creating /usr/local/bin/ctr symlink to k3s
[INFO]  Creating killall script /usr/local/bin/k3s-killall.sh
[INFO]  Creating uninstall script /usr/local/bin/k3s-uninstall.sh
[INFO]  env: Creating environment file /etc/systemd/system/k3s.service.env
[INFO]  systemd: Creating service file /etc/systemd/system/k3s.service
[INFO]  systemd: Enabling k3s unit
Created symlink /etc/systemd/system/multi-user.target.wants/k3s.service → /etc/systemd/system/k3s.service.
[INFO]  systemd: Starting k3s
~~~ 

Check k3s status:
~~~bash
root@caishu-test3:~# kubectl get pods -A
NAMESPACE     NAME                                      READY   STATUS    RESTARTS   AGE
kube-system   local-path-provisioner-79f67d76f8-fpg8s   1/1     Running   0          23m
kube-system   coredns-597584b69b-s66hk                  1/1     Running   0          23m
kube-system   metrics-server-5c8978b444-t2drg           1/1     Running   0          23m
root@caishu-test3:~# kubectl get nodes -A
NAME           STATUS   ROLES                  AGE   VERSION
caishu-test3   Ready    control-plane,master   24m   v1.25.4+k3s1
~~~

# Step 2 : Install ErieCanal to the 3 clusters

