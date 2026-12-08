# Installing IBM Instana Observability Self-Hosted Standard Edition on a VM and connecting to Platform Hub

This document describes how to install the **IBM Concert Observe - Instana Server** on an **Ubuntu virtual machine**.

In this guide, we focus on installing the **Standard Edition** in a **single-node cluster**.

This guide is based on the official IBM documentation listed in the [References](#References) section.

## Prerequisites

The following is the example VM sizing recorded for this testing/demo deployment:

| Component | Example configuration |
| --- | --- |
| Operating system | Ubuntu |
| CPU | 16 vCPUs |
| Memory | 64 GB RAM |
| Storage | 1.5 TB |

## Step 1 : Preparation

<details><summary>Click here for more information</summary>

### 1.1 Prepare the Additional Disks

#### 1.1.1 Identify the disks on your host

1. Run the following command to list block devices, including disks and partitions:

```bash
lsblk
```

You should see output similar to the following, where the **vda** disk contains the **vda1** and **vda2**partitions.

<img src="images/img11.png" >


#### 1.1.2 Create partitions

1. Run the below command to open the **fdisk** utility to create partitions for the `vda` disk.

```bash
fdisk /dev/vda
```

2. Enter **p** in the command to view the existing partitions.

    You will see the **vd1** and **vd2** partitions.

3. Enter **n** in the command to create partition.

4. Press **Enter** to accept default values for Partition number, First Section and Last Sector.

    A new partition **(vda3)** is created.

5. Enter **w** command to save partitions and exit.

<img src="images/img12.png" >
<img src="images/img13.png" >

6. Run the following command again to verify the new partition:

```bash
lsblk
```
You should now see the newly created **vda3** partition.

<img src="images/img14.png" >

### 1.2 Create a File System

#### 1.2.1 Create the file system

1. Run the following command to install **xfsprogs** package, which provides tools for managing XFS file systems:

```bash
apt install xfsprogs
```

<img src="images/img15.png" >


2. Run the below command to Create an XFS file system on the **vda3** partition:

```bash
mkfs.xfs -f /dev/vda3
```

<img src="images/img16.png" >

#### 1.2.2 Mount the file system.

1. Run the below command to create a mount directory :

```bash
mkdir /mnt
```

2. Run the below command to mount the **vda3** partition:

```bash
mount /dev/vda3 /mnt
```

<img src="images/img17.png" >

#### 1.2.3 Persist the file system mount

To save new file system, an entry needs to be added to the **/etc/fstab** file. The format for an fstab entry is as follows:  

To make the mount persistent across reboots, need to add an entry to the **/etc/fstab** file.

<device> <dir> <type> <options> <dump> <fsck>

1. Open the file **/etc/fstab** using **vi** and add the following entry:
```
/dev/vda3                   /mnt  xfs     defaults         0       0
```
<img src="images/img18.png" >

<img src="images/img19.png" >

#### 1.2.4 Create directories

1. Run the below command to create the required directories for Instana.

```bash
mkdir -p /mnt/instana/stanctl/data
mkdir -p /mnt/instana/stanctl/metrics
mkdir -p /mnt/instana/stanctl/analytics
mkdir -p /mnt/instana/stanctl/objects
```
<img src="images/img20.png" >

2. Run the below command to Mount all file systems defined in **/etc/fstab**:

```bash
 mount -a
```
<img src="images/img21.png" >

### 1.3 Kernel Parameters

Lets configure the required kernel parameters on the node.

#### 1.3.1 vm.swappiness

1. Run the following command.

```bash
 sh -c 'echo vm.swappiness=0 >> /etc/sysctl.d/99-stanctl.conf' && sysctl -p /etc/sysctl.d/99-stanctl.conf
 ```

#### 1.3.2 fs.inotify.max_user_instances

1. Run the following command.

```bash
sh -c 'echo fs.inotify.max_user_instances=8192 >> /etc/sysctl.d/99-stanctl.conf' && sysctl -p /etc/sysctl.d/99-stanctl.conf
```

<img src="images/img22.png" >


### 1.4 Transparent Huge Pages

1. Run the below command to disable the Transparent Huge Pages (THP) permanently for memory management.

```bash
sed -i "s/\(GRUB_CMDLINE_LINUX=\".*\)\"/\1 transparent_hugepage=never\"/" "/etc/default/grub"
update-grub
```

<img src="images/img23.png" >

2. Reboot the VM for the changes to take effect.

3. Run the below command to verify that THP is disabled.

```bash
cat /sys/kernel/mm/transparent_hugepage/enabled
```

It should show the below output.

```
always madvise [never]
```

<img src="images/img24.png" >


</details>

## Step 2: Add the Instana Repository and installing the stanctl tool.

<details><summary>Click here for more information</summary>


### 2.1 Add the Instana repository

1. Replace the **<download_key>** with the actual download key.

2. Run the following commands to add the repository:

```bash
export DOWNLOAD_KEY=<download_key>

echo 'deb [signed-by=/usr/share/keyrings/instana-archive-keyring.gpg] https://artifact-public.instana.io/artifactory/rel-debian-public-virtual generic main' > /etc/apt/sources.list.d/instana-product.list

cat << EOF > /etc/apt/auth.conf
machine artifact-public.instana.io
  login _
  password $DOWNLOAD_KEY
EOF
wget -nv -O- --user=_ --password="$DOWNLOAD_KEY" https://artifact-public.instana.io/artifactory/api/security/keypair/public/repositories/rel-debian-public-virtual | gpg --dearmor > /usr/share/keyrings/instana-archive-keyring.gpg
```

### 2.2 Install the stanctl command-line tool

1. Run the below command to update the package index files on your host.

```bash
apt update -y
```

2. Run the below command to Install stanctl.

```bash
apt install -y stanctl
```

3. Run the below command to avoid automatic updates, set the stanctl package version.

```bash
apt-mark hold stanctl
```

4. Run the below command to verify the installation.
```bash
stanctl --version
```

</details>

## Step 3: Deploy Instana

<details><summary>Click here for more information</summary>

1. Create the directories and files for the core and unit custom values.

```bash
mkdir -p $HOME/.stanctl/values/instana-core $HOME/.stanctl/values/instana-unit

touch $HOME/.stanctl/values/instana-core/custom-values.yaml $HOME/.stanctl/values/instana-unit/custom-values.yaml
```

2. Update the following values in **$HOME/.stanctl/values/instana-core/custom-values.yaml**
- Replace **<HUB_URL>** and **<HUB_PORT>** with the publicly accessible URL and port for your Concert hub environment.
- Verify that the **concert/imageConfig/tag** value is synchronized with the hub build version that you use
- Replace **<CONCERT_access_hostname>** with your Concert Protect access hostname
- Replace **<TURBO_access_hostname>** with your Concert Optimize access hostname

```
gatewayConfig:
  concert:
    imageConfig:
      registry: artifact-public.instana.io
      repository: self-hosted-images/k8s/ibm-solis-gw
      tag: v3.0.1 
    properties:
      - name: solis.hub.external.url
        value: "https://<HUB_URL>:<HUB_PORT>"
featureFlags:
  - name: feature.rca.agentic.enabled
    enabled: true
  - name: feature.rca.ai.automated.investigation.enabled
    enabled: true
properties:
  - name: config.saas.platform.all.origins
    value: "<CONCERT_access_hostname>,<TURBO_access_hostname>"

initialAdminUser: <VALID_EMAIL_ADDRESS>
properties:
  - name: config.ui.backend.server.max.request.header.size
    value: "32KiB"
  - name: config.ui.backend.server.max.response.header.size
    value: "32KiB"
  - name: config.ui.backend.websocket.max.header.size
    value: "32768"
    
```

3. Update the following values in **$HOME/.stanctl/values/instana-unit/custom-values.yaml**
- Replace <VALID_EMAIL_ADDRESS> with a valid email address of the initial administrator user.

```
initialAdminUser: <VALID_EMAIL_ADDRESS>
properties:
  - name: config.ui.backend.server.max.request.header.size
    value: "32KiB"
  - name: config.ui.backend.server.max.response.header.size
    value: "32KiB"
  - name: config.ui.backend.websocket.max.header.size
    value: "32768"
```

4. Get the **sales-key** and **download-key** for the instana server. Refer the IBM documentation [here](https://www.ibm.com/docs/en/instana-observability?topic=edition-license-activation-renewal). You will also get the **tenant name** and **unit name**.

5. Idenifty the base domain of the VM.

6. Replace the below values in the below command

- **<INSTANA_DOWNLOAD_KEY>** : Instana download key
- **<INSTANA_SALES_KEY>** : Instana sales key
- **<INSTANA_PASSWORD>** : Password for the Instana administrator user
- **<BASE_DOMAIN_FOR_ENVIRONMENT>** : Hostname of your VM

7. Run the below command to Deploy the instana server.

```bash
  stanctl up --concert-platform-enabled \
    --download-key=<INSTANA_DOWNLOAD_KEY> \          
    --sales-key=<INSTANA_SALES_KEY> \
    --install-type demo \          
    --core-base-domain=<BASE_DOMAIN_FOR_ENVIRONMENT> \
    --core-acceptors-agent-host=agent-acceptor.<BASE_DOMAIN_FOR_ENVIRONMENT> \
    --core-acceptors-agent-port=8443 \
    --core-acceptors-opamp-host=opamp-acceptor.<BASE_DOMAIN_FOR_ENVIRONMENT> \
    --core-acceptors-opamp-port=8443 \
    --core-acceptors-otlp-grpc-host=otlp-grpc.<BASE_DOMAIN_FOR_ENVIRONMENT> \
    --core-acceptors-otlp-grpc-port=8443 \
    --core-acceptors-otlp-http-host=otlp-http.<BASE_DOMAIN_FOR_ENVIRONMENT> \
    --core-acceptors-otlp-http-port=8443 \
    --core-acceptors-eum-port=8443 \
    --core-acceptors-serverless-port=8443 \
    --core-acceptors-synthetics-port=8443 \
    --unit-initial-admin-password=<INSTANA_PASSWORD>        
```

The deployment typically completes within 10 minutes.

<img src="images/img25.png">

4. Note the generated URL and username.

It should be like **https://<UNIT>-<TENANT>.<BASE_DOMAIN_FOR_ENVIRONMENT>**

</details>


## Reference


<details><summary>Click for more info</summary>

Installing Concert Core Observability
https://www.ibm.com/docs/en/concert-platform/3.0.4?topic=capabilities-installing-core-observability

</details>