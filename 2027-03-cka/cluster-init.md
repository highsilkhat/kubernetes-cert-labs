- check port open
  - will report back as "connection refused"
  - i.e. command `nc 127.0.0.1 6443 -zv -w 2`
- Turn swap off
  - Check with `swapon --show`
  - expected blank output
- containerd can be installed with apt-get
  - `sudo apt-get install containerd`
  - Not 2.x for some reason?
- Docs on k8s website for kubeadm
  - https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
- Kubeadm completed after these steps
  - "When you upgrade, the kubelet restarts every few seconds as it waits in a crashloop for kubeadm to tell it what to do."
- Cluster creation is next
- ###Remember for exam `--pod-network-cidr`	Must know cold	Wrong/missing value = cluster init "succeeds" but nodes stay NotReady and CoreDNS sits Pending forever
- MISSED- ipv4 forwarding
- Don't forget ```  [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true``` @ `/etc/containerd/config.toml`
- remember for debugging  `sudo systemctl status kubelet
sudo journalctl -u kubelet -n 50 --no-pager`
