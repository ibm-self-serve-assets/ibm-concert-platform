# Installing IBM Concert on a VM and Connecting to Platform Hub

This document provides detailed, step-by-step instructions for installing **IBM Concert \** on a Linux virtual machine (VM) and how to connect it to Platform Hub.


## 1. Prerequisites

### 1.1 VM and operating system

The following is the example VM sizing recorded for this testing/demo deployment:

| Component | Example configuration |
| --- | --- |
| Operating system | RHEL 9.x |
| CPU | 16 vCPUs |
| Memory | 32 GB RAM |
| Storage | 256 GB |


## 2. Install the Platform Hub

<details><summary>Click for more info</summary>

### 2.1 Obtain the entitlement key

1. Sign in to [My IBM Container Software Library](https://myibm.ibm.com/products-services/containerlibrary), open **Entitlement keys**, and copy your key to a secure location. The installer uses it to pull container images.



### 2.2 switch to the root user

1. If you are logged in as a non-root user, use the following command to switch to the root user:


```bash
sudo su
```

### 2.2 Download and extract the installer

1. Run these commands from the directory where you want to store the installation files:

```bash
wget https://github.com/IBM/Concert/releases/download/v3.1.0/ibm-concert-x86.tar.gz
umask 0022
tar xfz ibm-concert-x86.tar.gz
cd ibm-concert
export INSTALL_DIR="$(pwd)"
```


### 2.3 Configure `params.ini`

1. Run the below command to copy the params.ini from the samples and open the vi to edit the file.

```bash
cp "$INSTALL_DIR/etc/sample-params/concert-dataapps-workflows-vm-quickstart-params.ini" "$INSTALL_DIR/etc/params.ini"
vi "$INSTALL_DIR/etc/params.ini"
```

2. Set this property for to say that the deployment requires federated data access across multiple capabilities. 

```ini
ENABLE_CROSS_PRODUCT_INTEGRATION=true
```

3. Set these properties for image Registry users

```ini
REG_USER=cp
IMAGE_REGISTRY_PREFIX=cp.icr.io/cp
```

4. Set the Platform Hub URL and Platform Hub Access key retrieved while installing Platform Hub. 

```ini
HUB_URL=https://111.222.333.4444:13443
HUB_ACCESS_KEY=MGVjNxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx==
```

### 2.4 Install VM prerequisites

If you are going run this setup as a **root** user, then you can skip this section.

1. In the below command, replace `<vm-username>` with your Linux account. 

2. Run the the command to install the prerequisites

```bash
cd "$INSTALL_DIR/bin"
sudo ./manage-prereqs-vm --install --user=<vm-username>
```

### 2.5 Run Installation script

1. In the below command replace the following.

- entitlement-key : with your IBM entitlement key
- concert_user : The username for the concert login.
- concert_password : The password for the concert login.

2. Run the below command.

```bash
cd "$INSTALL_DIR/bin"

./setup --license_acceptance=y --username=<concert_user> --password=<concert_password> --registry_password=<entitlement_key>

```

The installation configures K3s and deploys the Concert. It may take 20 minutes to complete.


### 2.8 Verify deployment


1. Upon successful installation completion, you see .
```
export HUB_NS=ibm-platform-hub
```

2. If you encounter errors, check the installation logs:
```
$INSTALL_DIR/logs/prod_install_logs_<timestamp>.log

```


### 2.6 Verify UI URL


Use the **concert_user** and **concert_password** given above as login credentials and access the below components

- **Concert	          :** https://<VM_IP>:12443
- **Concert Workflows	:** https://<VM_IP>:443
- **Concert Data Apps	:** https://<VM_IP>:15443


</details>

## 3. Attach Concert capability to the platform hub

<details><summary>Click for more info</summary>

1. SSH into the Platform Hub Installed VM.
   
2. Replace the **<INSTANCE_URL>** in the below command with your Concert url. Ex: **https://<VM_IP>:12443**.

3. Run the below commnad to connect Concert to hub.

```bash
cd $INSTALL_DIR/ibm-platform-hub/bin

./manage-product.sh --action=add --deployment-type=k8s \
  --product-id=concert \
  --instance-url=<INSTANCE_URL>\
  --namespace=ibm-platform-hub \
  --restart-hub=true
```

</details>

## Conclusion

The Concert installation is complete. When you access the Concert UI, you will be accesing the Platform as well..

## References

<details><summary>Click for more info</summary>

Installing Concert Protect, Resilience, Workflows, and Data Apps
https://www.ibm.com/docs/en/concert-platform/3.0.4?topic=capabilities-installing-protect-resilience-workflows-data-apps


Installing Concert, Concert Workflows, and Concert Data Apps as a root user (VM)
https://www.ibm.com/docs/en/concert/3.1.x?topic=ixv-installing-concert-concert-workflows-concert-data-apps-as-root-user-vm

Installation and deployment
https://www.ibm.com/docs/en/concert/3.1.x?topic=installation-deployment


Deploying on a virtual machine (VM)
https://www.ibm.com/docs/en/concert/3.1.x?topic=deployment-deploying-virtual-machine-vm

</details>