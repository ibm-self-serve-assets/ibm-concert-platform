# IBM Concert Platform


## 1. Installation and deployment options

### Concert can be consumed as SaaS or self-hosted

Concert Platform can be consumed as 

- SaaS (provisioned from the IBM SaaS Console), 
- Linux VM as containerized services, 
- Kubernetes using OpenShift, Amazon EKS

<img src="images/img1.png" >


### Self-hosted Concert platform installs in a fixed order

For the self-hosted platform, 
1.  Install the platform hub first. It is required for every deployment. 
2. The data access layer (ITOM plus TurboLite) is only needed when you combine multiple capabilities, such as Observe with Optimize or Protect with Observe. 
3. Capabilities are then installed and attached to the hub. A single capability needs only the hub plus that capability.

<img src="images/img2.png" >

### VM deployment: single node, k3s-based, containerized

- VM deployments are single node and run on k3s on x86. 
- Supported operating systems include RHEL 9 and 10, SUSE and Ubuntu 22.04, 24.04 and 26.04 (per the 3.0.4 docs). 
- The documented POC sizing is 16 cores, 32 GB RAM and 256 GB disk. 
- You need root or sudo, an entitlement key and port 443. 
- The manage-prereqs-vm script installs k3s and Helm, and you can optionally use external PostgreSQL and S3-compatible storage.

<img src="images/img3.png" >

## VM based Install with Single capability

There are 4 combinations avilable for the Single capability
1. Hub and Concert on the same VM (the default, where the Concert setup installs the hub)
2. Hub and Concert on separate VMs, connected using HUB_URL
3. Hub with Instana for Observe, where Instana must be on a separate cluster from the hub
4. Hub with Turbonomic for Optimize on its own host. Capabilities are attached to the hub with manage-product.sh.

<img src="images/img4.png" >

### VM based Install with Multi-capability

There are 4 combinations avilable for the Multi-capability.

Multi-capability topologies need the data access layer, installed with the hub. 

The combinations shown with each product on its own VM, cluster or host.
1. Observe plus Optimize 
2. Concert plus Observe 
3. Concert plus Optimize 
4. All three

<img src="images/img5.png" >

## 2. Installation Guide

Installation guides are given below.

<table>
    <thead>
        <th>S.No</th>
        <th>Topic</th>        
        <th>Sub Topic</th>
        <th>Link</th>
    </thead>
    <tr>
        <td>1</td>
        <td>Hub and Concert on the same VM</td>
        <td>Installing Concert Platform and Concert on VM  </td>
        <td><a href="./01-Install-ConcertPlatform-Concert-On-VM">Link</a></td>
   </tr>
    <tr>
        <td rowspan="2">2</td>
        <td rowspan="2">Hub and Concert on separate VMs</td>
        <td>Installing IBM Concert Platform on a VM   </td>
        <td><a href="./02-Install-Concert-Platform-On-VM">Link</a></td>
   </tr>
    <tr>
        <td> Installing IBM Concert on a VM and Connecting to Platform Hub </td>
        <td><a href="./03-Install-Concert-On-VM-And-Connect-To-ConcertPlatform">Link</a></td>
   </tr>
    <tr>
        <td rowspan="2">3</td>
        <td rowspan="2">Hub with Instana for Observe</td>
        <td>Installing IBM Concert Platform on a VM   </td>
        <td><a href="./02-Install-Concert-Platform-On-VM">Link</a></td>
   </tr>
    <tr>
        <td> Installing IBM Instana Observability Self-Hosted Standard Edition on a VM and connecting to Platform Hub </td>
        <td><a href="./04-Install-Concert-Observe-Instana-On-VM-And-Connect-To-ConcertPlatform">Link</a></td>
   </tr>   
</table>
