<p align="center">
  Google Cloud Platform — SSH Keys Os Login
</p>

---

## Step-01: Introduction

Secure Shell (SSH) access is a fundamental part of managing Linux-based Virtual Machines (VMs) on **Google Compute Engine (GCE)**.  
Google Cloud provides multiple mechanisms to handle SSH authentication and user access, each serving different operational and security needs.

Understanding these methods is crucial for DevOps engineers and essential for the **Google Associate Cloud Engineer (GACE)** exam.

---

### SSH Access Management Methods in GCP

1. **Metadata-managed SSH Connections**
   - **Automatically Configured at Project Level:**  
     When connecting through the Google Cloud Console or `gcloud compute ssh`, temporary SSH keys are automatically created, stored in metadata, and used for authentication.
   - **Manually Managed via Metadata:**  
     You can manually generate SSH key pairs and upload the public key to **project** or **instance-level** metadata.
   - **Instance-Level SSH Keys:**  
     Keys added directly to a specific VM instance. These override project-level keys and provide granular access control.

2. **OS Login-managed SSH Connections (Recommended by Google)**
   - Integrates **Identity and Access Management (IAM)** with SSH access.  
   - Eliminates manual key management by mapping IAM user identities directly to Linux user accounts on VMs.  
   - Centralizes control, simplifies auditing, and enhances security compliance.

---

### Focus of This Section

In this guide, you’ll learn how to:
- Enable **OS Login** at the project level  
- Understand how OS Login changes SSH user authentication  
- Connect to VMs using both **Cloud Console** and **gcloud CLI**  
- Learn about **IAM roles** that define OS Login permissions for administrators and standard users  

---

## Step-02: Enable OS Login at Project Level

OS Login replaces traditional metadata-based SSH key management with IAM-based authentication.

### Steps to Enable OS Login

1. In the **Google Cloud Console**, navigate to:  
   **Compute Engine → Metadata → Edit**

2. Click **Add item**, then enter the following key-value pair:

   - **key:** `enable-oslogin`  
   - **value:** `TRUE`

3. Click **SAVE**

Once enabled, Google Cloud will ignore SSH keys stored in project or instance metadata.  
Access will instead be managed through **IAM roles** assigned to each user.

---

### Why Enable OS Login?

- Centralizes SSH access control through **IAM**  
- Automatically creates Linux accounts for authorized users  
- Simplifies access revocation when a user leaves the organization  
- Provides **audit logs** for login attempts and access activity  
- Enforces **organization-wide security policies**

---

## Step-03: Connect to a VM Instance Using SSH (Console)

You can now test OS Login by connecting directly through the **Google Cloud Console**.

1. Navigate to:  
   **Compute Engine → VM Instances → vm1**
2. Click **SSH → Open in Browser Window**

---

### Observation

When connected, you’ll notice a different **username format** than in metadata-managed connections.  
The username is derived from your full Google identity (email), with special characters replaced by underscores.

Example: ania_levelup_gmail_com@vm1:~$

---

### Key Difference

- **Metadata-managed SSH:**  
  Username = short form (e.g., `ania`)

- **OS Login-managed SSH:**  
  Username = full email address converted (e.g., `ania_levelup_gmail_com`)

---

## Step-04: Connect to VM Instance Using Cloud Shell or gcloud CLI

You can also connect using the `gcloud` command directly — either from **Cloud Shell** or your **local terminal**.

1. Go to **Compute Engine → VM Instances → vm1 → SSH → View gcloud command**
2. Copy the displayed command, for example:

```
gcloud compute ssh vm1 \
  --zone "us-central1-a" \
  --project "ania-levelup"
```

### What Happens Behind the Scenes

When connecting to a VM with **OS Login** enabled, the following process occurs:

1. **IAM validation:**  
   Google Cloud verifies that your user or service account has an IAM role that grants OS Login permissions.

2. **Linux user creation/update:**  
   Compute Engine automatically creates or updates a Linux user on the VM, mapped to your IAM identity.

3. **Temporary SSH key generation:**  
   A short-lived SSH key pair is generated and securely stored in your browser session or Cloud Shell environment.

4. **Authenticated session:**  
   You are logged in as your **IAM-linked Linux user**, without any static SSH keys stored in metadata.

---

## Step-05: Key Differences and Limitations

Once **OS Login** is active, authentication behavior changes significantly.

---

### You Can Connect Using

- **Google Cloud Console (Browser SSH)**  
- **`gcloud compute ssh` command** (from Cloud Shell or local terminal with Cloud SDK)

---

### You Cannot Connect Using

- **Third-party SSH clients** (e.g., PuTTY, Termius, MobaXterm)  
- **Manually managed SSH keys** stored locally (OS Login controls all authentication)

---

### Summary

- SSH keys are **no longer stored or managed in metadata**.  
- Authentication is **IAM-driven** and uses **short-lived keys**.  
- Access can be **revoked instantly** by removing the user’s IAM role.  
- All SSH login activity is automatically captured in **Cloud Logging** for auditing and compliance.

---

## Step-06: Assigning OS Login Roles — Admin and Non-Admin

When using OS Login, a user’s access level inside the VM is determined by their **IAM role assignment**.  
Each role defines whether the user connects as a standard user or with administrator (sudo) privileges.

---

### Common Roles

| **Role** | **IAM Role ID** | **Description** |
|-----------|------------------|-----------------|
| **OS Login User** | `roles/compute.osLogin` | Grants basic SSH access to the VM **without admin privileges**. The user can log in but cannot perform administrative actions such as installing software or editing system files. |
| **OS Login Admin** | `roles/compute.osAdminLogin` | Grants SSH access **with sudo (administrator)** privileges inside the VM. The user can manage services, users, and configurations. |

---

### Example: Assigning IAM Roles

```
# Grant admin-level SSH access
gcloud projects add-iam-policy-binding ania-levelup \
  --member="user:ania@gmail.com" \
  --role="roles/compute.osAdminLogin"

# Grant standard (non-admin) SSH access
gcloud projects add-iam-policy-binding ania-levelup \
  --member="user:student@example.com" \
  --role="roles/compute.osLogin"
```

### How Role Mapping Works

When a user connects to a VM using **OS Login**, Google Cloud dynamically maps their **IAM role** to the appropriate Linux permissions on the VM.

1. GCP checks the user’s assigned **IAM roles** for OS Login access.
2. Based on the role, Google Cloud provisions the corresponding Linux user account:

   - **`roles/compute.osLogin`** → creates a **standard Linux user** without administrative (`sudo`) privileges.  
   - **`roles/compute.osAdminLogin`** → creates a **Linux user with administrative (`sudo`) privileges**.

3. The Linux user account on the VM automatically reflects the user’s **IAM-based permissions**, ensuring consistent and secure role-based access control across your project **`ania-levelup`**.
