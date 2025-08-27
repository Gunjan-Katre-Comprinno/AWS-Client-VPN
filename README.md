 
# AWS Client VPN Setup Guide

This guide provides a complete step-by-step walkthrough for setting up AWS Client VPN using OpenVPN easy-rsa and AWS CLI. Make sure to replace placeholder values like endpoint IDs, subnet IDs, and certificate ARNs with your actual AWS resource identifiers.

## 🔐 Step 1: Generate Certificates using OpenVPN easy-rsa

```bash
# Clone OpenVPN easy-rsa repository
git clone https://github.com/OpenVPN/easy-rsa.git
cd easy-rsa/easyrsa3

# Initialize PKI
./easyrsa init-pki

# Build Certificate Authority (CA)
./easyrsa build-ca nopass

# Generate Server Certificate
./easyrsa --san=DNS:server build-server-full server nopass

# Generate Client Certificate
./easyrsa build-client-full client1.domain.tld nopass
````

---

## 📁 Step 2: Organize Certificates

```bash
mkdir ~/custom_folder/
cp pki/ca.crt ~/custom_folder/
cp pki/issued/server.crt ~/custom_folder/
cp pki/private/server.key ~/custom_folder/
cp pki/issued/client1.domain.tld.crt ~/custom_folder/
cp pki/private/client1.domain.tld.key ~/custom_folder/
cd ~/custom_folder/
```

---

## ☁️ Step 3: Import Certificates to AWS ACM

```bash
# Server Certificate
aws acm import-certificate \
  --certificate file://server.crt \
  --private-key file://server.key \
  --certificate-chain file://ca.crt \
  --region us-east-1

# Client Certificate (optional)
aws acm import-certificate \
  --certificate file://client1.domain.tld.crt \
  --private-key file://client1.domain.tld.key \
  --certificate-chain file://ca.crt \
  --region us-east-1
```

---

## 🌐 Step 4: Create Client VPN Endpoint

* Navigate to: VPC Console → Client VPN Endpoints → Create
* Configure:

  * Client CIDR Block: `10.0.0.0/22`
  * Server Certificate ARN: select your uploaded cert
  * Authentication: Mutual (use same CA client cert)
  * Connection Logging: Enabled (optional)
  * Split Enabled
    
  
  <img width="1641" height="528" alt="image" src="https://github.com/user-attachments/assets/a3ec3373-17b8-462f-a252-d7c159911e69" />



---

## 🧩 Step 5: Associate Target Network

Associate any one of the private subnet, it will automatically route traffic to all subnet if Destination is 0.0.0.0/0. For specific subent add subnet CIDR as Destination CIDR

<img width="1574" height="276" alt="image" src="https://github.com/user-attachments/assets/2ffb56fa-cfc6-439a-b8a7-124d34973f22" />


---

## 🔐 Step 6: Configure Authorization Rules

<img width="1651" height="156" alt="image" src="https://github.com/user-attachments/assets/6143f161-d7d0-47a0-96e7-a516548df8bf" />

---

## ➕ Step 7: Add Routes (Keep it default)

Ensure split tunnel should be enabled, to route not vpn traffic to internet

<img width="1561" height="291" alt="image" src="https://github.com/user-attachments/assets/c4bc68ae-e86c-4c27-88af-f6013896fb8b" />


---

## 🔒 Step 8: Configure Security Groups

<img width="1649" height="483" alt="image" src="https://github.com/user-attachments/assets/9e51f64d-bfd3-41da-a313-a7a3ac7850f0" />

<img width="1652" height="477" alt="image" src="https://github.com/user-attachments/assets/826dc748-a215-45a2-b817-e51b92b0f30a" />

---

## 📤 Step 9: Export Client Configuration

<img width="1580" height="77" alt="image" src="https://github.com/user-attachments/assets/558a487b-a658-4ebc-b011-87b4c7ea68d5" />


## 📝 Step 10: Embed Client Cert & Key

After downloading configuration file, open in notepad and add following tags into it and past the relevant cert content into it

```bash
<ca>
-----BEGIN CERTIFICATE-----
...contents of ca.crt...
-----END CERTIFICATE-----
</ca>

<cert>
-----BEGIN CERTIFICATE-----
...contents of client1.crt...
-----END CERTIFICATE-----
</cert>

<key>
-----BEGIN PRIVATE KEY-----
...contents of client1.key...
-----END PRIVATE KEY-----
</key>
```
<img width="450" height="899" alt="image" src="https://github.com/user-attachments/assets/34f24f9e-6090-4e06-9307-6a01cd9d53d7" />


---

## 💻 Step 11: Connect from Client

### Install OpenVPN

```bash
# Ubuntu/Debian
sudo apt-get install openvpn

# macOS (Homebrew)
brew install openvpn

# Windows
Download OpenVPN GUI from [https://openvpn.net/](https://openvpn.net/)
```

### Connect

```bash
sudo openvpn --config client-config.ovpn
```

Or use OpenVPN GUI (Windows/macOS)

---

### Common Issues

* **Connection Timeout**: Check SGs, routes, and endpoint association.
* **Authentication Failed**: Verify certs, expiry, and embedding.
* **Resource Access Issues**: Review authorization rules and security groups.


## 📚 References

* [AWS Client VPN Administrator Guide](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/)
* [OpenVPN Documentation](https://openvpn.net/)
* [Client VPN endpoint TLS error | AWS re\:Post](https://repost.aws/)
