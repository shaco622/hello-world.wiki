# Docker install (offline machine)

# 방화벽 해제
systemctl stop firewalld
systemctl disable firewalld

# yum packages 설치
yum install -y --cacheonly --disablerepo=* /root/docker/yum/*.rpm

# docker file drevers
yum install -y --cacheonly --disablerepo=* /root/docker/dm/*.rpm

yum install -y --cacheonly --disablerepo=* /root/docker/lvm2/*.rpm

# container-selinux
yum install -y --cacheonly --disablerepo=* /root/docker/se/*.rpm

# instll docker
yum install -y --cacheonly --disablerepo=* /root/docker/docker-ce/*.rpm


# enable start docker service
systemctl enable docker

systemctl start docker


# docker status & docker version
systemctl status docker

docker version

2019-12-31 docker version 19.03.5 버전

# kubernetes utilities (offline machine) 1.16.4 버전

# install kubernetes
yum install -y --skip-broken --cacheonly --disablerepo=* /root/kube/*.rpm

# images list
kubeadm config images list

k8s.gcr.io/kube-apiserver:v1.16.4

k8s.gcr.io/kube-controller-manager:v1.16.4

k8s.gcr.io/kube-scheduler:v1.16.4

k8s.gcr.io/kube-proxy:v1.16.4

k8s.gcr.io/pause:3.1

k8s.gcr.io/etcd:3.3.15-0

k8s.gcr.io/coredns:1.6.2

# Load Kubernetes Images (offline machine)

# image load 
docker load < kube-apiserver_v1.16.4.tar

# Install Kubernetes networking files (offline machine)
docker load < flannel_v0.11.0-amd64.tar

# Deploying Kubernetes cluster

swapoff -a

sudo -i bash

echo "kernel.sem = 250 32000 32 4096" >> /etc/sysctl.conf

echo "vm.max_map_count = 5242880" >> /etc/sysctl.conf

echo "source <(kubectl completion bash)" >> ~/.bashrc

# Selinux Enforcing 서비스

 vi /etc/selinux/config

 SELINUX=disabled

 sed -i 's/^SELINUX=enforcing$/SELINUX=disabled/' /etc/selinux/config

 cat /etc/selinux/config

 setenforce 0
 
 
# Swap 파일 시스템 Disable (Only Master01~03, Worker01~02)
 swapoff -a

 vi /etc/fstab

 Swap 파티션 # 주석 처리


# 마스터 노드에서 진행
kubectl version

kubeadm init --pod-network-cidr=10.244.0.0/16 --kubernetes-version=v1.16.4 --ignore-preflight-errors=all

# 초기화 완료 후
mkdir -p $HOME/.kube

sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

sudo chown $(id -u):$(id -g) $HOME/.kube/config

# kubelet.service를 시작하고 활성화
systemctl enable kubelet.service

systemctl start kubelet.service

# pod network install
kubectl apply -f kube-flannel.yml

# join worker nodes

kubeadm join 192.168.124.90:6443 --token bgv4wi.ifig0tuv84ef5xe0 \
    --discovery-token-ca-cert-hash sha256:a2608a46372ff8ad45a90ddcb9c230d5d91e6dde7133daa394d4b78fc201d729
* 예시 커맨드 임
