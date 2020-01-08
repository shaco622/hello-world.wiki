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

# HAProxy 서버 설치

# HAProxy yum install & Configuration (Only Kubelb)
# HAProxy 설치
[root@kubelb ~]# yum -y install haproxy

# Disable SELINUX
[root@kubelb ~]# sed -i 's/^SELINUX=enforcing$/SELINUX=disabled/' /etc/selinux/config
[root@kubelb ~]# setenforce 0

# Configu HAProxy.cnf
[root@ kubelb HAProxy]# cat /etc/haproxy/haproxy.cfg
#---------------------------------------------------------------------
# Example configuration for a possible web application.  See the
# full configuration options online.
#
#   http://haproxy.1wt.eu/download/1.4/doc/configuration.txt
#
#---------------------------------------------------------------------

#---------------------------------------------------------------------
# Global settings
#---------------------------------------------------------------------
global
    # to have these messages end up in /var/log/haproxy.log you will
    # need to:
    #
    # 1) configure syslog to accept network log events.  This is done
    #    by adding the '-r' option to the SYSLOGD_OPTIONS in
    #    /etc/sysconfig/syslog
    #
    # 2) configure local2 events to go to the /var/log/haproxy.log
    #   file. A line like the following can be added to
    #   /etc/sysconfig/syslog
    #
    #    local2.*                       /var/log/haproxy.log
    #
    log         127.0.0.1 local2

    chroot      /var/lib/haproxy
    pidfile     /var/run/haproxy.pid
    maxconn     4000
    user        haproxy
    group       haproxy
    daemon

    # turn on stats unix socket
    stats socket /var/lib/haproxy/stats

#---------------------------------------------------------------------
# common defaults that all the 'listen' and 'backend' sections will
# use if not designated in their block
#---------------------------------------------------------------------
defaults
    mode tcp
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms
#---------------------------------------------------------------------
# main frontend which proxys to the backends
#---------------------------------------------------------------------
frontend k8s-api-front
#    bind 192.168.255.37:6443
    bind *:6443
    #option tcplog
    default_backend k8s-api-back

#---------------------------------------------------------------------
# static backend for serving up images, stylesheets and such
#---------------------------------------------------------------------

#---------------------------------------------------------------------
# round robin balancing between the various backends
#---------------------------------------------------------------------
backend k8s-api-back
    #mode tcp
    option tcplog
    option tcp-check
    balance roundrobin
    default-server inter 10s downinter 5s rise 2 fall 2 slowstart 60s maxconn 250 maxqueue 256 weight 100
    server kubemaster01 192.168.0.11:6443 check
    server kubemaster02 192.168.0.12:6443 check
    server kubemaster03 192.168.0.13:6443 check

# HAProxy Restart
[root@kubelb HAProxy]# systemctl enable haproxy
[root@kubelb HAProxy]# systemctl restart haproxy

# 확인
[root@kubelb HAProxy]# netstat -anp|grep 6443
tcp        0      0 0.0.0.0:6443            0.0.0.0:*               LISTEN      4350/haproxy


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
