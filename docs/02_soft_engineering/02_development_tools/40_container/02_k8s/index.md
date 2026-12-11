+++
title = "Kubernetes"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 2
bookCollapseSection = false
+++

kubernetes, 简称k8s <br/>

<!--more-->


## k8s概念 {#k8s概念}

1.  namespace 在所有抽象层之前 <br/>
    
    ```text
    kubectl delete namespace <namespace-name>
    删除namespace会删除namespace下面所有的资源, 比如deployment,pods,svc等等
    ```
    
    -n xx              -- 使用xx命名空间 <br/>
    --all-namespaces   -- 显示所有的命名空间 <br/>
    ```text
    kubectl get namespaces
    ```
    
    ```text
    kubectl delete pod <pod-name> --force -n xx
    ```
2.  各种概念 <br/>
    -   cluster 即k8s集群 <br/>
    -   master  控制节点 <br/>
    -   node    工作节点 <br/>
    
    -   Namespace <br/>
    -   CustomResourceDefinition 自定义类型资源crd <br/>
    -   service <br/>
    -   deployment -- rc -- pods <br/>
    -   ingress <br/>

---


## kubernetes 创建集群 {#kubernetes-创建集群}

---


### 安装 {#安装}

```text
# 大多数 Pod 网络都需要
CNI_VERSION="v0.8.2"
ARCH="amd64"
sudo mkdir -p /opt/cni/bin
curl -L "https://github.com/containernetworking/plugins/releases/download/${CNI_VERSION}/cni-plugins-linux-${ARCH}-${CNI_VERSION}.tgz" | sudo tar -C /opt/cni/bin -xz
```

```text
# kubeadm/kubelet 容器运行时接口（CRI）所需
DOWNLOAD_DIR=/usr/local/bin
sudo mkdir -p $DOWNLOAD_DIR
CRICTL_VERSION="v1.17.0"
ARCH="amd64"
curl -L "https://github.com/kubernetes-sigs/cri-tools/releases/download/${CRICTL_VERSION}/crictl-${CRICTL_VERSION}-linux-${ARCH}.tar.gz" | sudo tar -C $DOWNLOAD_DIR -xz
```

```text
#RELEASE="$(curl -sSL https://dl.k8s.io/release/stable.txt)"
RELEASE=v1.22.3
ARCH="amd64"
cd $DOWNLOAD_DIR
sudo curl -L --remote-name-all https://storage.googleapis.com/kubernetes-release/release/${RELEASE}/bin/linux/${ARCH}/{kubeadm,kubelet,kubectl}
sudo chmod +x {kubeadm,kubelet,kubectl}

# 添加kubelet系统服务
RELEASE_VERSION="v0.4.0"
curl -sSL "https://raw.githubusercontent.com/kubernetes/release/${RELEASE_VERSION}/cmd/kubepkg/templates/latest/deb/kubelet/lib/systemd/system/kubelet.service" | sed "s:/usr/bin:${DOWNLOAD_DIR}:g" | sudo tee /etc/systemd/system/kubelet.service
sudo mkdir -p /etc/systemd/system/kubelet.service.d
curl -sSL "https://raw.githubusercontent.com/kubernetes/release/${RELEASE_VERSION}/cmd/kubepkg/templates/latest/deb/kubeadm/10-kubeadm.conf" | sed "s:/usr/bin:${DOWNLOAD_DIR}:g" | sudo tee /etc/systemd/system/kubelet.service.d/10-kubeadm.conf

# 激活并启动kubelet
systemctl enable --now kubelet
```

---


### 环境配置 {#环境配置}

```text
# 加载模块
sudo modprobe br_netfilter

#
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
br_netfilter
EOF

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF

sudo sysctl --system
```

```text
控制平面节点
协议	方向	端口范围	作用	使用者
TCP	入站	6443	Kubernetes API 服务器	所有组件
TCP	入站	2379-2380	etcd 服务器客户端 API	kube-apiserver, etcd
TCP	入站	10250	Kubelet API	kubelet 自身、控制平面组件
TCP	入站	10251	kube-scheduler	kube-scheduler 自身
TCP	入站	10252	kube-controller-manager	kube-controller-manager 自身

工作节点
协议	方向	端口范围	作用	使用者
TCP	入站	10250	Kubelet API	kubelet 自身、控制平面组件
TCP	入站	30000-32767	NodePort 服务†	所有组件
```

