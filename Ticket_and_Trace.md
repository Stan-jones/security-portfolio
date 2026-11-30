# Lab 5: Trace the Traffic

> **Type:** On-call ticket reply
> 
> **Access:** Reader
> 
> **Skills:** Azure VNets and subnets, NSG rule evaluation, route tables and forced tunneling


---

## The Ticket

> *"Our new service can reach the customer-data storage account, but I don't understand why or how. Can someone walk me through the network path?"*

I traced the path hop by hop. Answers came from reading the live configuration in the portal with Reader access.

---

## The Trace

### 1. The VNet: *Where does the traffic start?*

**What I checked:** I opened `vnet` and looked at **Settings > Subnets** to find the subnet the app runs in. 

**What I found:** The workload lives in `snet-workload`, which is a /24 slice of the VNet's private address space. (omitted for flag)

**What it means for the path:** This subnet is the source of every packet in the trace.

<img width="1312" height="655" alt="image" src="https://github.com/user-attachments/assets/7cbf51c6-e733-4cb4-bb21-2e6034e46693" />

### 2. The NSG: *What does the filter at the subnet edge allow / deny?*

**What I checked:** I opened `nsg`, attached to the subnet and read the inbound and outbound rules. 

**What found:** Inbound has one custom rule to allow HTTPS (443) from a single IP, a custom catch-all deny, and Azure's default rules sit below them. 
There are no custom outbound rules, so outbound traffic uses Azure's defaults. 

**What it means for the path:** The workload is scoped inward, and the NSG doesn't block the app's outbound traffic to storage.

<img width="2272" height="936" alt="image" src="https://github.com/user-attachments/assets/800620ef-652b-4828-8b99-96e12a4e2257" />

### 3. The Route: *Where do outbound packets go, and why does some traffic ignore the route table?*

**What I checked:** I opened `rt-` and read **Settings > Routes**. 

**What I found:** It has a single user-defined route, `0.0.0.0/0`, sending traffic to a virtual appliance inside the VNet. 
This is a forced tunnel meant to put internet-bound traffic through inspection. 

<img width="1667" height="698" alt="image" src="https://github.com/user-attachments/assets/0a4b787a-68c2-4401-8936-d664c9227c80" />

### 4. The Private Endpoint: *How does a storage account with public access disabled become reachable?*

**What I checked:** I opened the private endpoint `pe-` and read **Settings > DNS configuration**. 

**What I found:** The endpoint's DNS config shows its own network interface with a private IP next to the storage account's FQDN & that IP falls inside the `snet-workload` range (from Hop 1).

**What it means for the path:** The lab states that public network access on the storage account is disabled, which makes the private endpoint the only way in.

**What it means for the path:** Azure routes each packet using the most specific matching route. The forced tunnel, `0.0.0.0/0`, matches every address but is the least specific route. 
The private endpoint automatically adds its own /32 system route. So traffic addressed to the endpoint takes the /32 route directly and doesn't reach the firewall.

<img width="2440" height="1049" alt="image" src="https://github.com/user-attachments/assets/94286829-103e-469c-8724-1d4725dcbb7c" />

### 5. *The Name: How did the app find the private address?*

**What I checked:** I opened the private DNS zone `privatelink.blob.core.windows.net` in the same resource group and read its record. 

**What I found:** An A record for the storage account points at the private endpoint's IP. 

**What it means for the path:** The app asks for the storage account by name, and the private DNS zone answers with the private IP.

<img width="2485" height="747" alt="image" src="https://github.com/user-attachments/assets/71b25c5b-b6b7-43c4-9e32-b0eae8159dc9" />

---

<details>
<summary>Why it works</summary>

The app asks for the storage account by name, and a private DNS zone answers that lookup with a private IP inside "your" own subnet. 
The packet never leaves the vnet and the NSG's outbound rules allow it. The endpoint's /32 system route outranks the forced-tunnel route, so the firewall appliance never sees the traffic.

</details>
