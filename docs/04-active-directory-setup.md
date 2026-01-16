# Identity & Control Plane (Windows AD)

## Domain Controller Setup
We deployed Windows Server 2022 on a KVM VM to serve as the identity provider for the lab.

### 1. AD Setup
- **Domain:** `corp.local`
- **Role:** Active Directory Domain Services (AD DS) and DNS Server.
- **Promotion:** The server was promoted to a new forest. DNS was automatically configured during this process.

### 2. Domain Join
The Windows 10 Client VM was joined to `corp.local` via System Properties. After joining, domain admin accounts were used to manage the endpoint.

## Group Policy Objects (GPOs)
To simulate an enterprise security posture, we configured several key GPOs:

### Security Policies
- **Password Policy:** Minimum 12-character passwords, complexity enabled, 60-day expiration.
- **Account Lockout:** 30-minute lockout after 5 failed attempts within 30 minutes.

### Workstation Restrictions
- **USB Block:** "All Removable Storage classes: Deny all access". This prevents data exfiltration via physical media.
- **Drive Mapping:** A logon script was created to map the enterprise file share (`\\fileserver\share`) to the `Z:` drive automatically upon user login.

### Verification
To force policy updates during testing:
```cmd
gpupdate /force
```
We verified these settings by attempting to plug in a virtualized USB device, which was successfully blocked by the OS.
