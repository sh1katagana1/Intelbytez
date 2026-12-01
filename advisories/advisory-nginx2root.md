# Advisory - NGINX2Root 

***

## Executive summary
On November 18, 2026, Xint disclosed five independent memory-safety vulnerabilities in NGINX. A separate Linux kernel SCTP vulnerability can turn initial worker-level compromise into host-root compromise. Researchers demonstrated this chain against cloud infrastructure and a Docker deployment. Authentication is not required for the disclosed remote entry points. The most broadly applicable flaw, CVE-2026-123007, affects HTTP/2 configurations dating back to 2015. 

The business risk includes service outages, unauthorized access to application traffic and secrets, modification of infrastructure, and potential compromise of adjacent systems. These consequences are conditional on the deployment and attacker success, exposure does not establish compromise.

### Recommendations
1. Perform emergency inventory and patching
2. Prioritize internet-facing origins and ingress services
3. Initiate retrospective hunting. 
4. Require separate verification of both NGINX and the host kernel. 
5. Do not treat WAF coverage or containerization as sufficient remediation.

The vendor lists all five as fixed in mainline 1.31.9 and stable 1.30.7. A subsequent advisory lists 1.31.10 and 1.30.8 as fixes for another TLS vulnerability. Prefer the latest supported security-patched release or distribution backport.

## CVEs

| CVE | Vulnerable upstream range | Required feature or condition | Defect |
|---|---|---|---|
| CVE-2026-123007 | 1.9.5–1.31.8 | HTTP/2 enabled | Flow-control arithmetic / heap corruption |
| CVE-2026-123633 | 1.19.7–1.31.8 | HTTP/2 reverse proxy; connection-slot pressure | Use-after-free |
| CVE-2026-121810 | 1.25.0–1.31.8 | HTTP/3; upstream forwarding in demonstrated scenario | Use-after-free |
| CVE-2026-123634 | 0.6.18–1.31.8 | Dynamic upstream DNS resolution and subrequests | Use-after-free |
| CVE-2026-113425 | 0.5.33–1.31.8 | Mail proxy with HTTP authentication | Use-after-free |

Ranges are from the current upstream advisory, rather than initial research configuration-specific dates. Distribution backports can make older-looking versions safe. F5 scores the five vulnerabilities 8.1 under CVSS 3.1 and 9.2 under CVSS 4.0, as reported by Cloudflare. High attack complexity does not mean authentication is needed. Enterprise priority should reflect public reachability, privilege boundaries and criticality rather than base score alone.

## What is NGINX?
NGINX (pronounced "Engine-X") is a web server software that helps websites and applications handle requests from users. Think of NGINX as a receptionist or traffic controller for a website. When someone visits a website, NGINX helps decide where that request should go and makes sure the right content gets returned.

Imagine you open your browser and type: www.example.com. What happens behind the scenes?
1. Your browser sends a request to the website's server.
2. The server receives the request.
3. The server processes the request or finds the requested file.
4. The server sends a response back to your browser.
5. Your browser displays the website.

NGINX can sit between the browser and your application's backend. NGINX can serve static files directly to users. For example:
1. HTML files
2. CSS files
3. JavaScript files
4. Images
5. Videos

If someone visits your website and requests a logo, NGINX can find the image and send it directly to their browser. In this sense, NGINX is operating as a web server.

It can also operate as a Reverse Proxy. Imagine you have a backend application running on port 3000. Instead of users accessing your application directly, they access NGINX first. NGINX forwards their requests to your backend application. For example:
1. User visits www.mywebsite.com.
2. NGINX receives the request.
3. NGINX forwards it to your backend running on localhost:3000.
4. Your backend processes the request.
5. NGINX sends the response back to the user.

Your backend application doesn't need to be directly exposed to the internet. NGINX acts as a gateway between users and your application.

It can also operate as a Load Balancer. Imagine your website becomes popular. You now have three backend servers:
* Server 1
* Server 2
* Server 3

If 10,000 users visit your website, sending all requests to one server might overload it. NGINX can distribute requests across all three servers. 

It can also do SSL/TLS termination. You probably noticed that websites use: https://www.example.com. NGINX can manage SSL/TLS certificates and handle encrypted HTTPS connections. This means:
* Users connect securely to NGINX.
* NGINX decrypts incoming requests.
* NGINX forwards requests to your backend.