```text
# 查看需要下载哪些
kubeadm config images list

# 替换为mirror-images
kubeadm config images list |grep -v 'coredns' |sed -e 's/^/docker pull /g' -e 's#k8s.gcr.io#docker.io/clay2019#g' |sh -x
kubeadm config images list |grep 'coredns'    |sed -e 's/^/docker pull /g' -e 's#k8s.gcr.io#docker.io#g' -e 's#:v#:#g' |sh -x

kubeadm config images list |grep -v 'coredns' |sed -e 's/^/docker pull /g' -e 's#k8s.gcr.io#docker.io/clay2019#g' |sh -x
docker images |grep clay2019 |awk '{print "docker tag ",$1":"$2,$1":"$2}' |sed -e 's#clay2019#k8s.gcr.io#2' |sh -x
docker images |grep clay2019 |awk '{print "docker rmi ", $1":"$2}' |sh -x
```

---


### kubeadm init 配置 {#kubeadm-init-配置}

```text
kubeadm的配置文件 kubeadm --config中指定的那个, 会覆盖kubelet等组件的默认行为!!!
```

```text
# 查看kubeadm init-defaults
kubeadm config print init-defaults --component-configs KubeProxyConfiguration,KubeletConfiguration > kubeadm.yaml

# 有时候 kubeadm init 与 kubeadm init --config kubeadm.yaml 使用的镜像并不相同
# 比如我遇到的kubeadm init使用的是v1.22.3, 但是其init-defaults输出的kubeadm.yaml中的images为v1.22.0!! 需要注意
```

配置完成之后, 使用 kubeadm init --config xx.yaml来创建master <br/>
也可以使用kubeadm init默认安装 <br/>
如果kubelet没有启动, 修改下kubelet的配置文件, 重新启动即可 <br/>

---


### 网络插件安装 {#网络插件安装}

kubectl get nodes中发现Node的STATUS为NotReady, 需要安装网络插件. <br/>
如果没有安装网络插件, pods/coredns的状态为pending <br/>
这里选的是calico, 详见calico安装 <br/>

---


## kubernetes 配置集群的 {#kubernetes-配置集群的}

主要配置deployment 与 service <br/>
deployment会创建rc, rc会创建pod <br/>

```text
# 1.写deployment
kubectl create deployment alpine --image=alpine
# 2.执行
kubectl expose deployment/alpine --name=apine-svc --port=80 --type=NodePort
# 3.查看是否成功
kubectl get pods #视情况 加namespace
# 4.如果报错, 查看具体错误
kubectl describe pods <pod-name>
```

---


## 工具    - kubeadm {#工具-kubeadm}

集群创建工具 <br/>

1.  kubeadm init <br/>
2.  kubeadm reset <br/>
    需要重新init的时候, 先执行reset <br/>
3.  kubeadm config print init-default <br/>
    ```text
    kubeadm config print init-defaults --component-configs KubeProxyConfiguration,KubeletConfiguration > kubeadm.yaml
    ```

---


## 工具    - kubectl {#工具-kubectl}

集群管理工具 <br/>

```text
使用kubectl必须配置kubeconfig文件
放到~/.kube/config中 或者 使用 --kubeconfig来指定
```

```text
## kubectl 在 $HOME/.kube 目录中查找一个名为 config 的配置文件
## 你可以通过设置 KUBECONFIG 环境变量或设置 --kubeconfig 参数来指定其它 kubeconfig 文件
cp -i /etc/kubernetes/admin.conf ~/.kube/config

# 检查是否正常
kubectl cluster-info
```

---


### 常用命令 {#常用命令}

kubectl cmd type <br/>

cmd: <br/>
  get <br/>
  describe <br/>

type: <br/>
  node <br/>
  namespace <br/>
  deployment <br/>
  pod <br/>

---


### 常用命令2 {#常用命令2}

