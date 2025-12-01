# Kubernetes Cluster Installation Guide (v1.33)

This guide provides a step-by-step procedure for setting up a ```Kubernetes``` cluster using kubeadm, kubelet, and kubectl on ```Debian-based distributions``` (e.g., ```Ubuntu```, ```Debian```). It uses ```containerd``` as the ```Container Runtime Interface (CRI)```, which is the recommended approach for modern Kubernetes installations.

Note: All the instructions below must be executed on all ```control plane (master)``` and only go through steps ```1-5``` for the ```worker nodes```.

## 1. Prerequisites
Ensure all machines intended for the cluster meet the following minimum requirements:

* **RAM:** 2 GB or more per machine.

* **CPUs:** 2 or more for control plane machines.

* **Network:** Full network connectivity between all machines (public or private network).

* **Identifiers:** Unique ```hostname``` and MAC address for every node.

## 2. Swap Configuration (Mandatory)

The kubelet component is designed to fail if swap memory is detected. It is required to disable swap on all nodes.

### Disable Swap - Temporary/Permanent:

Run the following commands on all nodes to disable swap temporarily and permanently across reboots:
``` bash
# Temporarily disable swapping
sudo swapoff -a

# Permanently disable swap by commenting out the entry in /etc/fstab
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```
*Note: Alternatively, you can configure the kubelet to tolerate swap memory by setting failSwapOn: false and swapBehavior: LimitedSwap in the /etc/kubernetes/kubelet.env (or equivalent) configuration file, but disabling it is the simpler, standard approach.*

## 3. Configure Kernel Modules and Sysctl Parameters
The cluster nodes require specific kernel modules and system parameters for Kubernetes networking (via br_netfilter) to function correctly.

Run the following commands on all nodes:
``` bash
# Load required kernel modules on startup
cat <<'EOF' | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

# Load the modules immediately
sudo modprobe overlay
sudo modprobe br_netfilter

# Sysctl params required by Kubernetes networking
cat <<'EOF' | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

# Apply sysctl parameters without reboot
sudo sysctl --system
```

## 4. Install and Configure ```Containerd``` (CRI)
```Containerd``` is the recommended ```Container Runtime Interface (CRI)``` for ```Kubernetes```.

Run the following commands on all nodes:
``` bash
# Update and install containerd
sudo apt update
sudo apt install -y containerd

# Generate default containerd config
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml

# Update the config to use systemd cgroups driver (required for kubelet)
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# Restart and enable containerd service
sudo systemctl restart containerd
sudo systemctl enable containerd
```

## 5. Install ```kubeadm```, ```kubelet```, and ```kubectl```
These are the core Kubernetes components needed for cluster management and node operation. This setup targets ```Kubernetes v1.33```.

Run the following commands on all nodes:
``` bash
# Update apt package index and install dependencies
sudo apt update && sudo apt install -y apt-transport-https ca-certificates curl gpg lsb-release

# Download the public signing key for Kubernetes repositories
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.33/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# Add the appropriate Kubernetes apt repository
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.33/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# Update package index and install Kubernetes packages
sudo apt update && sudo apt install -y kubelet kubeadm kubectl

# Hold the packages to prevent unwanted automatic upgrades
sudo apt-mark hold kubelet kubeadm kubectl

# Enable kubelet for system startup
sudo systemctl enable --now kubelet
```

## 6. Configure Static IP (Control Plane Node Recommended)
It is highly recommended to set a ```static IP address``` for the ```Control Plane``` node for reliable inter-node communication.

Run the following on the Control Plane Node only.
1. Navigate to ```/etc/netplan/``` and find your configuration file (e.g., ```01-network-manager-all.yaml```).
2. Edit the file to use a static address:
``` bash
# Example netplan configuration
network:
  version: 2
  ethernets:
    enp0s3: # Replace 'enp0s3' with your actual network adapter name
      addresses:
        - 192.168.0.101/24 # Replace with your desired static IP
      gateway4: 192.168.0.1 # Replace with your default gateway
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```
3. Apply the configuration:
``` bash
sudo netplan apply
```

## 7. Initialize the Control Plane and configure ```kubectl```
This step must only be run on the designated ```Control Plane``` Node.

### Init control-plane:
``` bash
sudo kubeadm init --pod-network-cidr=10.10.0.0/16 --apiserver-advertise-address=192.168.0.101
```
*Replace 10.10.0.0/16 with your desired Pod Network CIDR and 192.168.0.101 with the Control Plane's static IP.*

### Configure kubectl:
After initialization, run these commands on the ```Control Plane``` Node to set up ```kubectl``` for the ```current user (non-root)```:
``` bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

## 8. Install the CNI Plugin (Calico)
A ```Container Network Interface (CNI)``` plugin is required for Pod networking. This guide uses ```Calico```.

Run these commands on the ```Control Plane``` Node only:
``` bash
# Install Tigera operator
wget https://raw.githubusercontent.com/projectcalico/calico/v3.31.2/manifests/tigera-operator.yaml
kubectl apply -f tigera-operator.yaml

# Install Calico custom resources (networking config)
wget https://raw.githubusercontent.com/projectcalico/calico/v3.31.2/manifests/custom-resources.yaml

# IMPORTANT: Ensure the CIDR in custom-resources.yaml matches the --pod-network-cidr used in kubeadm init (10.10.0.0/16 in this guide).
# You may need to edit custom-resources.yaml before applying:
# spec:
#   ippools:
#   - cidr: 10.10.0.0/16        (Change this line with your network block mentioned in the kubeadm init)
#     encapsulation: VXLAN
#     nat-outgoing: true
#     node-selector: all()

kubectl apply -f custom-resources.yaml

# Verify Calico is running (wait for all pods to be 'Running')
kubectl get pods -n calico-system
```
*Note: Make sure to have a ```runnning cluster before configuring a CNI```.*

## 9. Join Worker Nodes
On the ```Control Plane``` Node, retrieve the join command:
``` bash
kubeadm token create --print-join-command
```
On each ```Worker Node```, run the command printed above. It will look similar to this:
``` bash
sudo kubeadm join <master-ip>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```
*```Reminder:``` Only go through steps ```1-5``` to prepare a worker node.*

### Verification:
On the ```Control Plane``` Node, verify that all nodes have joined the cluster and are in the ```Ready``` status:
``` bash
kubectl get nodes
kubectl get pods -A
```
You should see your ```Control Plane``` node and all ```Worker``` nodes listed with a ```STATUS``` of ```Ready```. All system pods should eventually show a ```Running``` status.

## 10. Bonus Note on Container Runtime
```Docker``` is **NOT** needed anymore. Kubernetes uses a ```CRI (Container Runtime Interface)```

**Kubernetes** does not directly talk to ```Docker``` anymore. Kubernetes talks to container runtimes that implement CRI, such as:

- ```Containerd``` (fully CRI-compliant)  
- ```CRI-O``` <i>etc</i>.

```Docker``` is not ```CRI``` by itself - it needed ```dockershim```, which was removed in ```Kubernetes 1.24+```.

So, ```Kubernetes``` cannot use ```Docker``` directly anymore unless you install special ```shims```.

Modern Kubernetes componenets (```kubeadm```, ```kubelet```) prefer ```containerd``` because:
- it's lightweight  
- it's faster  
- no extra ```Docker``` daemon layer  
- officially recommended by Kubernetes maintainers

