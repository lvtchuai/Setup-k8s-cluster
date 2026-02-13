# Deploy Kubernetes on GCP using Kubespray with Ansible

## I. Pre-requisites

### 1. Download source Kubespray
```
git clone https://github.com/kubernetes-sigs/kubespray.git
cd kubespray
```

### 2. Install dependent libraries
```
python3 -m venv venv
source venv/bin/activate

pip install -U -r requirements.txt
```

### 3. Create configuration Inventory
```
cp -rfp inventory/sample inventory/mycluster
```

### On local:
```
ssh-keygen -t rsa
```
```
ssh-copy-id -i ~/.ssh/id_rsa.pub user@IP_PUBLIC_MASTER
ssh-copy-id -i ~/.ssh/id_rsa.pub user@IP_PUBLIC_WORKER
```

### How to check:
```
ssh user@IP_PUBLIC_MASTER
```

## II. Kubespray kuberspray

### 1. Create Inventory (hosts.yaml)
```
all:
  hosts:
    node1:
      ansible_host: 34.50.85.68   # IP Public (SSH vào đây)
      ip: 10.184.0.2              # IP Private (Lấy từ lệnh `ip a` trên server)
      access_ip: 10.184.0.2
      ansible_user: tiendeptrai   # User SSH của node này
    node2:
      ansible_host: 34.101.208.73 # IP Public
      ip: 10.184.0.3              # IP Private
      access_ip: 10.184.0.3
      ansible_user: devops        # User SSH của node này
  children:
    kube_control_plane:
      hosts:
        node1:
    kube_node:
      hosts:
        node2:
    etcd:
      hosts:
        node1:
    k8s_cluster:
      children:
        kube_control_plane:
        kube_node:
    calico_rr:
      hosts: {}
```

### 2. Convert Network to VXLAN (Fix hang error)

File: inventory/mycluster/group_vars/k8s_cluster/k8s-net-calico.yml

Find and correct the following lines:
```
calico_ipip_mode: 'Never'

calico_vxlan_mode: 'Always'

calico_network_backend: 'vxlan'
```

## III. Deployment
```
ansible-playbook -i inventory/mycluster/hosts.yaml --become --become-user=root cluster.yml
```


## IV. Check and use

### 1. Access to Master
```
ssh user@IP_PUBLIC_MASTER
```

### 2. Check nodes
```
sudo kubectl get nodes
```
- Result: Ready for both nodes.

### 3. Check the System Pod
```
sudo kubectl get pods -n kube-system
```

### 4. Setup admin (Optional)

To run kubectl without sudo:
```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