This is commonly called SSL/TLS termination. 

NGINX uses configuration files to determine how requests should be handled. A simple example:
```
server {
    listen 80;

    server_name mywebsite.com;

    location / {
        proxy_pass http://localhost:3000;
    }
}
```
In this example, NGINX forwards requests to an application running on port 3000.

## What is HTTP/2?
HTTP stands for Hypertext Transfer Protocol. It is a communication protocol that allows your browser and a web server to communicate. HTTP has evolved over time. The two versions you'll commonly hear about are HTTP/1.1 and HTTP/2. Think of them as two different ways of organizing communication between a browser and a server.

The biggest difference is how HTTP/2 handles multiple requests via multiplexing. Imagine visiting a website that needs:
* One HTML file.
* Three CSS files.
* Five JavaScript files.
* Ten images.

That's 19 resources. With HTTP/2, the browser can send multiple requests through a single TCP connection without waiting for each response to finish before starting the next one. This is called multiplexing. For HTTP/2, each request-response exchange belongs to a separate stream. For example:

* Stream 1 - Homepage
* Stream 3 - Logo
* Stream 5 - CSS file
* Stream 7 - JavaScript
* Stream 9 - Product image

All of these can travel through the same TCP connection. There is also the concept of HTTP/2 Frames. HTTP/1.1 primarily communicates using readable text messages. HTTP/2 uses a binary protocol. Instead of sending an entire request as one continuous text message, HTTP/2 breaks communication into smaller units called frames. Think of frames as small packages containing pieces of information. An HTTP/2 frame contains:
* Length - Size of the frame payload
* Type - What kind of frame it is
* Flags - Additional information
* Stream ID - Which stream the frame belongs to
* Payload - Actual data

HTTP/2 also uses a concept called flow control. Imagine you're downloading a 100 MB file. The server doesn't necessarily send all 100 MB immediately. Your computer might not be ready to receive all that data at once. HTTP/2 uses something called flow control to manage how much data can be sent. 
1. The receiver tells the sender how much data it can accept.
2. The sender transmits data within that limit.
3. When the receiver is ready for more, it sends a WINDOW_UPDATE frame.
4. The sender can then send more data.

HTTP/2 actually maintains two flow-control windows:
* Stream-level window: Controls data for an individual stream.
* Connection-level window: Controls data across the entire connection.

Another feature of HTTP/2 is HPACK, which compresses HTTP headers. If your browser makes 20 requests, many headers are repeated. Sending all of them repeatedly wastes bandwidth. HPACK reduces this overhead by compressing header information. It uses:
* Static tables.
* Dynamic tables.
* Header field encoding.

NGINX must correctly process and manage these compressed headers.

Now let's connect everything. When NGINX receives an HTTP/2 connection, it must:
1. Receive binary frames.
2. Identify their frame types.
3. Identify the associated streams.
4. Process HTTP headers.
5. Track flow-control windows.
6. Manage memory for the incoming data.
7. Send appropriate responses.

Every step requires careful memory management. A programming mistake can cause problems such as:
* Incorrect memory calculations.
* Invalid memory access.
* Memory corruption.
* Application crashes

For NGINX2Root, HTTP/2 itself isn't inherently vulnerable. A vulnerability typically exists in a particular software implementation, such as a specific version of NGINX. HTTP/2 is important to NGINX2Root because some of the vulnerabilities in the attack chain are triggered by bugs in how NGINX processes HTTP/2 traffic.

## What is NGINX2Root?
The NGINX2Root research, disclosed on November 18, 2026, describes five separate NGINX vulnerabilities and a separate Linux kernel vulnerability. They can be chained together to achieve root access, but be aware, these are five separate vulnerabilities, not five steps that must all be exploited together Think of the attack as a sequence:
1. Attacker contacts NGINX - An attacker sends specially crafted network traffic. No login is required for the demonstrated attack paths.
2. NGINX gets confused - A flaw in how NGINX manages computer memory causes memory corruption.
3. Attacker gains code execution - The attacker can potentially make the NGINX worker execute unauthorized commands.
4. Attacker attempts privilege escalation - The attacker combines this access with a separate Linux kernel vulnerability.
5. Root access - The combined attack can potentially give the attacker root access to the underlying Linux host

