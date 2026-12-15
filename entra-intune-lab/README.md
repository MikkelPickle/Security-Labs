# Entra join, Intune and device-based Conditional Access lab

A hands-on lab in my own Microsoft Entra ID tenant. I built a Windows 11 VM, Entra joined it, enrolled it in Intune automatically, made it compliant with a compliance policy, and used a Conditional Access policy to allow sign-ins only from compliant devices. The sign-in logs show the difference: the managed VM passes and my unmanaged host PC fails.

Built in December 2026 while preparing for Microsoft SC-300 (Identity and Access Administrator).

## What this lab shows

- Entra joining a Windows device, and the difference between **Entra joined** and **Entra registered**
- **Automatic MDM enrollment** into Intune (MDM user scope)
- An Intune **compliance policy** and a **configuration profile** (settings catalog)
- A **Conditional Access** policy that requires a compliant device, run in **report-only** mode first
- Reading **sign-in logs** to prove why a sign-in passed or failed (Device info, Conditional Access and Report-only tabs)
- Troubleshooting licensing, enrollment scope and join type

## How it fits together

![How the lab fits together](screenshots/00-lab-flow.png)

Intune never blocks a sign-in itself. It only sets the compliant flag on the device object in Entra, and Conditional Access reads that flag at sign-in.

## Environment

| Component | Details |
| --- | --- |
| Host | Stationary Windows PC with 16 GB RAM (no working host TPM) |
| Hypervisor | VirtualBox 7 with a virtual TPM 2.0, EFI and Secure Boot |
| VM resources | 8 GB RAM (half of the host) |
| Guest | Windows 11 Pro x64, device name `Intune-Lab` (build 10.0.26300) |
| Tenant | My own Entra ID lab tenant, already using Conditional Access with MFA, a break-glass account and PIM |
| Licences | Microsoft 365 E5 trial (includes Intune Plan 1 and Entra ID P2) |
| Test identity | Test user `lab.device`, member of the security group `SG-Lab-Devices-User` |

## Steps

### 1. Build the VM
Installed Windows 11 Pro in VirtualBox with a local account and TPM 2.0 turned on. Windows Home cannot be Entra joined, so Pro is required.

### 2. Prepare the tenant
- Created the test user `lab.device` and assigned a Microsoft 365 E5 licence.
- Created the security group `SG-Lab-Devices-User` and used it to target every policy, so nothing touched my admin or break-glass accounts.
- In the Intune admin center (Devices > Enrollment > Windows > Automatic Enrollment), set **MDM user scope** to the lab group.

### 3. Entra join and enroll
Joined the VM from Settings > Accounts > Access work or school > **Join this device to Microsoft Entra ID**, signed in as `lab.device`, and verified the result in three places:

`dsregcmd /status` on the VM shows `AzureAdJoined : YES`:

![dsregcmd shows AzureAdJoined YES](screenshots/01-dsregcmd-azuread-joined.png)

Entra shows the device as Microsoft Entra joined, managed by Intune and compliant:

![Entra device list](screenshots/02-entra-device-joined-compliant.png)

Intune shows the device as corporate-owned and compliant:

![Intune device list](screenshots/03-intune-device-compliant.png)

### 4. Compliance policy
Created the compliance policy **Lab - Windows Baseline** (Windows 10 and later), assigned to `SG-Lab-Devices-User`. It checks the firewall, Microsoft Defender Antimalware, real-time protection, up-to-date security intelligence, the minimum OS version and a password to unlock. All six settings report Compliant:

![Compliance policy setting states](screenshots/04-compliance-policy-settings.png)

The device is compliant with both the built-in default policy and my baseline:

![Device compliance per policy](screenshots/05-device-compliance-policies.png)

### 5. Configuration profile
Created a settings catalog profile that sets a logon banner (interactive logon message title and text). It shows on the VM before sign-in:

![Logon banner on the VM](screenshots/06-logon-banner-config-profile.png)

### 6. Conditional Access: require a compliant device
Created **CA-LAB-Require-Compliant-Device**:

| Setting | Value |
| --- | --- |
| Users | `SG-Lab-Devices-User` (break-glass account excluded) |
| Target resources | Office 365 |
| Grant | Require device to be marked as compliant |
| State | Report-only |

Report-only lets me see what the policy *would* do before it can lock anyone out.

### 7. Test and read the sign-in logs

**Sign-in from the managed VM: report-only Success**

The device is recognised as Azure AD joined, managed and compliant:

![VM sign-in basic info](screenshots/07-signin-vm-basic-info.png)
![VM sign-in device info: compliant, managed, Azure AD joined](screenshots/08-signin-vm-device-info.png)
![CA policy report-only Success](screenshots/09-signin-vm-ca-report-only-success.png)

**Sign-in from my host PC's browser: report-only Failure**

The same user signs in, but the device is unknown, not compliant and not managed. The policy would have blocked it because the grant control *Require compliant device* is not satisfied:

![Host sign-in basic info](screenshots/10-signin-host-basic-info.png)
![Host sign-in device info: not compliant, not managed, no join type](screenshots/11-signin-host-device-info.png)
![CA policy report-only Failure](screenshots/12-signin-host-ca-report-only-failure.png)
![Grant control not satisfied](screenshots/13-signin-host-grant-not-satisfied.png)

**What a blocked user sees**

The block page when the policy is enforced and the browser cannot prove the device is compliant. Chrome needs the Windows Accounts extension to pass the device identity; Edge does it on its own:

![You can't get there from here](screenshots/14-blocked-you-cant-get-there.png)

## Troubleshooting I ran into

| Problem | Cause | Fix |
| --- | --- | --- |
| Device did not enroll in Intune | The test user had no licence that includes Intune | Assigned a Microsoft 365 E5 licence to the test user |
| Device joined but showed *MDM: None* | **MDM user scope** was set to *None*, so joining did not trigger enrollment | Set MDM user scope to the lab group, then enrolled the device again |
| Device showed as **Microsoft Entra registered**, not joined | I used the *Sign in* / add work account flow, which only registers the device (the BYOD path) | Disconnected the account and used **Join this device to Microsoft Entra ID** instead |

The registered vs joined mistake was the most useful lesson. Registered means a personal device with a work account added. Joined means a corporate device whose identity lives in Entra. Only a joined (or hybrid joined) device gets a Primary Refresh Token with full device identity, which is what device-based Conditional Access relies on.

## What I learned

- Intune and Conditional Access have separate jobs. Intune evaluates the device and writes a compliant flag; Conditional Access reads that flag at sign-in.
- Licensing and enrollment scope are prerequisites. Without them, a device joins but is never managed.
- Report-only mode and the sign-in logs let me prove a policy's effect without risking a lockout.
- The sign-in log's Device info tab is the fastest way to see why a device-based policy passed or failed.
- Excluding the break-glass account from every Conditional Access policy is not optional.