```text
# 转发monitoring/svc=prometheus-k8s的端口9090到 localhost的9000
# 如果不写9000:9090, 只写9090, 表示转发svc的9090到 localhost的9090
kubectl -n monitoring port-forward svc/prometheus-k8s 9000:9090

# 其输出如下
Forwarding from 127.0.0.1:9000 -> 9090
Forwarding from [::1]:9000 -> 9090
# 看上面的输出, 我们知道, 这个端口转发只对localhost生效, 外部网络无法访问
# 如果想从外部可以访问, 我们可以使用nginx反向代理, 转发remote-port到9000
# ingress同样的道理
```

---


## 工具    - kubelet {#工具-kubelet}

work-node 运行需要, master不建议运行 <br/>
配置文件在/var/lib/kubelet/config.yaml <br/>
如果遇到cgroup错误, 可以修改--cgroup-driver=cgroupfs, 然后重新启动kubelet <br/>

systemctl daemon-reload <br/>
systemctl enable kubelet <br/>

systemctl status kubelet <br/>

```text
root@ubt:/home/dev_wangchengqing# kubectl get nodes
NAME   STATUS     ROLES    AGE     VERSION
ubt    NotReady   <none>   3h21m   v1.22.3
# NotReady 是因为还没有部署网络插件
```

---


## 插件    - calico {#插件-calico}

```text
# 1.node节点数小于50的配置文件; 如果node节点数大于50, 请参考官网
curl https://docs.projectcalico.org/manifests/calico.yaml -O

# 2.如果本地地址在192.168.0.0/16, 需要设置calico的ip地址
#  修改 CALICO_IPV4POOL_CIDR的value的值即可

# 3.执行插件的安装
kubectl apply -f calico.yaml

# 4. 确认是否安装成功
kubectl get pods --all-namespaces
# coredns 会在网络插件安装成功之后启动 Pending -> Running
# 同时kubectl get nodes中的 STATUS会变为Ready
```

---


## 插件    - ingress-nginx {#插件-ingress-nginx}

```text
# 下载yaml
curl -L  https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.0.4/deploy/static/provider/cloud/deploy.yaml > ingress-nginx.yaml

# 修改yaml中的mirror
sed -i 's#k8s.gcr.io/ingress-nginx#docker.io/clay2019#g' ingress-nginx.yaml

# 部署ingress-nginx
kubectl apply -f ${ingress-n-yaml}

# 查看是否安装成功
kubectl get pods -n ingress-nginx
```

```text
# 1. 查看已有的ingress
kubectl get ingress
# 不确定是否有用的时候, 可以 kubectl describe ingress <ingress-name>

# 2. 编写ingress.yaml
## 编写的时候注意 backend的命名空间

# 3. apply
kubectl apply -f ingress.yaml

# 4. check 查看是否正常
kubectl describe ingress <ingress-name>
```

```text
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: test
  namespace: monitoring
  # 需要增加annotations字段的内容, 否则会提示404, 不知道为什么
  annotations:
    ingress.kubernetes.io/rewrite-target: /
    kubernetes.io/ingress.class: nginx
spec:
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: prometheus-k8s
            port:
              number: 9090

```

```text
# 当ingress-controller与ingress-rule正确部署之后
# 查看一下ingess-controller命名空间下的svc, 获取到port
kubectl get svr -n ingress-nginx

# 输出如下
root@ubt:/home/dev_wangchengqing# kubectl get svc -n ingress-nginx
NAME                                 TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
ingress-nginx-controller             LoadBalancer   10.108.147.62   <pending>     80:31468/TCP,443:31055/TCP   61m
ingress-nginx-controller-admission   ClusterIP      10.107.83.233   <none>        443/TCP                      61m

# A为ingress-controller所在的机器的ip地址
# 从输出中可以看到, ingress-controller的svc把自身80端口映射到了31468端口 (31468端口由kube-proxy监听)
# 因此我们访问A:31468, 会访问到ingress-controller的10.108.147.62:80
# 然后ingress-controller 会根据 ingress-rule把我们的转发, 下发到不同的backends service
```

---


### 命名空间问题 {#命名空间问题}

