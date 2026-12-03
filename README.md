# Binge Watch Online: Cloud Deployment on Azure

Course-end Project 1: Deploying an Online Movie Watching Application on Cloud
Author: Funso | Platform: Microsoft Azure (Simplilearn sandbox) | Date: 3 December 2026

---

## 1. The problem and my solution (Task 1)

Binge Watch Online has a registration website that users around the world open. People were complaining that pages reload slowly. The cause is simple: every page and every static file is served from a single server, so someone far from that server waits longer, and all the traffic lands on one place.

I fixed it with two ideas:

1. **Move static files closer to users.** The static files live in Azure Storage and are served through a CDN (Content Delivery Network). A CDN keeps copies of files on servers around the world, so a visitor gets the file from a nearby location instead of from the origin.
2. **Send each visitor to the nearest copy of the site.** I deployed the site to two Azure regions and put Azure Traffic Manager in front. Traffic Manager works at the DNS level: when someone looks up the site name, it answers with the address of the best endpoint. It never carries the page traffic itself, which is exactly what the brief means by load balancing at the DNS level.

### Architecture

```
                 User looks up bingewatch-tm-1234.trafficmanager.net
                                   |
                         Azure Traffic Manager
                       (Performance routing, DNS level)
                         /                       \
        App Service (West US 3)           App Service (West US 2)
        bingewatch-eus-1234               bingewatch-eastus-1234

   Static files (index.html, thankyou.html)
        Azure Storage static website  <--origin--  Azure Front Door (CDN) edge locations --> users

   Team files: Azure Files share "teamshare"  <--mounted as Z:--  Windows VM
   DNS zone: bingewatch-demo.com (www CNAME -> Traffic Manager)
```

### Services I used and why

| Service | What it is | Why I chose it |
|---|---|---|
| Storage account (static website) | Cloud storage that can serve HTML, CSS, JS and images straight to browsers from a container called `$web` | Static files don't need a server. Storage is cheaper and scales better than serving them from a VM. |
| Azure Front Door Standard (CDN) | A global network of edge servers that cache content | Fixes the slow-load complaint for static content. Azure is replacing the older Azure CDN products with Front Door, so I used it. |
| App Service (x2) | Managed web hosting. Azure looks after the OS and patching (PaaS) | Quick to deploy, and I only manage the app. Two copies in two regions give Traffic Manager something to choose between. |
| Traffic Manager | DNS-based traffic router | The brief asks for DNS-level load balancing. Performance routing sends users to the lowest-latency endpoint. |
| Azure DNS | Hosts DNS records for a domain | Gives the site a friendly name that points at Traffic Manager. |
| Azure Files | A file share you can mount like a network drive (SMB) | Lets teammates share files, and a VM can mount it as a drive. |
| Windows VM | A virtual machine (IaaS) | Task 6: connect a VM to the storage service. |

All resources are in resource group `ODL-az-2500853`, which was provided by the sandbox.

![Resource list](screenshots/16-resource-list.PNG)

---

## 2. Governance approach (Task 2a)

**What I'm governing:** everything used for development, testing and production of the website, so that the right people can change the right things, costs are visible, and mistakes are hard to make.

### My approach

- **Separate environments.** Each environment gets its own resource group (`rg-bingewatch-dev`, `rg-bingewatch-test`, `rg-bingewatch-prod`). For stronger separation, production goes in its own subscription, with management groups above them so one policy set applies to all. This keeps test changes away from production and gives a clean billing boundary.
- **Naming convention.** `<type>-<project>-<region/env>-<id>`, for example `asp-bingewatch-eus`. Consistent names make resources easy to find and report on.
- **Tags on everything.** `project`, `env`, `owner` (and `costcenter` in a real company). Tags are how I filter cost reports and find who owns what.
- **Azure Policy.** Rules enforced automatically: allowed regions, tags required on every resource, allowed VM sizes and App Service tiers. This stops people creating expensive or unapproved resources in the first place.
- **RBAC (role-based access control).** Least privilege. Developers get Contributor on dev, testers get Reader on test, and only a small group gets Owner on production.
- **Resource locks.** A CanNotDelete lock on production resource groups to prevent accidental deletion.

### What I actually did in the sandbox

I applied the three tags `project = bingewatch`, `env = prod` and `owner = Funso` to every resource I created, and used one naming pattern throughout. The tag pages below show that the same set of resources carries all three tags. The sandbox also applied its own tags (`DeploymentId`, `LaunchType` and others), which is a good example of platform-applied tagging.

I did not configure Policy, RBAC changes or locks in the sandbox. Those parts are my recommended design, not something I built.

![Tags overview](screenshots/30-tags-overview.PNG)
![Resources tagged project: bingewatch](screenshots/30c-tagged-project-resources.PNG)

---

## 3. Billing and cost management approach (Task 2b)

**Goal:** track the billing life cycle and cost of everything hosting the website, separately from other workloads.

### My approach

