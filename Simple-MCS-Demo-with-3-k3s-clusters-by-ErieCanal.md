Here is the steps on how to setup a 3 k3s clusters demo. It's the demo used for OSM community call Dec 13. Here is the slides : [OSM MCS Demo by ErieCanal Slides](https://docs.google.com/presentation/d/1LrhrtI4Avb5EOvlYeNH3CfwTzrZ2GOir/edit#slide=id.p6)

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

As ErieCanal will install builtin ingress, so we do not install k3s default traefik ingress.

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

Follow instructions from ErieCanal readme(https://github.com/flomesh-io/ErieCanal#installing-the-chart), do helm install on all three clusters:

~~~bash
root@caishu-test3:~# ln -s /etc/rancher/k3s/k3s.yaml ~/.kube/config
root@caishu-test3:~# helm repo add erie-canal https://flomesh-io.github.io/ErieCanal
"erie-canal" has been added to your repositories
root@caishu-test3:~# helm install erie-canal erie-canal/erie-canal --namespace erie-canal --create-namespace --version=0.1.0-alpha.1
NAME: erie-canal
LAST DEPLOYED: Wed Dec 14 06:22:50 2022
NAMESPACE: erie-canal
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
Congratulations! The ErieCanal control plane has been installed in your Kubernetes cluster!
~~~

Confirm all three ErieCanal pods are running(on all three clusters):

~~~bash
root@caishu-test3:~# kubectl get pods -n erie-canal
NAME                                       READY   STATUS    RESTARTS   AGE
erie-canal-repo-78b558c9f8-66nk8           1/1     Running   0          3m2s
erie-canal-manager-845c558489-np6r2        1/1     Running   0          3m2s
erie-canal-ingress-pipy-798c66c595-pw2w5   1/1     Running   0          3m2s
~~~

# Step 3 : Join clusters into ClusterSet

For each of the 3 clusters, create yaml for `cluster` definition. We name them as cluster1.yaml cluster2.yaml cluster3.yaml. Content looks like:

~~~yaml showLineNumbers
apiVersion: flomesh.io/v1alpha1
kind: Cluster
metadata:
  name: cluster1
spec:
  gatewayHost: 10.0.0.8
  gatewayPort: 80
  kubeconfig: |+
    apiVersion: v1
    clusters:
    - cluster:
        certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJkekNDQVIyZ0F3SUJBZ0lCQURBS0JnZ3Foa2pPUFFRREFqQWpNU0V3SHdZRFZRUUREQmhyTTNNdGMyVnkKZG1WeUxXTmhRREUyTnpBNU9EazBOVEF3SGhjTk1qSXhNakUwTURNME5ERXdXaGNOTXpJeE1qRXhNRE0wTkRFdwpXakFqTVNFd0h3WURWUVFEREJock0zTXRjMlZ5ZG1WeUxXTmhRREUyTnpBNU9EazBOVEF3V1RBVEJnY3Foa2pPClBRSUJCZ2dxaGtqT1BRTUJCd05DQUFTU2lLQWMrdmZ6amFxYklJT2pJLzgxdnE4MytKUmhDajB2dzdYVHlSaUMKMnRwT2FJeEsyd2lUazdvc0JQM2lLMytQSEdCNnBJTEVuZnZramlqUlE5T2VvMEl3UURBT0JnTlZIUThCQWY4RQpCQU1DQXFRd0R3WURWUjBUQVFIL0JBVXdBd0VCL3pBZEJnTlZIUTRFRmdRVXcxWSswTE04eXJBNnlDcUVCK1J4CnRPVjZIaGN3Q2dZSUtvWkl6ajBFQXdJRFNBQXdSUUloQUxQUk9XRFJ1ejJmenoxdG1oS1lwa1FmWXZZTlR2aDEKV3l5U2lsOHhLUVFNQWlCUkpxYy9tdC9wdTVEQXVVczc2N3VQdW1tS096eWR4aTBLcE81Wi8zQzQ1UT09Ci0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0K
        server: https://127.0.0.1:6443
      name: default
    contexts:
    - context:
        cluster: default
        user: default
      name: default
    current-context: default
    kind: Config
    preferences: {}
    users:
    - name: default
      user:
        client-certificate-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJrakNDQVRlZ0F3SUJBZ0lJRlhZeHF2cEpQRE13Q2dZSUtvWkl6ajBFQXdJd0l6RWhNQjhHQTFVRUF3d1kKYXpOekxXTnNhV1Z1ZEMxallVQXhOamN3T1RnNU5EVXdNQjRYRFRJeU1USXhOREF6TkRReE1Gb1hEVEl6TVRJeApOREF6TkRReE1Gb3dNREVYTUJVR0ExVUVDaE1PYzNsemRHVnRPbTFoYzNSbGNuTXhGVEFUQmdOVkJBTVRESE41CmMzUmxiVHBoWkcxcGJqQlpNQk1HQnlxR1NNNDlBZ0VHQ0NxR1NNNDlBd0VIQTBJQUJIbHRiNVVrQ09nZ2JKSmUKbWpQRzJ3VE1EU3kxcmNvSG41Uk1ZSDF5Nk5ObytobzNmaitVTDA2Y0hNVTFhUnlBWERjS3NOMndVVDN6bkk3SAowNlo1cXZ1alNEQkdNQTRHQTFVZER3RUIvd1FFQXdJRm9EQVRCZ05WSFNVRUREQUtCZ2dyQmdFRkJRY0RBakFmCkJnTlZIU01FR0RBV2dCUjJXYkpmRmQvcFFVdkZPd3V6OHg3cjdIei8rVEFLQmdncWhrak9QUVFEQWdOSkFEQkcKQWlFQXRMOElkTWFuV21sY0x4WlY2UmtrZytoL1c4ZmdIWVlTcFBwQUFXZndpWlFDSVFDZnQ3L2poeUFDRGFOMAptdFNjcWdkTFY4a2pCTlYvT1E2UlNwY2M2RlNnSmc9PQotLS0tLUVORCBDRVJUSUZJQ0FURS0tLS0tCi0tLS0tQkVHSU4gQ0VSVElGSUNBVEUtLS0tLQpNSUlCZGpDQ0FSMmdBd0lCQWdJQkFEQUtCZ2dxaGtqT1BRUURBakFqTVNFd0h3WURWUVFEREJock0zTXRZMnhwClpXNTBMV05oUURFMk56QTVPRGswTlRBd0hoY05Nakl4TWpFME1ETTBOREV3V2hjTk16SXhNakV4TURNME5ERXcKV2pBak1TRXdId1lEVlFRRERCaHJNM010WTJ4cFpXNTBMV05oUURFMk56QTVPRGswTlRBd1dUQVRCZ2NxaGtqTwpQUUlCQmdncWhrak9QUU1CQndOQ0FBUzVBdG4rRkF5aGM0dVNWRDRucHRzcVFBak9FSVJITGNmY0dxajMvNk9UClZKTVNLRmxlbnluWERqTUtUbjhnd1c2b0VkWFV1c2sremZUQlo0Y2FjYkxKbzBJd1FEQU9CZ05WSFE4QkFmOEUKQkFNQ0FxUXdEd1lEVlIwVEFRSC9CQVV3QXdFQi96QWRCZ05WSFE0RUZnUVVkbG15WHhYZjZVRkx4VHNMcy9NZQo2K3g4Ly9rd0NnWUlLb1pJemowRUF3SURSd0F3UkFJZ1pqdVArWjFmQ2d2bndJNXJZSTNYMlhJYUlEcFNtNmVWCnl4cGtpUEp5RGVvQ0lERXQ0OXVGNFQrczBza3o1clhvcUJ0VWZ5Mmo4MVQxbmk5OFJoVitwOWxQCi0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0K
        client-key-data: LS0tLS1CRUdJTiBFQyBQUklWQVRFIEtFWS0tLS0tCk1IY0NBUUVFSU1zUkgvc2lEa2k1Y2Q4QVNsRWFoMk9VU0NLa3cwa0Y4cm0zbko0ZmNsQkZvQW9HQ0NxR1NNNDkKQXdFSG9VUURRZ0FFZVcxdmxTUUk2Q0Jza2w2YU04YmJCTXdOTExXdHlnZWZsRXhnZlhMbzAyajZHamQrUDVRdgpUcHdjeFRWcEhJQmNOd3F3M2JCUlBmT2Nqc2ZUcG5tcSt3PT0KLS0tLS1FTkQgRUMgUFJJVkFURSBLRVktLS0tLQo=
~~~

`cluster` is a CRD introduced by ErieCanal, it defines a 'Cluster' in a 'ClusterSet'. These concepts is defined in MCS KEP1645 ( https://github.com/kubernetes/enhancements/tree/master/keps/sig-multicluster/1645-multi-cluster-services-api#terminology ). Some explanation here for this yaml:
* line #4 defines cluster name, it should be unique for each k8s cluster inside a ClusterSet
* line #6 is the cluster's ingress hostname or IP. ErieCanal installed a builtin ingress and default port is 80. Behinds the screen, traffic from a service consumer will be route by sidecar outbound  proxy to other cluster's ingress, if service providers are in different cluster
* line #7 is the ingress port, ErieCanal default to 80
* line #9~27 comes from kubeconfig, on k3s host, it's ~/.kube/config . We need to change line #13 to cluster API server address

Double check all three cluster1.yaml cluster2.yaml cluster3.yaml are correct, then apply them on ErieCanal control plane -- it's cluster1. Like this :

~~~bash
root@caishu-test1:~# kubectl apply -f cluster1.yml 
cluster.flomesh.io/cluster1 created
root@caishu-test1:~# kubectl apply -f cluster2.yml 
cluster.flomesh.io/cluster2 created
root@caishu-test1:~# kubectl apply -f cluster3.yml 
cluster.flomesh.io/cluster3 created
~~~

And check & confirm all clusters are correctly managed(run this on cluster1 which is ErieCanal control plane):

~~~bash
root@caishu-test1:~# kubectl get clusters -A
NAME       REGION    ZONE      GROUP     GATEWAY HOST   GATEWAY PORT   MANAGED   MANAGED AGE   AGE
local      default   default   default                  80                                     112m
cluster1   default   default   default   10.0.0.7       80             True      72m           72m
cluster3   default   default   default   10.0.0.9       80             True      5m8s          5m8s
cluster2   default   default   default   10.0.0.8       80             True      5s            5s
~~~

# Step 4 : Install osm-edge

osm-edge(https://github.com/flomesh-io/osm-edge) is a down stream project of osm(https://github.com/openservicemesh/osm), it's use pipy(https://github.com/flomesh-io/pipy) as sidecar proxy instead of Envoy proxy. 

In this MCS demo, osm-edge provides east-west traffic management. osm-edge intercept service-consumer's outbound traffic and route it to local service, or service in other clusters. 