NGINX uses memory to keep track of incoming connections and requests. One of the NGINX2Root vulnerabilities involves HTTP/2 flow control. Think of HTTP/2 flow control as a traffic allowance:
1. NGINX allows a certain amount of data to be sent.
2. The client must follow the allowance.
3. NGINX tracks how much data has been sent and received.

The vulnerability causes NGINX to incorrectly calculate that allowance under certain conditions. This can lead to an invalid memory operation. A simple analogy:
1. Imagine a bank account with a $100 spending limit.
2. Due to a calculation error, the bank thinks you have $200 available.
3. That incorrect calculation lets an operation go beyond the amount of memory it should be allowed to access.

This is broadly what happens with the HTTP/2 memory-accounting vulnerability. 

Normally, NGINX workers run with restricted permissions. But if an attacker obtains code execution as the NGINX worker, they have already compromised part of the server. The additional Linux kernel vulnerability can potentially turn that limited access into root access. This is particularly concerning for Docker environments because the demonstrated attack chain can escape the container and compromise the underlying host. 

## HTTP/2 Related Bugs
The first vulnerability is CVE-2026-123007. It involves HTTP/2 flow-control accounting. It relates to the WINDOW_UPDATE frame I mentioned earlier. It tells the sender that more data can be sent. NGINX maintains a counter to track the available sending allowance. The problem is that NGINX has two code paths that update this counter:
1. One checks that the value doesn't exceed the permitted maximum.
2. Another restores flow-control credit when queued data is canceled, but doesn't apply the same maximum check.

Under carefully controlled conditions, the counter can overflow. This creates an opportunity for an out-of-bounds memory operation, potentially corrupting NGINX's memory. So disabling HTTP/2 removes the HTTP/2-specific attack surface for CVE-2026-123007. NGINX2Root is a collection of five vulnerabilities, not one vulnerability. Two involve HTTP/2, one involves HTTP/3, and two involve other NGINX features. Disabling HTTP/2 does not fix all five

## Technical Details
NGINX typically has a master process managing lower-privileged workers. Workers parse incoming protocol messages, maintain connection state, and forward requests to application servers. A flaw in a worker can give an attacker access to that worker's permissions without initially compromising the application login system.

The heap is memory used for dynamically allocated objects such as connection records and buffers. Memory corruption occurs when software accesses memory outside its intended object. A use-after-free occurs when software continues using an object after its storage has been released. That storage may be reused for another purpose. Stale reads or writes may crash the program or affect unrelated state.

ASLR randomizes memory locations. PIE allows executable relocation. These controls raise exploitation difficulty but are not substitutes for a patch. Research demonstrated an ASLR bypass for the primary flaw.

### CVE-2026-123007 — HTTP/2 flow control
HTTP/2 multiplexes several streams over one connection. Flow control limits how much data a peer may send before receiving additional credit. Think of a send window as a spending allowance: queued data reserves credit, and canceled data can return unused credit. The implementation must keep its accounting within protocol bounds.

The vulnerable implementation fails to maintain those bounds during interacting accounting operations. Arithmetic involving an invalid window value can then produce an incorrect memory operation. The consequences include disclosure of memory information and corruption of heap state. Researchers showed that these problems can undermine memory randomization and permit worker-level code execution. The issue exists in the protocol implementation, not an application URL or login form. HTTP/2 on a static website is enough to warrant investigation. A normal HTTP 200 response says nothing about whether this flaw is present.

### CVE-2026-123633 — HTTP/2 connection lifecycle
A reverse proxy manages both client and backend connections. If connection resources become scarce, NGINX may reclaim connections considered reusable. The affected logic can release an object that is still referenced by pending work. Subsequent access to the stale object creates memory-safety risk. Inventory HTTP/2 reverse proxies and investigate worker crashes occurring alongside connection pressure. Disabling HTTP/2 mitigates this path.

### CVE-2026-121810 — HTTP/3 connection lifecycle
HTTP/3 uses QUIC over UDP rather than TCP. Its independent streams and asynchronous state require correct coordination between client and upstream work. A lifetime-management flaw permits access to freed memory. Possible results include worker failure and code execution. Investigate QUIC listeners and backend proxying; disable HTTP/3 and unnecessary UDP listeners if patching is delayed.

