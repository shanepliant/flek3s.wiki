Quick Start Guide for Deploying a Three Node flek3s Kubernetes Cluster 

0. Deploy three copies of the flek3s OVA onto your virtual infrastructure. [VMware OVA deployment guide](https://docs.vmware.com/en/VMware-vSphere/7.0/com.vmware.vsphere.vm_admin.doc/GUID-17BEDA21-43F6-41F4-8FB2-E01D275FE9B4.html)

Power on the VMs. Each one will require the following initial setup process:

1. Sign in to the node with username "setup" and password "changeme"
2. Enter "y" to begin the initial setup
3. Set a good password for the "peer" user. You will need this password later when running the three node setup process. The peer user can be disabled after the setup process has completed.
4. Enter a new password for the 'setup' user. You will need this password for all future logins to this node.
5. Set a unique hostname for this node. This will NOT be changeable in the future. 
6. Configure the static IP address and network config for the node. The node will use DHCP by default, and will default to those values as you go through the wizard.
7. Note your IP config and press enter to reboot

Once initial setup has been completed on each node, choose one node and run the Kubernetes setup stage:

1. Sign in with the username "setup" and your new password
2. Choose 'y' to begin the Kubernetes setup. If you are creating a three node cluster, all three nodes must have completed the initial setup, but you will only need to run the Kubernetes setup from one node. 
3. Select the number of nodes that will be configured in this cluster
4. Enter the IP addresses you configured for each of your three nodes
5. Sign in to each node using the password you set earlier for the "peer" user. Be sure that all nodes have completed the initial configuration and are reachable to each other.
6. The process will complete with the message "End of K3s 3 Node Setup" if the setup was successful
7. Your cluster is now ready to host an application