Now, Ingress Controller can be deployed in any namespace and is, in fact, <br/>
usually deployed in a namespace separate from your app services. <br/>
It can out-of-the-box see Ingress rules in all namespaces in the cluster and will pick them up. <br/>

The Ingress rules, however, must reside in the namespace where the app that they configure reside. <br/>

ingress-controller常常有独立的namespace. 其可以获取所有namespaces中的ingress-rule <br/>
ingress-rule,     需要与backend保持同一个namespace <br/>

---


### <span class="org-todo todo TODO">TODO</span> ingress-rule配置问题 {#ingress-rule配置问题}

```text
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: test
  namespace: monitoring
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: grafana
            port:
              number: 3000
```

如果path配置了/app, curl ip:port/app的时候确实可以拉取到&lt;herf/&gt; 但是进不去 <br/>
如果path配置了/   , crul ip:port    的时候就是正常的 <br/>

猜测原因 <br/>
当配置为/app的时候, 访问ip:port/app时候, 会被重定向为 backend:port/xxx <br/>
xxx一般为backend service对外提供的, 比如 prometheus的为<http://mytest.com/login> <br/>
这时候url在client被修改为ip:port/login <br/>
但是在ingress-rule中并没有对ip:port/login的处理规则, 因此提示404 <br/>

解决方法 <br/>
暂时回避了该问题, 使用多个host 取代 &lt;单host+ 多path&gt;的方式 <br/>

```text
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: test
  namespace: monitoring
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: g.mytest.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: grafana
            port:
              number: 3000
  - host: p.mytest.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: prometheus-k8s
            port:
              number: 9090

```

---


## 监控 {#监控}

使用grafana + prometheus来监控k8s <br/>
使用kube-prometheus来配置监控系统 <br/>

---


### 安装 {#安装}

1.  替换被墙的镜像的源 <br/>
    \*-deployment.yaml中搜索image关键字, 可以看到需要下载那些镜像 <br/>
    具体的文件有 <br/>
    -   blackbox-exporter-deployment.yaml <br/>
    -   grafana-deployment.yaml <br/>
    -   kube-state-metrics-deployment.yaml   包含k8s.gcr.io中的镜像, 需要提前替换 <br/>
    -   prometheus-adapter-deployment.yaml   包含k8s.gcr.io中的镜像, 需要提前替换 <br/>
    -   prometheus-prometheus.yaml           prometheus镜像 <br/>
2.  修改kubelet configuration <br/>
    
    ```text
    cat /var/lib/kubelet/config.yaml查看
    ```
    
    -   set config.yaml authentication.webhook.enabled to true. <br/>
    
    或者 kubelet --authentication-token-webhook=true <br/>
    
    -   set config.yaml  authorization.mode to Webhook. <br/>
    
    或者 kubelet --authorization-mode=Webhook <br/>
3.  kubectl create -f manifests/setup <br/>
4.  等待下面的镜像下载完成 <br/>
    -   quay.io/brancz/kube-rbac-proxy <br/>
    -   quay.io/prometheus-operator/prometheus-operator <br/>
5.  ~~until kubectl get servicemonitors --all-namespaces ; do date; sleep 1; echo ""; done~~ <br/>
    官方该命令只是确保 kubectl create -f manifests/setup执行完毕, 没有实际意义 <br/>
6.  kubectl create -f manifests/ <br/>
    
    ```text
    查看images镜像 和 kubectl get pods -n monitoring查看安装进度
    ```
7.  卸载kube-prometheus <br/>
    ```text
    kubectl delete --ignore-not-found=true -f manifests/ -f manifests/setup
    
    # 对于某些无法卸载的, 可以使用强制卸载
    kubectl delete pod -n monitoring <pod-name> --force
    ```

---


### grafana dashboard配置 {#grafana-dashboard配置}

使用kube-prometheus安装完成之后, 默认的dashboards在defalut目录下, <br/>
包含了alertmanager, kubenets,node-export, prometheus等各种dashboard信息, 以及足够使用 <br/>

---


### 报警配置 {#报警配置}

---


## kubernetes 错误排查 {#kubernetes-错误排查}

