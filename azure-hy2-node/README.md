# Azure VM + sing-box (Hysteria2 over UDP/443)

## Files

| File | Purpose |
|---|---|
| `cloud-init.yaml` | Full first-boot provisioning: sing-box config, systemd unit, UDP buffer tuning, sing-box install, self-signed cert generation |
| `client.example.yaml` | Local test client (hysteria2 official client, SOCKS5 on 10897) |

`cloud-init.yaml` carries two placeholders — `__SERVER_NAME__` and `__HY2_PASSWORD__` — and generates the TLS key pair on first boot from `__SERVER_NAME__`, so no secrets or key material live in this repository.

## Deploy

```bash
export RG="hy2-jp-rg"
export LOC="japaneast"
export VM="hy2-jp"
export DNS_LABEL="hy2-jp-$(openssl rand -hex 3)"
export FQDN="${DNS_LABEL}.${LOC}.cloudapp.azure.com"
export HY2_PASSWORD="$(openssl rand -hex 16)"

az group create -n "$RG" -l "$LOC"

# SSH in, Hysteria2 in. Nothing else is exposed.
az network nsg create -n "${VM}NSG" -g "$RG" -l "$LOC"
az network nsg rule create -n allow-ssh -g "$RG" --nsg-name "${VM}NSG" \
  --priority 300 --protocol Tcp --destination-port-ranges 22 --access Allow
az network nsg rule create -n allow-hysteria2-udp -g "$RG" --nsg-name "${VM}NSG" \
  --priority 310 --protocol Udp --destination-port-ranges 443 --access Allow

# substitute placeholders, then pass as custom-data
sed -e "s|__SERVER_NAME__|${FQDN}|g" \
    -e "s|__HY2_PASSWORD__|${HY2_PASSWORD}|g" \
    cloud-init.yaml > /tmp/ci.yaml

az vm create -g "$RG" -n "$VM" -l "$LOC" \
  --image Ubuntu2404 --size Standard_B1s \
  --admin-username azureuser --generate-ssh-keys \
  --public-ip-sku Standard --public-ip-address-allocation static \
  --public-ip-address-dns-name "$DNS_LABEL" \
  --nsg "${VM}NSG" --custom-data /tmp/ci.yaml
```

`cloud-init` runs only on first boot. To re-apply later, push the same config through `az vm run-command invoke … --command-id RunShellScript`.

### Verify

```bash
az vm run-command invoke -g "$RG" -n "$VM" --command-id RunShellScript \
  --scripts "systemctl is-active sing-box; cat /var/log/sing-box-boot.txt; ss -lunp | grep 443"
```

Expected: `active` plus `udp UNCONN 0.0.0.0:443` from the sing-box process.

## Client side

Share link form:

```
hysteria2://<password>@<fqdn>:443?sni=<fqdn>&insecure=1#<remark>
```

A share link alone is enough for a peer to import the node — no config file or certificate needs to travel.

## Cost and limits

| Item | Price (japaneast, retail) |
|---|---|
| Standard_B1s | $0.0136/h ≈ $9.9/mo |
| Static IPv4 | $0.01/h ≈ $7.3/mo |
| Egress | 100 GB/mo free, then $0.12/GB |