- **Separate billing boundary.** Azure invoices per billing account, with billing profiles and invoice sections underneath. A separate subscription (or invoice section) for the website gives it its own line on the invoice.
- **Tag-based cost tracking.** In Cost Management, Cost analysis can group and filter by tag. With `project`, `env` and `owner` on everything, I can see the cost of the website, and of each environment, on its own.
- **Budgets and alerts.** A monthly budget for the project with alerts at 80% and 100%, so overspend is caught early.
- **Estimate before building.** Use the Azure Pricing Calculator to forecast cost, then compare with real spend.
- **Review regularly.** Azure Advisor for right-sizing and idle-resource recommendations; auto-shutdown on dev and test VMs; reservations or savings plans for steady production workloads.

### Where the money goes in this build

- **The two App Service plans** are always on and are the main recurring cost. The plans are different tiers (S1 in West US 3, P0v4 in West US 2) because of what the sandbox allowed. A real deployment would match them.
- **The VM** is billed while it is allocated. In dev and test I would enable auto-shutdown.
- **Front Door Standard** has a base fee plus usage charges.
- **Storage** is cheap, but the sandbox set the access tier to Cool. Cool costs more per read, so for a site that is read constantly I would switch the static content to Hot.
- **Application Insights** and its alert rule were created alongside the second web app. They are extra billable resources worth noting in a cost review.

My sandbox session expired before I captured the Cost Management and Budgets screens, so this section is written as an approach and is not backed by screenshots of those pages.

---

## 4. Implementation

### 4.1 Static content to Azure Storage (Task 3)

I used the storage account `store24992011` (East US) that the sandbox provided. In **Data management > Static website** I enabled static website hosting with `index.html` as the index document. This creates the `$web` container, which is the only container Azure serves as a public website. I then uploaded the two files from the project code, `index.html` and `thankyou.html`.

I opened the primary endpoint (`store24992011.z13.web.core.windows.net`) and the registration form loaded.

![Static website enabled](screenshots/03-static-website-enabled.PNG)
![Files in $web](screenshots/04-web-container-files.PNG)
![Site live from storage](screenshots/05-static-site-live.PNG)

### 4.2 App Service in two regions

I created two web apps so Traffic Manager would have two endpoints. Each App Service plan is tied to one region, so each app needed its own plan.

| | Web app 1 | Web app 2 |
|---|---|---|
| Name | `bingewatch-eus-1234` | `bingewatch-eastus-1234` |
| Region | West US 3 | West US 2 |
| Plan | `asp-bingewatch-eus` (S1) | `asp-bingewatch-eastus` (P0v4) |
| Runtime | .NET v4.0 on Windows | .NET v4.0 on Windows |

The names contain "eus" and "eastus" but the apps are in West US 3 and West US 2. The sandbox restricted regions, and a name can't be changed after creation, so the real regions are the ones above.

I deployed the code with the Kudu console (Advanced Tools): I removed the default `hostingstart.html` from `site/wwwroot` and dragged in `index.html` and `thankyou.html`. I chose this over GitHub deployment because the sandbox may block GitHub authorisation, and it is quicker for two static files.

![Web app 1 tags](screenshots/08-webapp-tags.PNG)
![Web app 1 overview](screenshots/09-webapp-overview.PNG)
![Web app 1 live](screenshots/10-webapp-live.PNG)
![Web app 2 overview](screenshots/14-webapp2-overview.PNG)
![Web app 2 live](screenshots/15-webapp2-live.PNG)

### 4.3 CDN endpoint (Task 4)

I created an **Azure Front Door Standard** profile, `cdn-bingewatch`, with the storage account's static website as the origin. The endpoint hostname is `bingewatch-cdn-1234-a0bpaqa0hdf6hnbr.a01.azurefd.net`. After the configuration finished propagating (Front Door can take up to 15 minutes), `/index.html` loaded from the endpoint.

To prove the CDN is caching, I requested the file twice with `curl.exe -I`:

- First request: `X-Cache: TCP_MISS` (the edge had to fetch the file from storage)
- Second request, six seconds later: `X-Cache: TCP_HIT` (served from the edge cache)

Caching worked with the default route settings.

![Front Door profile](screenshots/11-cdn-profile-endpoint.PNG)
![Front Door manager and route](screenshots/11b-front-door-manager.PNG)
![Site live from the CDN](screenshots/12-cdn-live.PNG)
![MISS then HIT](screenshots/13-cdn-cache-header.PNG)

### 4.4 Traffic Manager: DNS-level load balancing

I created the profile `bingewatch-tm-1234`:

- **Routing method: Performance.** The complaint is slow pages, so I want each user sent to the endpoint with the lowest latency for them. Priority, Weighted and Geographic solve different problems.
- **Health probe:** HTTPS, port 443, path `/index.html`, every 30 seconds, tolerating 3 failures. If an endpoint stops responding, Traffic Manager stops sending users to it.
- **Endpoints:** both web apps added as Azure endpoints (`ep-westus3` and `ep-westus2`). Both show **Online**.

