---
layout: post
title: "Reaper’s Mark · RedReaper CTF Finals 2026"
date: 2026-12-12 12:00:00 -0500
permalink: /ctf-labs/reapers-mark/
categories: ["CTF Labs"]
subcategory: Web
tags: [ctf, firefox, web, browser-security]
difficulty: Insane
image: /assets/img/reapers-mark/logo.webp
hide_banner: true
case_study: true
excerpt: "A ten-second Firefox visit, a convincing decoy and a 52-byte answer. How I verified the result of the RedReaper web finale from two saved records."
---

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/challenge.webp"><img src="/assets/img/reapers-mark/challenge.webp" width="1440" height="640" alt="Reaper’s Mark challenge page with the RedReaper crest, a URL field and the Unleash button"></a>
<figcaption>01 · The web finale as I saw it. The challenge called each visit a hunt and queued one hunt at a time.</figcaption>
</figure>

<div class="case-kicker">AICH FADI · FadiX · IngeniA</div>
<div class="case-summary">
<div><b>Insane</b><span>Difficulty</span></div>
<div><b>5,000</b><span>Challenge points in brief</span></div>
<div><b>40</b><span>Successful hunt number</span></div>
<div><b>52 bytes</b><span>Verified result</span></div>
</div>

At 23:58:01 UTC, five seconds after I submitted hunt 40, my collector received the result. I already had one convincing answer that turned out to be a decoy. Before calling the challenge solved, I wanted to know whether I could recover the same 52 bytes from the records on disk after the browser had closed.

## 01 · What the challenge asked

Reaper’s Mark gave me one input, a URL. A bot called RedHacker opened the submitted page in headless Firefox, stayed for roughly ten seconds and disappeared. The objective was to recover a protected file. The only hint was that the browser remembered something after the visit ended.

I split the problem into three questions. What survived from one visit to the next? Which observations belonged to the current visit? And how could I tell that a value came from the protected file rather than from the page itself?

## 02 · The browser and the queue

The bot reported Firefox 138. My local environment ran Firefox 153 ESR. That difference affected how much weight I could give a local test. I could use the workstation to study the profile and inspect the saved data, but I couldn’t reproduce the same browser behavior there.

| Record | What it established | What it left open |
| --- | --- | --- |
| Submission response | A hunt entered the queue | Whether Firefox had opened the page |
| Runner log | When a visit began and ended | What data the browser returned |
| Collector access log | When a request arrived | Whether it contained the answer |
| Saved request body | The actual data returned | Whether I had interpreted it correctly |

The distinction between acceptance and execution mattered. A successful submission could sit in the queue. I used the timestamps in the runner and collector records to tell those events apart.

## 03 · What persisted

The profile outlived an individual visit. The report documents state in IndexedDB, the browser’s local database, and separate Firefox container identities. I initially treated a visit number and a storage context as if they were interchangeable. The run log showed that they could diverge.

At 11:28 UTC I had a set of **169 browser preferences**. None contained the flag. That ruled out my simplest explanation for the hint. The profile could retain information without holding the answer in plain text.

Later, after the instance restarted, I saw evidence of earlier state again. One context was empty while another still contained data. That explained why an empty result alone couldn’t tell me whether the entire profile had been cleared.

## 04 · The decoy

One recovered value looked meaningful. It decoded to an instruction that pointed to a file, but the named file didn’t exist. I kept the value in the evidence set because it gave me a useful check on the decoder. A decoder that could only produce the expected flag would have been weak evidence.

I also compared two interpretations of the same data. One produced readable content. The other produced a syntax error at column 10. I kept the failed result in my notes because it showed that the two interpretations were distinguishable.

## 05 · The final visit

The last run took less than the advertised ten seconds. The table uses UTC from my runner and collector logs. The final row records a local disk write after the result had arrived.

| Time | Event | Elapsed |
| --- | --- | --- |
| 23:57:56 | Hunt 40 submitted | 0 s |
| 23:58:00 | First activity recorded by the collector | 4 s |
| 23:58:01 | Result received | 5 s |
| 23:58:14 | Evidence saved to disk | 18 s |

The important distinction was between the first activity and the result. The first told me the browser was active. Only the following record contained the data I needed.

## 06 · Verifying the answer

My first reading came from the live run. I then used a separate decoder against the saved logs. It recovered both the decoy and the same answer I had recorded by hand. These were two checks of one successful visit, not two separate solves.

<div class="case-note"><strong>Recovered flag</strong><br><code>RxR{</code><span role="img" aria-label="Redacted" style="display:inline-block;width:7ch;height:.95em;background:#000;border:1px solid #555;border-radius:2px;vertical-align:middle"></span><code>}</code> · 52 bytes · no padding or trailing newline</div>

I checked three alternative explanations before accepting the result.

- **Was the answer already in a page I served?** I compared the served content with the returned data. The answer was absent from the pages and present in the record associated with the protected file.
- **Had I mistaken the decoy for the answer?** The two recovered values had different contents. The decoy was an instruction, and its destination was missing.
- **Did a local test prove the remote result?** My newer browser behaved differently. The competition logs supplied the evidence for the actual solve.

## 07 · Impact and limits

In this instance, a page visit exposed data from a local file readable by the browser process. The evidence supports a file disclosure. It doesn’t establish command execution, access beyond the browser account’s permissions or reliable recovery of arbitrary binary files.

The most useful defensive change would be to give each untrusted visit a disposable profile and a browser account with no access to secrets. I would also keep the browser updated and verify that completed jobs leave no state available to the next visitor.

## 08 · Evidence and shutdown

I preserved the runner output, request bodies, collector logs and rendered captures. My private report records SHA-256 digests for checking the files later. The public version leaves out the live instance address, exploit code, raw request data and flag contents.

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/idle.png"><img src="/assets/img/reapers-mark/idle.png" width="1200" height="213" loading="lazy" alt="Status response showing no active hunt and zero pending jobs"></a>
<figcaption>02 · The last status capture shows an idle instance and an empty queue. At 00:37 UTC I recorded shutdown of my supporting infrastructure.</figcaption>
</figure>

## Competition result

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/standings.webp"><img src="/assets/img/reapers-mark/standings.webp" width="1485" height="859" loading="lazy" alt="RedHacker team page showing IngeniA in first place with 1,500 points and FadiX as captain"></a>
<figcaption>03 · I competed as FadiX, captain of IngeniA. The scoreboard shows first place and 1,500 team points. The 5,000 figure in the challenge brief is listed separately.</figcaption>
</figure>

*Based on my Reaper’s Mark technical write-up, version 1.1, dated 12 December 2026. The standings capture is dated 14 December.*
