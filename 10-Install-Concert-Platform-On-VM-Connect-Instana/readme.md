# Installing IBM Concert Platform on a VM and Connecting Instana

This document provides detailed, step-by-step instructions for installing **IBM Concert Platform 3.0.4** on a Linux virtual machine (VM) and integrating it with an existing **IBM Instana** instance as the Concert Observe capability.

This guide is based on the official IBM documentation listed in the [References](#7-references) section.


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

### 2.2 Download and extract the installer

1. Run these commands from the directory where you want to store the installation files:

```bash
curl -fLO https://github.com/IBM/Concert-Platform/releases/download/v3.0.4/ibm-itom-assembly-x86.tar.gz
tar -xvf ibm-itom-assembly-x86.tar.gz
cd ibm-itom-assembly
export INSTALL_DIR="$(pwd)"
```

### 2.3 Configure `params.ini`

1. Run the below command to copy the params.ini from the samples and open the vi to edit the file.

```bash
cp "$INSTALL_DIR/etc/sample-params/all-params.ini" "$INSTALL_DIR/etc/params.ini"
vi "$INSTALL_DIR/etc/params.ini"
```

2. Set this property for to say that the deployment requires federated data access across multiple capabilities.

```ini
ENABLE_CROSS_PRODUCT_INTEGRATION=true
```

### 2.4 Install VM prerequisites

If you are going run this setup as a **root** user, then you can skip this section.

1. In the below command, replace `<vm-username>` with your Linux account. 

2. Run the the command to install the prerequisites

```bash
cd "$INSTALL_DIR/bin"
sudo ./manage-prereqs-vm --install --user=<vm-username>
```


### 2.5 Run setup

1. In the below command replace the following.

- entitlement-key : with your IBM entitlement key
- platform-username : The administrator username for the platform login. Defaults to ibmconcert if omitted
- platform-password : The administrator password for the platform login

2. Run the below command.

```bash
cd "$INSTALL_DIR/bin"

./setup --license_acceptance=YES --registry_password=<entitlement-key> --username=<platform-username> --password=<platform-password>
```

The installation configures K3s and deploys the platform hub. Wait for the setup command to complete successfully before continuing.


### 2.6 Get Platform Hub Acesss details

#### URL

The above setup script might have displayed the logs like this below.  

1. Make a note of the Hub URL: https://vm-ip:port/platform_hub
   
```
2026-08-25 18:19:36 UTC INFO Access Information:
2026-08-25 18:19:36 UTC INFO ==================
2026-08-25 18:19:36 UTC INFO
2026-08-25 18:19:36 UTC INFO Hub URL: https://<vm-ip>:<port>/platform_hub
2026-08-25 18:19:37 UTC INFO API Health Check: https://<vm-ip>:<port>/platform_hub/core/api/v1/ready
2026-08-25 18:19:37 UTC SUCCESS k3s LoadBalancer service created
2026-08-25 18:19:37 UTC SUCCESS Deployment completed successfully
```

#### UserId and Password

If you havn't given the user/password in the above setup command, you can get them using the below commands.

1. Run the below command to get the **user id** for the platform hub.
```bash
kubectl get secret app-cfg-secret -n ibm-platform-hub -o jsonpath='{.data.SOLIS_AUTH_USERNAME}' | base64 -d; echo
```

1. Run the below command to get the **Password** for the platform hub.

``` bash
kubectl get secret app-cfg-secret -n ibm-platform-hub -o jsonpath='{.data.SOLIS_AUTH_PASSWORD}' | base64 -d; echo
```

The default platform administrator username is `ibmconcert`. 


### 2.8 Verify hub deployment


1. Export the platform namespace as an environment variable.
```
export HUB_NS=ibm-platform-hub
```

2. Verify that the deployments in the namespace are available
```
kubectl get deployments -n $HUB_NS
```
3. Check that all pods are running:
```
kubectl get pods -n $HUB_NS
```

4. Check for any failing pods:
```
kubectl get pods -n $HUB_NS | grep -Ev 'Running|Completed'
```

5. If you encounter errors, check the installation logs:
```
$INSTALL_DIR/logs/product_install_logs_{timestamp}.log
```


</details>

## 3. Configuring authentication
<details><summary>Click for more info</summary>

IBM Concert platform uses Keycloak for identity and access management. Authentication is configured automatically during platform installation for K3s.

### 3.1 Check registered redirect URIs

Verify the registered redirect URIs by doing the below steps.

1. In the below command replace the **<vm_host_ip>** with IP of the VM.

2. Run the below command.

```bash
cd $INSTALL_DIR/ibm-platform-hub/bin

./kc-manage-redirect-uri.sh --action=list --kc-url=https://<vm_host_ip>:13443/sys/internal/kc --namespace=ibm-platform-hub
```

You may get the output like this.

```
[root@gan-rh1 bin]# ./kc-manage-redirect-uri.sh --action=list --kc-url=https://111.222.333.444:13443/sys/internal/kc  --namespace=ibm-platform-hub
[2026-12-02 03:16:57 UTC] [INFO] Validate arguments and initialize vars...
[2026-12-02 03:16:57 UTC] [INFO] Manage Keycloak Redirect URIs:
[2026-12-02 03:16:57 UTC] [INFO]   Action: list
[2026-12-02 03:16:57 UTC] [INFO]   Keycloak Server URL: https://111.222.333.444:13443/sys/internal/kc
[2026-12-02 03:16:57 UTC] [INFO]   Hub Namespace: ibm-platform-hub
[2026-12-02 03:16:57 UTC] [INFO]   Keycloak Admin username: <not specified, use default temporary bootstrap user>
[2026-12-02 03:16:57 UTC] [INFO] Managing redirect URIs initiated
..
..
[2026-12-02 03:16:59 UTC] [INFO] Successfully obtained admin token
[2026-12-02 03:16:59 UTC] [INFO] Getting client UUID...
[2026-12-02 03:16:59 UTC] [INFO] Fetching current redirect URIs...

Current Redirect URIs:
=========================================================
  - /platform_hub/core/api/v1/exchange*
=========================================================
```

### 3.2 Access the Keycloak admin console

#### URL 

From the above steps, you might be knowing the Keycloak url could be of the format **https://<vm_host_ip>:13443/sys/internal/kc**

#### User Id and Password

1. Run the below command to get the keycloak pod name.

```bash
kubectl get pods -n ibm-platform-hub | grep -i keycloak
```
2. Replace the **<keycloak_pod_name>** variable name with the above pod name and run the command to get the user and password.

```bash
kubectl exec -n ibm-platform-hub <keycloak_pod_name> -- printenv | grep -E 'KC_BOOTSTRAP_ADMIN_USERNAME|KC_BOOTSTRAP_ADMIN_PASSWORD|KEYCLOAK_ADMIN'
```

You may get the output like this.

```
KC_BOOTSTRAP_ADMIN_PASSWORD=OGY4MGIxxxxxxxxxxxx4
KC_BOOTSTRAP_ADMIN_USERNAME=OGEyOTxxxxxxxxxxxxI2
```
</details>

## 4. Installing the data access layer
<details><summary>Click for more info</summary>

Install the data access layer to support Concert home, cross-capability queries, and AI features in multi-capability deployments

### 4.1 Install the Data Access Layer component

#### Create workspace 

1. Create data access layer(dal) workspace by running this command

```bash
kubectl create ns ibm-platform-dal
kubectl config set-context --current --namespace=ibm-platform-dal
```

#### Install Operator 

1. Run the below commands to create service account, CRD and operateor.

```bash
kubectl create -f https://raw.githubusercontent.com/IBM/t8c-operator/8.21.5/deploy/service_account.yaml
kubectl create -f https://raw.githubusercontent.com/IBM/t8c-operator/8.21.5/deploy/role.yaml
kubectl create -f https://raw.githubusercontent.com/IBM/t8c-operator/8.21.5/deploy/role_binding.yaml

kubectl create -f https://raw.githubusercontent.com/IBM/t8c-operator/8.21.5/deploy/crds/charts_v1_xl_crd.yaml

kubectl create -f https://raw.githubusercontent.com/IBM/t8c-operator/8.21.5/deploy/operator.yaml
```

#### Create the main secret.

1. Run the below commands to create main secret 

```bash

openssl rand 32 > /tmp/primary_key_256.out
wc -c < /tmp/primary_key_256.out
cp /tmp/primary_key_256.out ~/master-key-backup.bin
chmod 600 ~/master-key-backup.bin

kubectl create secret generic master-key-secret -n ibm-platform-dal --from-file=primary_key_256.out=/tmp/primary_key_256.out

rm -f /tmp/primary_key_256.out
```

2. Run the below command to check the secret is created.
```bash
kubectl get secret master-key-secret -n ibm-platform-dal
```
It should show the below output.
```
The following message displays:
NAME                TYPE     DATA   AGE
master-key-secret   Opaque   1      5s
```

### Create CR

1. Download the CR

```bash
curl -O https://raw.githubusercontent.com/IBM/t8c-operator/8.21.5/deploy/samples/platform/turbolite/charts_v1_turbolite_cr.yaml
```

2. Open the sample CR in your editor.

```bash
vi charts_v1_turbolite_cr.yaml
```

2. Set **spec:global:externalIP** to the IP address of your VM (static external IP address)

```
spec:
  global:
    externalIP: <vm_host_ip>
```

3. Deploy the CR

```bash
kubectl apply -f charts_v1_turbolite_cr.yaml
```

The deployment might take 5 to 20 minutes.

4. When deployment completes, verify that all pods are running
```bash
kubectl get po -n ibm-platform-dal
```

The output may look like this.
```
NAME                                    READY   STATUS    RESTARTS      AGE
t8c-operator-xxxxxxxxxxxxxxxx           1/1     Running   0             19h
mediation-concert-xxxxxxxxxxxxxxxx      2/2     Running   0             19h
mediation-turbonomic-xxxxxxxxxxxxxxxx   2/2     Running   0             19h
nginx-xxxxxxxxxxxxxxxx                  1/1     Running   0             19h
rsyslog-xxxxxxxxxxxxxxxx                1/1     Running   0             19h
redis-xxxxxxxxxxxxxxxx                  2/2     Running   1 (19h ago)   19h
kafka-xxxxxxxxxxxxxxxx                  1/1     Running   0             19h
db-xxxxxxxxxxxxxxxx                     1/1     Running   0             19h
consul-xxxxxxxxxxxxxxxx                 1/1     Running   0             19h
mediation-xxxxxxxxxxxxxxxx              1/1     Running   1 (19h ago)   19h
auth-xxxxxxxxxxxxxxxx                   1/1     Running   0             19h
api-xxxxxxxxxxxxxxxx                    1/1     Running   0             19h
clustermgr-xxxxxxxxxxxxxx               2/2     Running   0             19h
repository-x                            1/1     Running   0             19h
topology-xxxxxxxxxxxxxxxx               1/1     Running   0             19h
oauth2-xxxxxxxxxxxxxxxx                 1/1     Running   2 (19h ago)   19h
group-xxxxxxxxxxxxxxxx                   1/1     Running   0             19h
```

### 4.2 Register the administrator credentials

1. Set the required variables.

```
dal_url="<dal_url>"
dal_user="administrator"
dal_password="<dal_password>"
```

| Variable | sample value / format | Remarks |
|---|---|---|
| dal_url | https://<vm_host_ip>:443 | For vm_host_name, give the IP Adress of the  VM| 
| dal_user | administrator | Give any username as you like |
| dal_password | password-dal | Give any password as you like|

2. Register your credentials 

```bash
curl "$dal_url/api/v3/initAdmin" \
  -H "accept: application/json, text/plain, */*" \
  -d "username=administrator&password=${dal_password}" \
  --compressed \
  --insecure
```

The output may be like this.
```
{"username":"administrator","roles":[{"name":"ADMINISTRATOR"}],"showSharedUserSC":false}[root@gan-rh1 bin]#
```

### 4.3 Connect to the platform hub

Register data access layer with the platform hub component. 

1. Retrieve the federated data access API key.
```bash
APIKEY=$(
  kubectl -n ibm-platform-hub \
    get secret itom-secrets \
    -o jsonpath='{.data.BACKEND_APIKEY}' |
  base64 -d
) && echo "$APIKEY"
```

2. Call the federated data access API 
```bash
JSON_BODY="{\"group_id\":\"0000-0000-0000-0000-default\",\"account_id\":\"0000-0000-0000-0000\",\"turbolite_endpoint\":\"${dal_url}\",\"turbolite_user\":\"${dal_user}\",\"turbolite_password\":\"${dal_password}\"}"

kubectl -n ibm-platform-hub exec deployment/ibm-itom-data-model-backend -- \
bash -c "curl -k -X POST https://localhost:7531/api/v1/registerGroupWithTurboLite \
  -H \"x-api-key: ${APIKEY}\" \
  -H \"Content-Type: application/json\" \
  -d '${JSON_BODY}'"
```

### 4.4 Accessing Turbolite

Now you should be in a position to access the turbo lite installed as part of this installation.

|Variable|Value|Description|
|---|---|---|
| Turbolite URL | https://<vm_host_name>:443 | For vm_host_name, give the IP Adress of the  VM| 
| User Id | administrator | value of the dal_user variable |
| Password | password-dal | value of the dal_password variable |

</details>

## 5. Installing capabilities
<details><summary>Click for more info</summary>

### 5.1 Attach Instana Capability to the Platform Hub

1. Replace the **<INSTANCE_URL>** in the below command with your instana url.

2. Run the below commnad to connect instana to hub.
```bash
cd $INSTALL_DIR/ibm-platform-hub/bin

./manage-product.sh --action=add --deployment-type=k8s \
  --product-id=instana \
  --instance-url=<INSTANCE_URL>\
  --namespace=ibm-platform-hub \
  --restart-hub=true
```
</details>

## 6. Accessing the Consoles

<details><summary>Click for more info</summary>

You can view all these consoles.

1. Access the Platform Hub UI using details retrieved above
2. Access the Keycloak using details retrieved above
3. Access the Turbolite UI using details retrieved above

</details>


## 7. Reference

<details><summary>Click for more info</summary>

Installing the platform hub
https://www.ibm.com/docs/en/concert-platform/3.0.4?topic=guide-installing-platform-hub

Configuring authentication
https://www.ibm.com/docs/en/concert-platform/3.0.4?topic=guide-configuring-authentication

Installing the data access layer
https://www.ibm.com/docs/en/concert-platform/3.0.4?topic=guide-installing-data-access-layer

Installing capabilities
https://www.ibm.com/docs/en/concert-platform/3.0.4?topic=guide-installing-capabilities

</details>
