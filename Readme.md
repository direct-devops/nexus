# Install Nexus on an Azure VM with a Load Balancer (Portal, step by step)

**What you will build**

    Browser -> Public IP -> Load Balancer (80 -> 8081, 2222 -> 22) -> VM (no public IP) -> Data disk

**Before you start**

- An Azure subscription with permission to create resources
- Your public IP address (search "what is my IP"), written below as `YOUR_IP`
- A terminal with SSH (PowerShell, Terminal or Git Bash)

Use the same region for every resource. This guide uses **Central India**. The resources are billable.

---

## Step 1: Create a resource group

1. Sign in to https://portal.azure.com.
2. Search **Resource groups** and select **Create**.
3. Name: `nexus-rg`. Region: **Central India**.
4. Select **Review + create**, then **Create**.

## Step 2: Create the network security group (NSG)

1. Search **Network security groups** and select **Create**.
2. Resource group `nexus-rg`, name `nexus-nsg`, region Central India. Create it.
3. Open it, go to **Settings > Inbound security rules**, and **Add** these two rules:

| Field | Rule 1 | Rule 2 |
|---|---|---|
| Source | IP Addresses: `YOUR_IP/32` | Service Tag: `AzureLoadBalancer` |
| Source port ranges | `*` | `*` |
| Destination | Any | Any |
| Destination port ranges | `22,8081` | `8081` |
| Protocol | TCP | TCP |
| Action | Allow | Allow |
| Priority | 100 | 110 |
| Name | `allow-clients` | `allow-lb-probe` |

## Step 3: Create the virtual network

1. Search **Virtual networks** and select **Create**.
2. Resource group `nexus-rg`, name `nexus-vnet`, region Central India.
3. On **IP addresses**, use address space `10.10.0.0/16`.
4. Add or edit a subnet: name `nexus-subnet`, range `10.10.1.0/24`, network security group `nexus-nsg`.
5. Select **Review + create**, then **Create**.

## Step 4: Create the virtual machine

Search **Virtual machines**, then **Create > Azure virtual machine**.

**Basics**
- Resource group: `nexus-rg`. Name: `nexus-vm`
- Region: Central India
- Image: **Ubuntu Server 24.04 LTS (x64)**
- Size: `Standard_D4s_v5` (4 vCPU, 16 GB)
- Authentication: **SSH public key**, username `azureuser`
- SSH public key source: **Generate new key pair**, name `nexus-key`
- Public inbound ports: **None**

**Disks**
- OS disk: Premium SSD
- Select **Create and attach a new disk**: 128 GiB, Premium SSD, LUN `0`

**Networking**
- Virtual network `nexus-vnet`, subnet `nexus-subnet`
- Public IP: **None**
- NIC network security group: **None** (the subnet already has one)

Select **Review + create**, then **Create**. Download the private key `nexus-key.pem` when asked.

## Step 5: Create the load balancer

Search **Load balancers** and select **Create** (choose Standard Load Balancer if asked).

**Basics**
- Resource group `nexus-rg`, name `nexus-lb`, region Central India
- SKU **Standard**, type **Public**, tier **Regional**

**Frontend IP configuration > Add**
- Name `public`
- Public IP address: **Create new**, name `nexus-lb-pip`

**Backend pools > Add**
- Name `nexus-backend`, virtual network `nexus-vnet`
- Configuration: NIC
- Under IP configurations, **Add** `nexus-vm`

**Inbound rules > Add a load balancing rule**
- Name `http-to-nexus`
- Frontend `public`, backend pool `nexus-backend`
- Protocol TCP, port `80`, backend port `8081`
- Health probe **Create new**: name `nexus-status`, protocol **HTTP**, port `8081`, path `/service/rest/v1/status`, interval `15`
- Idle timeout: `30` minutes
- SNAT: **Use outbound rules**

**Outbound rules > Add**
- Name `outbound`, frontend `public`, backend pool `nexus-backend`
- Protocol All
- Port allocation: manual, `1024` ports per instance

