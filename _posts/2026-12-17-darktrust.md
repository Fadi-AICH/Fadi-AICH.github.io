---
layout: post
title: "DarkTrust · Hack The Box Write-up"
date: 2026-12-17 10:00:00 -0500
permalink: /hackthebox/darktrust/
categories: [HackTheBox]
subcategory: Machines
tags: [windows, iis, rdp, server-core]
difficulty: Medium
image: /assets/img/darktrust/logo.webp
hide_banner: true
case_study: true
excerpt: "I had the user flag before I ever saw a Windows desktop. My DarkTrust run, from the IIS application to SYSTEM on Windows Server 2025."
---

<style>
#post-body .dt-cover{display:flex;align-items:center;gap:clamp(12px,4vw,32px);padding:1.2rem;border:1px solid var(--border-color);border-radius:16px;background:linear-gradient(115deg,#18263a,#0c111b);color:#e9eef8}
#post-body .dt-cover img{margin:0;height:auto;border:0;border-radius:0}
#post-body .dt-line{display:flex;flex-wrap:wrap;align-items:center;gap:12px;background:#202833;color:#d1dae7;border-radius:6px;padding:10px 14px;margin:.5rem 0;font:14px/1.6 monospace}
#post-body .dt-line span{display:inline-block;max-width:100%;height:1.15em;background:#000;border:1px solid #454b54;border-radius:2px}
#post-body .dt-line b{font-weight:500;color:#b1ee73}
@media print{#post-body .dt-line span{print-color-adjust:exact}}
</style>

<div class="dt-cover">
<img src="/assets/img/darktrust/logo.webp" alt="DarkTrust IIS emblem" width="144" height="144" style="width:28%;max-width:144px">
<div><img src="/assets/img/darktrust/htb.webp" alt="Hack The Box" style="width:100%;max-width:176px;padding-bottom:12px"><strong>DarkTrust</strong><br>Write-up by FadiX<br><small>Machine by 0xEr3bus &amp; TheCyberGeek</small></div>
</div>

<div class="case-summary">
<div><b>Medium</b><span>Difficulty</span></div>
<div><b>Windows</b><span>Server 2025 Datacenter</span></div>
<div><b>Server Core</b><span>Installation</span></div>
<div><b>2 / 2</b><span>Flags captured</span></div>
</div>

I had the user flag before I ever saw a Windows desktop. When I finally signed in over Remote Desktop, Windows greeted me with a diagnostic data prompt and a warning that I wasn’t an administrator. The account in that session was different from the one that had read the first flag.

That distinction explains most of my DarkTrust run. I’ve kept the screenshots in order. Short black bars replace private values. The public version describes the results without publishing exploit code or reusable commands.

<div class="case-note"><strong>Two runs, two evidence records.</strong> The original walkthrough records both flags. On the refreshed instance I confirmed the user flag again. The separate assessment ends before a second SYSTEM result, so the final transcript below belongs to the original run.</div>

## 01 · Reconnaissance

My scan showed two open TCP ports. The web server answered over HTTPS and the second service was Remote Desktop. I started with the website.

| Port | Service | What I recorded |
| --- | --- | --- |
| 443/tcp | HTTPS | Microsoft IIS 10.0 with HTTP/2 |
| 3389/tcp | RDP | Windows Remote Desktop |

## 02 · DarkTrust Advisory

<figure class="case-evidence">
  <a href="/assets/img/darktrust/site.webp"><img src="/assets/img/darktrust/site.webp" width="1801" height="848" alt="DarkTrust Advisory homepage with regulatory compliance services and engagement figures"></a>
  <figcaption>01 · DarkTrust Advisory, the public face of the IIS application. Select any screenshot to view it at full size.</figcaption>
</figure>

The homepage advertised regulatory compliance services for financial firms. The sections on anti-money laundering, client verification and regulatory exams looked like a static brochure. The part that mattered was how the ASP.NET application handled requests behind that page.

The site used HTTP/2. My service inventory and the browser capture answered different questions. The inventory identified IIS 10.0, while the screenshot preserved the application I actually reached. Neither one by itself established what code the application could run.

## 03 · Initial access and the user flag

My first session ran under the IIS application pool identity. I checked which account Windows had assigned to the process and recorded the result before moving on.

The walkthrough identifies the affected component as ASP.NET session handling. The important result was the Windows identity recorded in the returned session. It belonged to the application pool, which meant I could now see what the web service itself could read.

The service account could read the user flag from its own desktop. I recorded it here, before the remote login.

<div class="dt-line"><b>USER FLAG</b> <span role="img" aria-label="Redacted" style="display:inline-block;width:7ch;height:.95em;background:#000;border:1px solid #555;border-radius:2px;vertical-align:middle"></span> Captured · confirmed on refresh</div>

## 04 · A second Windows account

The web account could also read a WinSCP configuration file. A saved session contained a recoverable password for another local user. The two identities had different access rights. The web account gave me the first flag, while the second account let me sign in to an interactive desktop.

<div class="dt-line"><b>WinSCP</b> Local account <span role="img" aria-label="Redacted" style="display:inline-block;width:7ch;height:.95em;background:#000;border:1px solid #555;border-radius:2px;vertical-align:middle"></span> Password <span role="img" aria-label="Redacted" style="display:inline-block;width:7ch;height:.95em;background:#000;border:1px solid #555;border-radius:2px;vertical-align:middle"></span></div>

I separated the evidence into three observations. The stored profile established that the application could read the configuration. The credential record established that the password was recoverable. The successful remote sign-in established that the second account was actually usable. A saved username alone would have established none of the last two points.

## 05 · Remote Desktop on Server Core

<figure class="case-evidence">
  <a href="/assets/img/darktrust/login.webp"><img src="/assets/img/darktrust/login.webp" width="943" height="532" loading="lazy" alt="Windows console asking which diagnostic data to send to Microsoft"></a>
  <figcaption>02 · The first screen I saw over Remote Desktop was a diagnostic data prompt. It showed that the session was interactive but said nothing about my privileges.</figcaption>
</figure>

I expected a desktop. Instead, Windows presented SConfig, the text menu for managing Server Core. The yellow warning at the top answered my first question about the new session. I was signed in as a standard user.

<figure class="case-evidence">
  <a href="/assets/img/darktrust/sconfig.webp"><img src="/assets/img/darktrust/sconfig.webp" width="943" height="470" loading="lazy" alt="SConfig showing the non-administrator warning and Remote Desktop enabled on DarkTrust"></a>
  <figcaption>03 · The yellow warning describes the signed-in user. The Remote Desktop entry describes the host. Those are separate pieces of evidence.</figcaption>
</figure>

The session used Network Level Authentication. SConfig identified the computer as DARKTRUST, a member of WORKGROUP. It also listed remote management as enabled and updates as manual. Those were configuration observations, not evidence that the user could change any of them.

I captured the session again once I had an interactive PowerShell prompt. Both images show the same SConfig menu, but the bottom of the console has changed.

<figure class="case-evidence">
<a href="/assets/img/darktrust/session.webp"><img src="/assets/img/darktrust/session.webp" width="943" height="532" loading="lazy" alt="The same Server Core menu with two PowerShell prompts at the bottom and the command blacked out"></a>
<figcaption>04 · The PowerShell prompts are visible at the lower left. I covered the account path and command in the image itself.</figcaption>
</figure>

## 06 · Privilege escalation

The next result in my notes was a successful file operation in a protected Windows directory. The Windows servicing component reported success, even though the interactive session still had the standard-user warning. I kept those observations separate. A successful operation by a service didn’t make the signed-in user an administrator.

My original notes record two separate observations here. Component-Based Servicing reported that the copy completed. Later, a Windows Management Instrumentation process loaded the library. The first event documented a file change. The second explained why I was seeing activity under a service identity.

The next session identified itself as <strong>NT AUTHORITY&#92;NETWORK SERVICE</strong>. That was the first evidence that execution had moved out of the interactive account. I still needed to confirm the identity of the final process.

## 07 · SYSTEM and the root flag

The final transcript identified the process as **NT AUTHORITY&#92;SYSTEM**. I read the root flag from the Administrator desktop and recorded the second objective.

<figure class="case-evidence">
<a href="/assets/img/darktrust/proof.webp"><img src="/assets/img/darktrust/proof.webp" width="1042" height="336" loading="lazy" alt="Windows console transcript with the identity NT AUTHORITY SYSTEM visible in green and commands and flag blacked out"></a>
<figcaption>05 · The final transcript from my report. Compare the green identity line with the standard-user warning in figure 3.</figcaption>
</figure>

<div class="dt-line"><b>ROOT FLAG</b> <span role="img" aria-label="Redacted" style="display:inline-block;width:7ch;height:.95em;background:#000;border:1px solid #555;border-radius:2px;vertical-align:middle"></span> Captured · original run</div>

## Reading the evidence across both runs

| Milestone | Original walkthrough | Refreshed assessment |
| --- | --- | --- |
| IIS and RDP | Two services recorded | Both observed again |
| User objective | Flag captured | Flag captured again |
| Interactive session | Server Core screenshots | Prior evidence referenced |
| SYSTEM and root | Transcript and flag recorded | No second capture |

I kept the service inventory, command output and RDP screenshots separate from the executable files in the evidence directory. The assessment recorded SHA-256 hashes so I could identify the files later. An executable on disk doesn’t prove it ran. That’s why the transcript matters more than the list of tools.

## Tools and evidence

| Tool | What I used it for |
| --- | --- |
| Nmap | Service inventory |
| WinSCP | Source of the saved session in the report |
| FreeRDP | Interactive Windows session |
| Xvfb and xdotool | Running and capturing the remote desktop from my headless Kali environment |
| SConfig and PowerShell | Recording the Windows edition, session context and final identity |

## What I learned

**Record the account with each flag.** My notes would have been misleading if I had associated the first flag with the user in the RDP screenshots. I had already collected it under the web identity.

**Treat a saved session like a password.** The web application could read data belonging to another account. I would restrict access to transfer profiles, remove saved passwords and rotate the exposed credential.

**Keep the console captures and the service records together.** Figure 3 documents a standard user. Figure 5 documents SYSTEM. To explain the change, I’d compare the sign-in time with the servicing records, file changes and process identities on the same host.

## What I would change on the server

1. **IIS and .NET Framework.** Review the installed security updates and verify the application pool can read only the files the site needs.
2. **Remote access.** Limit RDP to the management network, retain Network Level Authentication and require a second factor where available.
3. **Windows services.** Review servicing permissions and unexpected library changes in protected directories. Compare service account privileges with what each service actually needs.

## Report notes

I wrote this up as **FadiX** on 17 December 2026. The five figures come from my illustrated DarkTrust report. The last figure is an excerpt from the captured transcript. I compared the seven-page walkthrough with the separate five-page assessment when labeling the refreshed run.
