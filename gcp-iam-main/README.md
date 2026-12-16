# GCP Setup Guide: Users, Custom Roles, Service Accounts & VMs

This guide walks through five connected tasks in Google Cloud Platform:

1. Granting a user direct access via built-in IAM roles
2. Creating a custom IAM role with specific permissions
3. Assigning that custom role to a user
4. Creating a service account and attaching it to a VM
5. Testing storage and VM access from inside the VM

---

## Part 1: Add a User and Grant IAM Permissions

**Step 1 — Sign in to the GCP Console**
Go to: https://console.cloud.google.com
Select your project.

**Step 2 — Open IAM**
Navigate: `☰ Navigation Menu → IAM & Admin → IAM`
Click **Grant Access**.

**Step 3 — Add the User**
In the **New principals** field, enter the user's email address (e.g. `user@example.com`).

**Step 4 — Assign IAM Roles**
Click **Select a role** and choose the permissions the user needs. Common options:

| Role | Purpose |
|---|---|
| Viewer | Read-only access |
| Editor | Create/modify most resources |
| Compute Instance Admin (v1) | Manage Compute Engine VMs |
| Storage Object Admin | Manage objects in Cloud Storage |
| Storage Admin | Full Cloud Storage administration |
| Project IAM Admin | Manage IAM policies |
| Owner | Full control over the project (use with caution) |

You can assign multiple roles at once.

**Step 5 — Save**
Click **Save**. Access is granted immediately.

**Step 6 — User Signs In**
The user goes to https://console.cloud.google.com and signs in with the same Google account. They will see access according to the roles assigned.

---

## Part 2: Create a Custom IAM Role

Use this when built-in roles are too broad and you want to grant a narrower, specific set of permissions (e.g. "can manage VMs but nothing else").

**Step 1 — Open IAM & Admin → Roles**
Navigate: `☰ Navigation Menu → IAM & Admin → Roles`
Click **Create Role**.

**Step 2 — Enter Role Details**

| Field | Example |
|---|---|
| Title | Custom VM Admin |
| ID | customVmAdmin |
| Description | Can create, view, start, stop, and delete VM instances |

Click **Add Permissions**.

**Step 3 — Add Permissions**

*Project list*
```
apigee.projectorganizations.get
```
*View VMs*
```
compute.instances.get
compute.instances.list
compute.zones.list
compute.machineTypes.list
compute.images.list
compute.disks.list
compute.networks.list
compute.subnetworks.list
```

*Create VMs*
```
compute.instances.create
compute.disks.create
compute.instances.setMetadata
compute.instances.setTags
compute.instances.setLabels
```

*Delete VMs*
```
compute.instances.delete
compute.disks.delete
```

*Start / Stop / Restart (optional)*
```
compute.instances.start
compute.instances.stop
compute.instances.reset
```

*Use Service Accounts (recommended)*
```
iam.serviceAccounts.actAs
```
> Without this permission, users can't attach a service account to a VM during creation.

**Step 4 — Create the Role**
Click **Create**.

**Step 5 — Assign the Custom Role to a User**
Navigate: `IAM & Admin → IAM → Grant Access`
Enter the user's email → select your custom role (**Custom VM Admin**) → **Save**.

**If the user also needs to create VMs from the Console UI**, consider adding:
```
compute.firewalls.list
compute.networks.use
compute.subnetworks.use
compute.addresses.list
compute.globalOperations.get
compute.regionOperations.get
compute.zoneOperations.get
compute.instances.use
```
These let the user browse networks/subnets/firewall rules and monitor VM operations.

### Minimum Permissions Summary (Custom VM Admin)
```
compute.instances.create
compute.instances.delete
compute.instances.get
compute.instances.list
compute.instances.start
compute.instances.stop
compute.instances.reset
compute.disks.create
compute.disks.delete
compute.disks.list
compute.images.list
compute.machineTypes.list
compute.networks.list
compute.networks.use
compute.subnetworks.list
compute.subnetworks.use
compute.zones.list
compute.instances.setMetadata
compute.instances.setTags
compute.instances.setLabels
iam.serviceAccounts.actAs
```

---

## Part 3: Create a Service Account

**Step 1 — Log in to GCP Console**
https://console.cloud.google.com → select your project.

**Step 2 — Open Service Accounts**
Navigate: `☰ Navigation Menu → IAM & Admin → Service Accounts`
Click **+ CREATE SERVICE ACCOUNT**.

**Step 3 — Create the Service Account**

| Field | Example |
|---|---|
| Service account name | vm-storage-sa |
| Service account ID | vm-storage-sa |
| Description | Service account for VM and Cloud Storage access |

Click **Create and Continue**.

**Step 4 — Add IAM Roles to the Service Account**

- **Role 1:** Compute Instance Admin (v1) — manage Compute Engine VMs
- **Role 2:** Storage Admin **or** Storage Object Admin
  - Use **Storage Object Admin** if it only needs to upload/download objects.
  - Use **Storage Admin** for full bucket/object administration.

Click **Continue** → **Done**.

**Step 5 — Verify**
Go to `IAM & Admin → Service Accounts` and confirm `vm-storage-sa` appears in the list.

---

## Part 4: Create a VM and Attach the Service Account

**Step 6 — Create the VM**
Navigate: `Compute Engine → VM Instances → Create Instance`

| Field | Example |
|---|---|
| Name | my-vm |
| Region | (choose your region) |
| Machine Type | e2-medium |
| Boot Disk | Ubuntu 24.04 LTS |

**Step 7 — Attach the Service Account**
Scroll to **Identity and API Access** → **Service Account** → select `vm-storage-sa`.

For **Access Scopes**, either:
- Leave as **Allow full access to all Cloud APIs**, or
- Use the default and rely on IAM roles to control access (more secure/least-privilege).

Click **Create**. The VM launches with the service account attached.

---

## Part 5: Verify and Test Access from the VM

**Step 8 — Confirm the Service Account on the VM**
SSH into the VM, then run:

```bash
curl "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/email" \
  -H "Metadata-Flavor: Google"
```

Expected output:
```
vm-storage-sa@PROJECT_ID.iam.gserviceaccount.com
```

**Step 9 — Test Cloud Storage Access**

```bash
# List buckets
gcloud storage buckets list

# List objects in a bucket
gcloud storage ls gs://YOUR_BUCKET_NAME

# Upload a file
gcloud storage cp test.txt gs://YOUR_BUCKET_NAME/

# Download a file
gcloud storage cp gs://YOUR_BUCKET_NAME/test.txt .
```

**Step 10 — Test VM/Compute Permissions**

```bash
# List VM instances
gcloud compute instances list

# Describe a specific VM
gcloud compute instances describe my-vm --zone=YOUR_ZONE
```

---

## Quick Reference: Full Workflow Order

1. Grant a user access via IAM (built-in roles) **or**
2. Create a custom role with exact permissions needed → assign it to the user
3. Create a service account → assign it roles (Compute + Storage)
4. Create a VM → attach the service account to it
5. SSH into the VM → verify identity → test Cloud Storage and Compute commands