1.  首先确认master节点是否安装成功 <br/>
    ```text
    # 查看kube-apiserver, kube-controller-manager, kube-scheduler, etcd, pause服务
    #kubectl get pods -n kube-system # -n表示namespace
    kubectl get pods --all-namespaces  # 查看所有namespace的pods信息
    # coredns为pending是正常的, 其在等待CNI网络插件
    ```
2.  再确认node节点是否成功 <br/>
    ```text
    kubectl get nodes
    kubectl get nodes -o wide #获取更详细信息
    # Node状态为NotReady是正常的, 其在等待CNI网络插件
    ```

---


## Q&amp;A {#q-and-a}

1.  node的状态显示为NotReady <br/>
    ```text
    #
    kubectl get nodes
    # 显示STATUS为notReady
    ```
    
    ```text
    # 1. 先查看node上的kubelet是否启动
    systemctl status kubelet
    #如果未启动或者报错, 重启kubelet, systemctl restart kubelet
    
    # 2. 再看网络插件(CNI插件)是否安装
    kubectl get pods --all-namespaces
    ```
2.  kubelet 找不到node <br/>
    ```text
    journalctl -xeu kubelet
    Nov 05 17:22:16 ubt kubelet[775493]: E1105 17:22:16.246230  775493 kubelet.go:2412] "Error getting node" err="node \"node\" not found"
    ```
    
    ```text
    # kubeadm init --config kubeadm.yaml的 kubeadm.yaml中修改nodeRegistration.name为 执行机的hostname
    nodeRegistration:
    criSocket: /var/run/dockershim.sock
    imagePullPolicy: IfNotPresent
    name: k8s-m1 # 修改为执行节点的hostname，不然会提示找不到node
    taints: null
    ```
    
    ```text
    localAPIEndpoint:
      advertiseAddress: 1.2.3.4 #修改为master机器的ip
      bindPort: 6443
    ```
3.  kubelet 提示cgroup错误 <br/>
    ```text
    # kubeadm init --config kubeadm.yaml的 kubeadm.yaml中修改nodeRegistration.name为 执行机的hostname
    # cgroupDriver: systemd  -- 这里暂时不知道什么意思, 修改为cgroupfs
    cgroupDriver: cgroupfs
    ```
4.  pod启动失败: had taint {node-role.kubernetes.io/master: }, that the pod didn't tolerate. <br/>
    ```text
    root@ubt:/home/dev_wangchengqing# kubectl describe pods alpine-6b967c77f7-9rvv2
    Name:           alpine-6b967c77f7-9rvv2
    Namespace:      default
    Priority:       0
    Node:           <none>
    Labels:         app=alpine
                    pod-template-hash=6b967c77f7
    Annotations:    <none>
    Status:         Pending
    IP:
    IPs:            <none>
    Controlled By:  ReplicaSet/alpine-6b967c77f7
    Containers:
      alpine:
        Image:        alpine
        Port:         <none>
        Host Port:    <none>
        Environment:  <none>
        Mounts:
          /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-kwqhc (ro)
    Conditions:
      Type           Status
      PodScheduled   False
    Volumes:
      kube-api-access-kwqhc:
        Type:                    Projected (a volume that contains injected data from multiple sources)
        TokenExpirationSeconds:  3607
        ConfigMapName:           kube-root-ca.crt
        ConfigMapOptional:       <nil>
        DownwardAPI:             true
    QoS Class:                   BestEffort
    Node-Selectors:              <none>
    Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                                 node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
    Events:
      Type     Reason            Age                  From               Message
      ----     ------            ----                 ----               -------
      Warning  FailedScheduling  29s (x3 over 2m51s)  default-scheduler  0/1 nodes are available: 1 node(s) had taint {node-role.kubernetes.io/master: }, that the pod didn't tolerate.
    ```
    
    ```text
    # 因为 master 节点同时当 node 节点用，需要把 master 标签和污点去掉，默认 master 无法调度
    # 去除master标签
    kubectl label node ubt node-role.kubernetes.io/master-
    # 去除污点(无法调用schedule)
    kubectl taint node ubt node-role.kubernetes.io/master:NoSchedule-
    ```
