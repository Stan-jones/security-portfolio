# Lab 6: Following the Secret

> **Type:** On-call ticket (data-and-secrets trace)
> **Access:** Reader, plus Key Vault Secrets User on one vault


## The Ticket

A developer asked how their app reaches customer data. Their service reads a connection string from Key Vault, but they had never traced where it leads. 
They wanted to know what the app touches, how it's reached, and whether anything is exposed to the internet..

## The Trace

### 1. The Data: Where does the data live?

I opened the storage account and read its Overview page. It's a StorageV2 account with geo-zone-redundant storage (GZRS). 
Its blob endpoint is the address that shows up in connection strings and app config. This matches what the app team said they were using.

<img width="1665" height="359" alt="image" src="https://github.com/user-attachments/assets/f0471780-a33a-4a88-9241-2297946b9932" />
<img width="2006" height="810" alt="image" src="https://github.com/user-attachments/assets/b0807641-5297-4501-910c-5c96ea37ec29" />


### 2. The Key Posture: Is identity the only way in?

Next I checked the Configuration blade and then Access control (IAM) > Check access. Storage account key access is **disabled**, so nobody can get in with an account key. 
One user-assigned managed identity has a blob read/write/delete role on the storage account. This role includes delete.. so it's worth asking whether the app *really* needs it..

<img width="608" height="467" alt="image" src="https://github.com/user-attachments/assets/69e59b52-3aa2-47dd-a36a-47cf91c03b80" />

<img width="2526" height="802" alt="image" src="https://github.com/user-attachments/assets/edd19e41-41cd-449f-ab5c-f9b448994667" />
<img width="970" height="507" alt="image" src="https://github.com/user-attachments/assets/c68f462b-3acf-482d-b8e0-aa31a9e4c32c" />





### 3. The Network: How does traffic get there without going public?

I opened the Networking blade and the private endpoint's DNS configuration. Public network access is **disabled**, and there is one approved private endpoint with a private IP. 
The app reaches the data through that private address inside the VNet. Someone outside the VNet can't use the connection string, even if they steal it.

> 📸 **[Screenshot: Private endpoint DNS configuration. Blur the IP, hostname, NIC name, and your username.]**
<img width="1273" height="799" alt="image" src="https://github.com/user-attachments/assets/16785587-c9dd-4278-8e09-c7ad708819ff" />
<img width="1109" height="404" alt="image" src="https://github.com/user-attachments/assets/e52d50ff-116a-4d25-8bf3-fcdcd038696a" />
<img width="2197" height="526" alt="image" src="https://github.com/user-attachments/assets/79424170-89b9-4ad2-93ff-55d003c70c65" />




### 4. The Secret: ..how does the app get its connection string?

I opened the vault, went to Secrets, and read the current version of the connection-string secret. 
<img width="1562" height="688" alt="image" src="https://github.com/user-attachments/assets/b531d7be-ff42-4533-a9b1-91145ce5c759" />
<img width="1209" height="820" alt="image" src="https://github.com/user-attachments/assets/99411e2e-0dec-4d15-bb9b-1772b6fe81a5" />

Key Vault Secrets User was assigned on that vault (Reader alone can't read secret values). 
<img width="2150" height="520" alt="image" src="https://github.com/user-attachments/assets/fd1b47b3-313e-447e-a2e8-ce563208e814" />

 *The lab explains that the app does the same thing safely: it signs in to the vault with its managed identity and reads the secret.*
*No connection string in a config file, no key on a wiki page, nothing accidentally saved in a repo..*


## **The answer for the developer(s):** 
The connection string leads to a storage account with keys off, public access off, and a private endpoint as the only way in. The app is not exposed the way they feared.

### 5. The Second Copy: The ticket didn't mention that...

The ticket could have been closed by #4.. however, looking in the resource group, I found a **second storage account**, a backup. 
<img width="1278" height="132" alt="image" src="https://github.com/user-attachments/assets/51ac7661-0b30-4787-8595-75b6a226260c" />
Its Networking blade showed public network access **Enabled** and blob public access **allowed**...
<img width="904" height="752" alt="image" src="https://github.com/user-attachments/assets/aa53acc8-5ef2-429b-be74-6244123dd862" />
---
To prove it, I opened the container's public listing in a private browser window signed in to nothing. It listed the files with no login, and opening the export file's URL showed its contents. 
<img width="2485" height="648" alt="image" src="https://github.com/user-attachments/assets/953812f5-32d3-447f-b54f-d9cf747a4ea1" />
<img width="2415" height="493" alt="image" src="https://github.com/user-attachments/assets/108cb3e0-9f1a-4eec-bd8c-f639d43c2da1" />

**How this can happen:** Maybe a developer needed a copy of the customer database for a quick test and the secure path was annoying.. so they made a throwaway account, 
put an export in a public container, and moved on. The test ended, but the account and the data stayed.

---

## The Lesson

**Hardening applies to every place the data lives, not just the one you checked.** Every control on the primary account was correct, 
and none of it mattered because a forgotten copy sat next to it with no protection. Attackers don't fight the hardened path. 
They look for the copy you forgot. 


---

## What I Would Recommend

1. **Lock down or delete the backup account now.** Make the container private, turn off public access, and remove the export if it's not needed.
2. **Treat the exported data as exposed**, and find out how long it was public (if possible).