### CVE-2026-123634 — Resolver lifecycle
Some reverse proxies determine upstream hostnames dynamically. A resolver translates those names into addresses, while features such as SSI and mirroring may create additional internal requests. Shared asynchronous resolution can outlive a request's valid memory state. Incorrect cleanup introduces stale references. This is not restricted to HTTP/2. Removing only one subrequest feature is insufficient if other vulnerable paths remain; prefer eliminating the affected dynamic resolution/subrequest combination or patching.

### CVE-2026-113425 — Mail proxy lifecycle
NGINX can accept SMTP, IMAP or POP3 clients and consult an HTTP authentication backend. Pending protocol operations and authentication transitions must retain valid state until processing finishes. A lifetime bug in this subsystem permits memory corruption. Web CDN protection does not address mail listeners. Disable unused mail functionality or restrict access until patched. 

### Separate Linux SCTP privilege escalation
SCTP is a transport protocol supported by the Linux kernel. Research describes an object-lifetime error in its send processing. With local code execution already obtained, a vulnerable reachable kernel subsystem may enable elevation to root. Containers share the host kernel, which explains why a kernel flaw can defeat an otherwise useful container boundary. Some systems automatically load SCTP support when requested, so lack of a configured SCTP service alone is not proof of safety.

The research and Cloudflare reported no available kernel fix on November 18. A current kernel CVE identifier, fixed build or December 1 remediation status was not independently established for this report. Consult the distribution kernel security team before declaring remediation complete. Do not assume all Linux kernels or containers are exploitable. 

## Threat assessment and attack lifecycle

Conceptual chain: remote protocol exposure → worker memory corruption → worker code execution → optional kernel privilege escalation → possible host-root access → potential follow-on activity.

Post-compromise possibilities include access to readable configuration, TLS key material where permissions permit, environment variables, backend credentials, service tokens and internal routes. Root access expands the possible impact to the host and colocated workloads. These are risk scenarios, not observed campaign behavior.

As of November 19, Cloudflare reported no known in-the-wild exploitation and no KEV entries for the five CVEs; a limited local demonstration PoC had been published. This is a dated assessment, not confirmation of current absence. Check CISA KEV and vendor intelligence again before distributing operational status. Censys reported millions of potentially exposed services in its November tracker, its counts represent service observations, not proven vulnerable organizations. 


## Cloudflare and perimeter controls
Cloudflare reports that its terminating HTTP proxy disrupts the three HTTP/2 and HTTP/3 attack paths because client protocol state is not transparently passed to the origin. This is architectural protection, not a managed WAF signature. The resolver issue is not fully mitigated; mail, DNS-only records, direct origin access and TCP/UDP passthrough remain relevant. [4]

Verify origin firewall allowlists, authenticated origin pulls where supported, private connectivity, alternate hostnames, IPv6, load balancers and internal access paths. Do not equate CDN presence with origin lockdown. Patch regardless. Avoid claiming a blocked HTTP request verifies protection from protocol-level flaws.

## Remediation and hardening
1. Upgrade NGINX via its supported package vendor. For upstream builds, use at least 1.30.7 stable or 1.31.9 mainline; prefer newer security-patched releases. For Plus and appliances, consult their product-specific advisories.
2. Where delayed, remove legacy `http2` listen parameters and use `http2 off;` where supported. Disable QUIC listeners and use `http3 off;` where supported. Remove affected dynamic proxy/subrequest combinations and unused mail proxy contexts. Test compatibility and rollback plan before reload.
3. Confirm new binaries are executing after an appropriate restart or rollout; configuration reload alone may retain the old executable. Rebuild container images, redeploy all replicas and verify image digests.
4. For the kernel, consult distribution guidance. Where SCTP is unnecessary, evaluate disabling module loading and restricting SCTP socket use through supported security controls. Built-in support, already loaded modules and privileged processes require separate consideration. Do not unload a production transport module without dependency review. Apply vendor-approved kernel fixes when available and reboot to the fixed kernel where necessary.
5. Reduce worker privileges, restrict egress and access to secrets, use supported SELinux/AppArmor policies, container seccomp, minimal capabilities, read-only filesystems where possible, and avoid privileged containers or host socket mounts. These are defense-in-depth measures, not proof of mitigation.
6. Verify service health, TLS negotiation, backend routing, mail functionality where applicable, and inventory after changes. Retain change records and evidence.