5.  ingress-nginx提示404 <br/>
    -   确定ingress-controler启动 <br/>
        
        ```text
        kubectl get svc -n ingress-nginx
        ```
    -   确定ingress-rule配置正确 <br/>
        
        ```text
        kubectl describe ingress -n ingress-nginx <ingress-name>
        重点查看annotations的配置
        必须配置kubernetes.io/ingress.class: nginx
        必须配置ingress.kubernetes.io/rewrite-target: /
        ```
    -   确定访问的方式正确 <br/>
        
        1.  确定backend的pod-ip:port可以访问 <br/>
        
        ```text
        此处的port为backend自己的port(即backend所在的svc的port, backend pod是没有端口的?? TODONOW待确定)
        ```
        
        1.  确定backend的svc-ip:port可以访问 <br/>
        
        ```text
        此处的port为backend自己的port
        ```
        
        1.  确定ingress-nginx的pod-ip:port可以访问 <br/>
        
        ```text
        此处的port为ingress-nginxd的port
        ```
        
        1.  确定ingress-nginx的svc-ip:port可以访问 <br/>
        
        ```text
        此处的port为ingress-nginx的port
        ```
        
        1.  确定本地 localhost:port 可以访问 <br/>
        
        ```text
        需要添加http标志, ingress-controler是对http的转发
        此处的port为ingress-nginx映射的port
        比如下方的话, 该port就是31468
        ```
        
        ```text
        root@ubt:/home/dev_wangchengqing# kubectl get svc -n ingress-nginx
        NAME                                 TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
        ingress-nginx-controller             LoadBalancer   10.108.147.62   <pending>     80:31468/TCP,443:31055/TCP   22h
        ingress-nginx-controller-admission   ClusterIP      10.107.83.233   <none>        443/TCP                      22h
        ```
        
        1.  确定网络内其他主机可以访问 A-ip:port <br/>
        
        ```text
        A-ip是ingress-nginx所在的机器的ip
        port是ingress-nginx隐射出来的port
        ```
6.  ingress-nginx svc 一直pending <br/>
    ```text
    root@ubt:/home/dev_wangchengqing# kubectl get svc -n ingress-nginx
    NAME                                 TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
    ingress-nginx-controller             LoadBalancer   10.108.147.62   <pending>     80:31468/TCP,443:31055/TCP   23h
    ingress-nginx-controller-admission   ClusterIP      10.107.83.233   <none>        443/TCP                      23h
    ```
    
    ```text
    # 1. 确认所在环境是否支持LB(LoadBalancer), 本地以及大部分云服务器商 都不支持
    #    如果是使用ingress-controller, 使用NodePort更好
    # 2. 确认ingress-nginx/pod是否正常
    ```
7.  pod处于ImagePullBackOff状态 <br/>
    ```text
    kubectl get pods -n monitoring
    ```
    
    ```text
    # 通过下面的命令查看是哪个镜像没有拉取到, 然后使用mirror-image拉取即可
    kubectl describe pods -n monitoring <pod-name>
    ```
8.  pod处于pending状态 <br/>
    ```text
    kubectl get pods -n monitoring
    ```
    
    ```text
    # 先查看pod状态
    kubectl describe pods -n <pod-name>
    
    Events:
    Type     Reason            Age   From               Message
    ----     ------            ----  ----               -------
    Warning  FailedScheduling  134m  default-scheduler  0/1 nodes are available: 1 Insufficient cpu.
    
    # 查看node状态
    kubectl describe nodes
    
    Allocated resources:
    (Total limits may be over 100 percent, i.e., overcommitted.)
    Resource           Requests      Limits
    --------           --------      ------
    cpu                1906m (95%)   1760m (88%)
    memory             1580Mi (41%)  2080Mi (54%)
    ephemeral-storage  0 (0%)        0 (0%)
    hugepages-1Gi      0 (0%)        0 (0%)
    hugepages-2Mi      0 (0%)        0 (0%)
    Events:              <none>
    # 通过输出可以看到, cpu已经被占用到95%了, 所以导致有的pod无法启动, 对于这种情况, 可以通过增加node节点来解决
    # k8s实际是对资源的管理, 资源包括cpu, 内存等等
    ```