Select **Review + create**, then **Create**.

## Step 6: Add the SSH NAT rule

1. Open `nexus-lb`, then **Settings > Inbound NAT rules > Add**.
2. Name `ssh`, type **Azure virtual machine**, target `nexus-vm` and its IP configuration.
3. Frontend IP `public`, frontend port `2222`, backend port `22`, protocol TCP.
4. Save.

Copy the public IP from `nexus-lb-pip`. It is written below as `LB_IP`.

## Step 7: Connect to the VM

On Linux or macOS, first protect the key:

```bash
chmod 400 nexus-key.pem
```

Then connect:

```bash
ssh -i nexus-key.pem -p 2222 azureuser@LB_IP
```

## Step 8: Prepare the data disk

Run these on the VM. **Format only the new, empty disk. `mkfs` erases data.**

```bash
ls -l /dev/disk/azure/scsi1/lun0          # must exist
sudo blkid /dev/disk/azure/scsi1/lun0     # must print nothing for a new disk

sudo mkfs.ext4 -L nexusdata /dev/disk/azure/scsi1/lun0
sudo mkdir -p /opt/sonatype-work
echo 'LABEL=nexusdata /opt/sonatype-work ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo mount /opt/sonatype-work
df -h /opt/sonatype-work                  # should show about 125G
```

## Step 9: Download and install Nexus

Nexus 3.99.2 includes Java, so you do not install Java separately.

```bash
sudo useradd --system --home-dir /opt/nexus --shell /bin/bash nexus

cd /tmp
FILE=nexus-3.99.2-01-linux-x86_64.tar.gz
curl -fLO https://download.sonatype.com/nexus/3/$FILE
echo "$(curl -fsSL https://download.sonatype.com/nexus/3/$FILE.sha256 | awk '{print $1}')  $FILE" | sha256sum -c -
```

Continue only if the last command prints `OK`.

```bash
sudo tar -xzf $FILE -C /opt
sudo ln -sfn /opt/nexus-3.99.2-01 /opt/nexus
sudo chown -R nexus:nexus /opt/nexus-3.99.2-01 /opt/sonatype-work
```

## Step 10: Run Nexus as a service

```bash
sudo tee /etc/systemd/system/nexus.service > /dev/null <<'EOF'
[Unit]
Description=Sonatype Nexus Repository
After=network-online.target
Wants=network-online.target
RequiresMountsFor=/opt/sonatype-work

[Service]
Type=forking
User=nexus
Group=nexus
LimitNOFILE=65536
ExecStart=/opt/nexus/bin/nexus start
ExecStop=/opt/nexus/bin/nexus stop
Restart=on-abort
TimeoutSec=600

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now nexus
```

## Step 11: Verify

Wait a few minutes, then run:

```bash
sudo systemctl status nexus
curl -i http://localhost:8081/service/rest/v1/status    # expect HTTP 200
```

In the portal, open `nexus-lb` and check **Monitoring > Insights** (or the **Health Probe Status** metric). The backend should be healthy.

## Step 12: First login

1. Open `http://LB_IP` in your browser.
2. Get the initial password on the VM:

   ```bash
   sudo cat /opt/sonatype-work/nexus3/admin.password
   ```

3. Sign in as `admin`, set a new password, choose your anonymous access setting and accept the licence terms.

---

## Troubleshooting

| Problem | What to check |
|---|---|
| SSH times out | `YOUR_IP` in the NSG rule (it may have changed), and the NAT rule |
| Download fails on the VM | The outbound rule and the VM's membership of the backend pool |
| Page does not open | Service status, probe path and port, NSG rules |
| Service stops | `sudo tail -100 /opt/sonatype-work/nexus3/log/nexus.log` |

## Before production use

- Traffic is plain HTTP. Add TLS (Application Gateway, or Nginx on the VM) before real use.
- One VM is not highly available.
- Back up the data disk. Use PostgreSQL for larger workloads.

## Clean up

Delete the `nexus-rg` resource group. **This permanently removes the VM, disks and all Nexus data.**
