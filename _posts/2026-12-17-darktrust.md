---
layout: post
title: "DarkTrust · Hack The Box"
date: 2026-12-17 10:00:00 -0500
permalink: /hackthebox/darktrust/
categories: [HackTheBox]
tags: [windows, iis, rdp, server-core]
difficulty: Medium
image: /assets/img/darktrust/logo.webp
hide_banner: true
case_study: true
excerpt: "I reached SYSTEM on DarkTrust. The key clue was a saved login that connected an IIS application to a Windows Server Core desktop."
---

<div style="display:flex;align-items:center;gap:1rem">
  <img src="/assets/img/darktrust/logo.webp" width="96" height="96" style="width:clamp(64px,18%,96px);height:auto;margin:0" alt="DarkTrust IIS emblem">
  <div><div class="case-kicker">Windows Server 2025 · Server Core</div><strong>How a saved login connected a web application to a Windows desktop</strong></div>
</div>

<div class="case-summary">
  <div><b>Medium</b><span>Difficulty</span></div>
  <div><b>IIS</b><span>Web server</span></div>
  <div><b>RDP</b><span>Remote access</span></div>
  <div><b>SYSTEM</b><span>Final privilege</span></div>
</div>

The most useful line in my DarkTrust screenshots is a warning in yellow. Windows told me the remote session had limited functionality because I was running as a standard user. By the end of the lab I had reached SYSTEM. To explain the difference, I had to keep track of which account was doing the work at each stage.

## The web application

<figure class="case-evidence">
  <a href="/assets/img/darktrust/site.webp"><img src="/assets/img/darktrust/site.webp" width="1801" height="848" alt="DarkTrust Advisory homepage with regulatory compliance services and engagement figures"></a>
  <figcaption>01 · DarkTrust Advisory, the public face of the IIS application. Select any screenshot to view it at full size.</figcaption>
</figure>

My initial access was through the web application. Its service account could read a saved WinSCP session containing a recoverable password for a different Windows account. That second account had permission to sign in remotely.

This was the first place I would intervene as a defender. The application needed access to its own files. It had no business reading a person's saved transfer sessions. Moving those files outside the application's reach would have broken the connection between the two accounts. I would also rotate the exposed password, since moving the file cannot invalidate a copy.

## What the remote session showed

<figure class="case-evidence">
  <a href="/assets/img/darktrust/login.webp"><img src="/assets/img/darktrust/login.webp" width="943" height="532" loading="lazy" alt="Windows console asking which diagnostic data to send to Microsoft"></a>
  <figcaption>02 · The first screen I saw over Remote Desktop was a diagnostic data prompt. It showed that the session was interactive but said nothing about my privileges.</figcaption>
</figure>

Server Core presented a text console. The next screen, SConfig, answered two questions at once. It identified the operating system as Windows Server 2025 Datacenter and explicitly said the session was running without administrator rights.

<figure class="case-evidence">
  <a href="/assets/img/darktrust/sconfig.webp"><img src="/assets/img/darktrust/sconfig.webp" width="943" height="470" loading="lazy" alt="SConfig showing the non-administrator warning and Remote Desktop enabled on DarkTrust"></a>
  <figcaption>03 · The yellow warning describes the signed-in user. The Remote Desktop entry describes the host. Those are separate pieces of evidence.</figcaption>
</figure>

## Where the privilege changed

My lab notes record a protected file change performed through Windows servicing. A Windows Management Instrumentation (WMI) process later loaded the changed library under the Network Service identity. The final transition to SYSTEM involved service impersonation. I completed both the user and root objectives.

The distinction matters when reviewing an incident. A log of the remote sign-in would identify the interactive account. A log of the later library load would identify a service. Looking for the same username across both events would miss their relationship.

<div class="case-note"><strong>Evidence boundary</strong><br>The console captures document the standard-user session. The SYSTEM result comes from my walkthrough. I’ve kept credentials, flags and exploit commands out of the public report.</div>

## What I would check after remediation

| Control | Evidence I would look for |
| --- | --- |
| Web service isolation | The application still works, and its account cannot read personal transfer profiles. |
| Remote access | Every account with Remote Desktop access has a documented reason to sign in. The exposed credential has been rotated. |
| Windows servicing | The server is patched and protected libraries match a trusted baseline. |
| Monitoring | A reviewer can connect remote sign-ins, protected file changes and service library loads by host, time and file path. |

The saved session is the first thing I would fix. Even if the final privilege change had failed, a web application compromise had already given me a second identity and an interactive Windows session.