Fixed NGINX versions

1. Stable - 1.30.7
2. Mainline - 1.31.9
3. NGINX Plus - 37.0.8.1 or 37.3.0.1


## Incident response playbook
**Triage:** establish version, config, reachability, kernel and sensor status. Correlate protocol anomalies with process execution, files, connections and privileged activity. A crash alone is not proof of RCE; unexpected shell execution from a worker is a stronger signal.

**Containment:** coordinate with application owners to drain and isolate implicated instances; use MDE device isolation only when supported and operationally appropriate. Block unnecessary ingress/egress and protect other origins. Avoid destroying evidence by immediately deleting containers or rebooting a suspected host.

**Evidence:** preserve endpoint timelines, logs, process trees, image digests, configuration, cloud audit events and volatile evidence using approved IR procedures. Treat potential kernel-root compromise as a possible loss of host telemetry integrity.

**Eradication:** rebuild confirmed or credibly root-compromised systems from trusted patched images. Investigate associated node workloads and credentials. Rotate affected service credentials, tokens and keys from trusted systems when exposure warrants it. Patching alone does not remove established persistence.

**Recovery:** validate fixed running versions, clean deployment, least privilege, origin controls, monitored service health and absence of recurring indicators. Record scope and residual risk.

## MITRE ATT&CK mapping (potential behavior, not observed campaign)

| Technique | Relevance |
|---|---|
| T1190 Exploit Public-Facing Application | Initial NGINX exploitation |
| T1068 Exploitation for Privilege Escalation | Separate kernel flaw |
| T1059.004 Unix Shell | Possible command execution |
| T1611 Escape to Host | Demonstrated container-to-host scenario |
| T1105 Ingress Tool Transfer | Possible subsequent payload transfer |
| T1003 OS Credential Dumping | Potential follow-on activity only |

## Operational closure checklist

- [ ] Account for all NGINX and embedded/managed deployments.
- [ ] Verify patch status against vendor package advisories and running processes.
- [ ] Confirm internet and internal exposure, including origin bypasses.
- [ ] Record kernel/SCTP applicability and separate remediation decision.
- [ ] Confirm MDE/DVM coverage and investigate inventory gaps.
- [ ] Execute retrospective hunts across available retention; extend to pre-disclosure period if available.
- [ ] Ingest protocol, system and network logs; tune custom detections.
- [ ] Document results, false positives, exceptions, owners and deadlines.
- [ ] Escalate credible compromise to incident response and leadership.

## References
Primary/public incident sources:

1. Xint research: https://xint.io/blog/nginx2root-remote-code-execution
2. NGINX upstream security advisories: https://nginx.org/en/security_advisories.html
3. CIRCL technical advisory: https://www.circl.lu/pub/tr-105/
4. Cloudflare technical analysis: https://blog.cloudflare.com/nginx2root/
5. Red Hat guidance: https://access.redhat.com/security/vulnerabilities/RHSB-2026-019
6. Censys exposure tracker: https://nginx2root.censys.com/
7. CISA KEV catalog (live recheck recommended): https://www.cisa.gov/known-exploited-vulnerabilities-catalog

Microsoft implementation references (documentation pointers, not evidence of CVE-specific Microsoft coverage):

8. Advanced hunting overview: https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-overview
9. Advanced hunting schema: https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-schema-tables
10. Custom detection rules: https://learn.microsoft.com/en-us/defender-xdr/custom-detection-rules
11. Defender for Endpoint on Linux: https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint-linux
12. Defender Vulnerability Management: https://learn.microsoft.com/en-us/defender-vulnerability-management/defender-vulnerability-management

Individual CVE records:

- https://www.cve.org/CVERecord?id=CVE-2026-123007
- https://www.cve.org/CVERecord?id=CVE-2026-123633
- https://www.cve.org/CVERecord?id=CVE-2026-121810
- https://www.cve.org/CVERecord?id=CVE-2026-123634
- https://www.cve.org/CVERecord?id=CVE-2026-113425



