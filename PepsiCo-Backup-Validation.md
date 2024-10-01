# PepsiCo Backup Validation

## Overview

We are performing backups for the **PepsiCo** environments using an Azure DevOps pipeline, which is defined in the `pepco-devops-pipeline.yaml` file. The pipeline utilizes an agent hosted on **Jump Server 35**.

### Backup Environments

Backups are performed for three environments:
1. **Development (dev)**
2. **Production (prod)**
3. **Pre-production (preprod)**

Each environment has its own configuration file that stores variables specific to that environment.

### Backup Types

The following backups are taken for each environment:
1. **Cognos DB2 Backup**
2. **Velero Backup**
3. **PAW Backup**

---

## Validation of Backups

### 1. Cognos DB2 Backup

To validate the **Cognos DB2 Backup** (which includes both the DB2 online backup and DB2 config backup) for any environment (dev, prod, or preprod), follow these steps:

1. **Login to the Jump Server 35.**
2. **Login to the agent machine** as the user `iacsadm11`.
3. Navigate to the working directory (`pepco-backup`):
    - Path: `/data/iacsadm11-azdevops-agent/1/s/pepco-backup`


<img width="1296" alt="working directory" src="https://github.com/user-attachments/assets/2706a79b-5664-4494-b26f-cae78f192bad">

4. **Open the host file** for the relevant environment (dev, prod, or preprod) to get the details of the Cognos server.
5. **Login to the Cognos server** using the SSH command:
    ```bash
    ssh <Cognos_Server_IP>
    ```
6. Navigate to the backup location for the **DB2 Online Backup**:
    - Path: `/data/DB2/online-backup-db2`



<img width="1059" alt="online_baackup_db2" src="https://github.com/user-attachments/assets/0439e61a-c551-485c-ba52-bb43bb24609d">

7. Navigate to the backup location for the **DB2 Config Backup**:
    - Path: `/data/DB2/backup-conf`

---

<img width="936" alt="config backup_db2" src="https://github.com/user-attachments/assets/b963029d-daf0-4c0b-8192-2eab9054e11d">

8. Verify that both the online and config backups have been successfully created.

---

### 2. Velero Backup

To validate the **Velero Backup** for any environment (dev, prod, or preprod), follow these steps:

1. **Login to the Jump Server 35.**
2. **Login to the agent machine** as the user `iacsadm11`.
3. **Login to the OpenShift cluster** of the specific environment using the following command:

    ```bash
    oc login --server=https://<ocserver-url>:<port> -u <username> -p <password>
    ```

    - Replace `<ocserver-url>` with the OpenShift server URL of the environment.
    - Replace `<port>` with the appropriate port number (e.g., `6443`).
    - Replace `<username>` and `<password>` with the correct credentials for the environment.

4. **List Velero Backups** for the specific environment using the following command:

    ```bash
    velero get backup
    ```
<img width="1252" alt="velero_get_backup_dev" src="https://github.com/user-attachments/assets/48b1e396-c109-4ec5-8ef6-f9c4b44bdffd">


5. Verify that Velero backups for the specific environment have been successfully created.

---

### 3. PAW Backup

To validate the **PAW Backup** for any environment (dev, prod, or preprod), follow these steps:

1. **Login to the Jump Server 35.**
2. **Login to the agent machine** as the user `iacsadm11`.
3. **Login to the OpenShift cluster** of the specific environment using the following command:

    ```bash
    oc login --server=https://<ocserver-url>:<port> -u <username> -p <password>
    ```


4. **Navigate to the backup location** for the PAW backup:
    - Path: `/data/backup`

<img width="996" alt="paw_backup_folder" src="https://github.com/user-attachments/assets/1022e945-0b26-40b1-8418-34b796bd6351">


5. **Go to any folder of the environment** to list the successfully created PAW backups and open the generated backup to see the details of the backup.


<img width="996" alt="environment_folder_ls" src="https://github.com/user-attachments/assets/308df896-6d65-4c26-af7c-117067e06275">

<img width="996" alt="inside_paw_backup" src="https://github.com/user-attachments/assets/9a9d080f-7f2d-4e26-a63b-1e8843e8f02e">


6. Verify that PAW backups for the specific environment have been successfully created.

---

## Conclusion

Each environment (dev, prod, preprod) has specific backups that need validation. Ensure that all steps outlined above are completed for each environment to guarantee the success of the backup and restore processes.