I tested with `nslookup bingewatch-tm-1234.trafficmanager.net`. It returned the West US 3 web app (`20.118.138.140`), the same address shown on that app's overview. Traffic Manager picked the lowest-latency endpoint for my location and gave me its address, which is DNS-level load balancing working.

The browser showed a "Not secure" warning on the `trafficmanager.net` address because the HTTPS certificate belongs to `azurewebsites.net`. Traffic Manager is only a DNS alias, so this is expected. In production I would add a custom domain with its own certificate.

One difference from the lab's reference solution: it repeats the CDN in each region. Front Door is already global, so a second CDN would add nothing, and my Traffic Manager endpoints point straight at the web apps.

![Traffic Manager configuration](screenshots/17-tm-profile-config.PNG)
![Endpoints online](screenshots/18-tm-endpoints-online.PNG)
![Site via Traffic Manager](screenshots/19-tm-live.PNG)
![nslookup result](screenshots/20-tm-nslookup.PNG)

### 4.5 Azure DNS

I created the DNS zone `bingewatch-demo.com` and added a `www` CNAME record pointing to `bingewatch-tm-1234.trafficmanager.net`. The chain I intended is: `www.bingewatch-demo.com` -> Traffic Manager -> nearest web app.

**Limitation:** when I queried all four Azure name servers directly with `nslookup www.bingewatch-demo.com <name server>`, each returned "Non-existent domain". The record is correct in the portal. I could not confirm the cause from the sandbox. The domain is not registered or delegated to Azure, so public resolution was not expected to work, and I have documented the result as a limitation. In production I would register the domain and set the registrar's name servers to the four Azure ones.

![DNS zone overview](screenshots/21-dns-zone-overview.PNG)
![DNS records](screenshots/21-dns-zone-records.PNG)
![Lookups against Azure name servers](screenshots/22-dns-nslookup-limitation.PNG)

### 4.6 Shared storage for teammates (Task 5)

In the same storage account I created an Azure Files share called `teamshare` and uploaded `project-plan.txt` and `team-notes.txt`. I chose Azure Files over a blob container because it uses SMB, so teammates can mount it like a normal network drive.

![File share](screenshots/07-file-share-files.PNG)

### 4.7 Connecting a VM to the storage (Task 6)

I created a Windows VM, `vm-bingewatch-01` (Standard D2s v3, East US), and connected with Remote Desktop. A Linux VM was an option too, but the sandbox gave me Windows and the brief accepts either.

1. I checked that the VM could reach storage over SMB: `Test-NetConnection store24992011.file.core.windows.net -Port 445` returned `TcpTestSucceeded : True`. Port 445 is what Azure Files uses, and it is the usual thing to be blocked.
2. In the portal I opened **teamshare > Connect > Windows** and ran the generated script in PowerShell on the VM. It saves the storage credential and maps the share as drive **Z:**.
3. `dir Z:\` listed my two files and `type Z:\team-notes.txt` read one.
4. I wrote a new file from the VM with `"Written from the VM" | Out-File Z:\vm-test.txt`, then refreshed the share in the portal and `vm-test.txt` appeared. That proves access works in both directions.

The mount script contains the storage account key, so I redacted it in my screenshots and kept it out of this repository.

![VM overview](screenshots/24-vm-overview.PNG)
![Port 445 test](screenshots/25a-vm-port445-test.PNG)
![Share mounted](screenshots/25-vm-mount-ls.PNG)
![Z: drive in File Explorer](screenshots/26-vm-file-explorer.PNG)
![Write test](screenshots/27-vm-write-test.PNG)
![vm-test.txt in the portal](screenshots/28-share-shows-vm-file.PNG)

---

## 5. Results, limitations and what I would change

**What worked**
- Static files are served from storage and cached at the edge (MISS then HIT proven).
- The site runs in two regions and Traffic Manager routes by latency, with both endpoints healthy.
- A VM mounts the Azure Files share and can read and write.
- Every resource is tagged consistently.

**Limitations**
- The Azure DNS zone and `www` record are configured, but lookups against Azure's name servers returned "Non-existent domain" and I could not demonstrate resolution.
- Governance (Policy, RBAC, locks) and billing (Cost analysis, Budgets) are written as an approach. My sandbox session expired before I captured those screens.
- The two App Service plans are different tiers and the app names don't match their regions, both because of sandbox restrictions.
- The `trafficmanager.net` address shows a certificate warning because there is no custom domain.

**What I would change in production**
- Register a real domain, delegate it to Azure DNS, and add a custom domain and managed certificate in front of Traffic Manager.
- Use matching App Service plans, deployment from GitHub Actions instead of drag-and-drop, and the Hot access tier for the static content.
- Apply Azure Policy, RBAC and locks from day one, with separate resource groups or subscriptions for dev, test and production.

---

## 6. Repository contents

- `README.md`: this write-up
- `src/`: website source code (`index.html`, `thankyou.html`)
- `screenshots/`: numbered evidence screenshots referenced above
