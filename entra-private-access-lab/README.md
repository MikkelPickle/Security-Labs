# Microsoft Entra Private Access (ZTNA) lab

A hands-on lab in my own Microsoft Entra ID tenant. I replaced the idea of a VPN with Microsoft Entra Private Access, part of Global Secure Access (GSA). A Windows 11 client with no network route to my lab server can still open an SMB share on that server, but only through the GSA client, and only when the signed-in user is assigned to the private app in Entra.

Built in December 2026, as a follow-up to my [Entra join, Intune and Conditional Access lab](../entra-intune-lab/README.md), which provided the Entra-joined, Intune-managed client.

## What this lab shows

- Installing a **Private Network connector** on an on-premises server and placing it in a connector group
- Publishing a private resource with **Quick Access** (an application segment for one IP and port)
- Enabling the **Private access traffic forwarding profile** and assigning it to a group
- Deploying the **Global Secure Access client** to a managed device as an Intune **Win32 app**
- Proving access three ways: a working path, a control test without the client, and a denied user
- Troubleshooting why a user who should have been blocked still got through

## How it fits together

![How the lab fits together](screenshots/00-lab-flow.png)

The client VM has no route to the server at all. The connector on the server keeps an outbound connection to Microsoft, so no inbound port is opened. Entra decides whether the user may use the app, and the connector carries the traffic to the server.

## Environment

| Component | Details |
| --- | --- |
| Hypervisor | VirtualBox 7 on my stationary Windows PC |
| Server VM | Windows Server, IP `10.10.10.10` on an internal VirtualBox network called **LabNet**, not domain joined |
| Server roles | Private Network connector (group **Lab - Europe**) and the SMB share **LabShare** with a `test.txt` file |
| Client VM | Windows 11 Pro `INTUNE-LAB` from the previous lab, Entra joined and Intune managed, on **NAT only** |
| Test identity | `lab.device`, member of the group used for the app and the profile |
| Licences | Microsoft 365 E5 trial plus Global Secure Access (Entra Suite) trial |

Because the client is on NAT and the server is on LabNet, the only possible path between them is the GSA tunnel. That makes every result in the tests below easy to trust.

## Steps

### 1. Install the Private Network connector
Downloaded the connector service from Global Secure Access > Connect > Connectors and sensors, installed it on the server and moved it into a new connector group, **Lab**. The connector shows as Active:

![Connector active in the Lab group](screenshots/01-connector-active.png)

### 2. Share a folder on the server
Created the share **LabShare** on the server with a test file inside:

![LabShare sharing properties](screenshots/02-labshare-on-server.png)

### 3. Publish the server with Quick Access
Configured the Quick Access app **LabConfig** on the **Lab - Europe** connector group, with one application segment: `10.10.10.10`, port `445`, TCP. The segment status is Success:

![Quick Access application segment](screenshots/03-quick-access-app-segment.png)

On the app's Users and groups page I set **Assignment required** to Yes and assigned the lab group, so only its members can use the app.

### 4. Turn on the Private access profile
Enabled the **Private access** traffic forwarding profile and assigned it to the same group. This tells the GSA client to tunnel traffic for the Quick Access segments:

![Private access profile enabled](screenshots/04-private-access-profile.png)

### 5. Deploy the GSA client with Intune
Packaged the Global Secure Access client installer as a Win32 app and assigned it in Intune:

![GSA client as a Win32 app in Intune](screenshots/05-gsa-client-intune-app.png)

Intune reports it as installed on `INTUNE-LAB` for `lab.device`:

![GSA client installed on the device](screenshots/06-gsa-client-installed.png)

## Tests

### Positive test: the share opens through GSA
With the GSA client running and `lab.device` assigned to the app, `net use` connects to the share:

![net use succeeds](screenshots/07-net-use-success.png)

And File Explorer opens it at `\\10.10.10.10\LabShare`:

![LabShare open in Explorer](screenshots/08-explorer-labshare.png)

The share still asks for a local account on the server, because the server is not domain joined. That is two separate locks: Entra controls the network path, and Windows controls the files.

### Control test: no GSA client, no route
With the GSA client turned off, the same VM cannot reach the server. `Test-NetConnection` times out on both ping and TCP 445:

![Test-NetConnection times out with GSA off](screenshots/09-gsa-off-timeout.png)

### Negative test: user not assigned
After removing the group from the LabConfig app, the GSA client is refused with **AADSTS50105**: the user is not assigned to the application.

![AADSTS50105 access denied](screenshots/10-ztna-access-denied.png)

## Troubleshooting I ran into

| Problem | Cause | Fix |
| --- | --- | --- |
| The unassigned user could still open the share | **Enable Device Access with Global Secure Access** was ticked on the app. It allows access based on the device, regardless of user assignment | Unticked it, so only user assignment decides. The negative test then failed as expected with AADSTS50105 |
| `Test-NetConnection` showed `TcpTestSucceeded : True` even when access was denied | The GSA client accepts the TCP connection locally before Entra has authorised the tunnel | Tested real access with `net use` and Explorer instead of trusting a TCP check |

The setting that had to be unticked:

![Enable Device Access unticked](screenshots/11-device-access-unchecked.png)

## What I learned

- Private Access gives per-app access instead of a VPN's whole-network access. The client only ever reaches the one IP and port I published.
- The connector only makes outbound connections, so the server needs no inbound firewall rule or public exposure.
- Three things must line up for access: the traffic profile, the app assignment and a running GSA client. Each test above removes one of them.
- Network access and resource access are separate. Getting through GSA does not log you in to the share.
- A successful TCP test is not proof of access when a local client sits in the path. Test with the real protocol.
- Read every checkbox on an app. One device-level option silently overrode user assignment.
