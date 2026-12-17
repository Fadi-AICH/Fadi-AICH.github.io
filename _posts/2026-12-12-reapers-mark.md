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

<style>
#post-body .rm-identity{display:flex;align-items:center;gap:1rem;margin:1rem 0}
#post-body .rm-identity img{width:clamp(72px,16%,114px);height:auto;margin:0;background:transparent}
#post-body .rm-digests{font-size:.85em;line-height:1.6}
#post-body .rm-digests code{display:block;overflow-wrap:anywhere;white-space:normal;margin:.35rem 0 .85rem}
#post-body .rm-index{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,205px),1fr));gap:.5rem 1rem;margin:.85rem 0;font-size:.9rem}
#post-body [id^="rm-"]{scroll-margin-top:5rem}
</style>

<div class="rm-identity"><img src="/assets/img/reapers-mark/logo.webp" width="450" height="425" alt="RedReaper crest"><div><div class="case-kicker">RedReaper CTF Finals 2026 · Web</div><strong>AICH FADI · FadiX</strong><br>Captain, IngeniA</div></div>
<div class="case-summary">
<div><b>Insane</b><span>Difficulty</span></div>
<div><b>5,000</b><span>Challenge value</span></div>
<div><b>40</b><span>Winning hunt</span></div>
<div><b>52 bytes</b><span>Verified result</span></div>
</div>

## 01 · Executive summary
{: #rm-summary }

At 23:58:01 UTC, five seconds after I submitted hunt 40, my collector received the result. I already had one convincing answer that turned out to be a decoy. Before calling the challenge solved, I wanted to know whether I could recover the same 52 bytes from the records on disk after the browser had closed.

The challenge combined two properties of the browser. Data survived between visits, and Firefox 138 exposed information through a script error that should have stayed private. Together they let me recover a short text file outside the browser profile. The file was still inside the challenge container.

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/overview.webp"><img src="/assets/img/reapers-mark/overview.webp" width="1520" height="725" loading="lazy" alt="Six stages of the browser visit with the impact highlighted below"></a>
<figcaption><strong>Figure 6</strong> · The result came from a file outside the browser profile. The browser process retained its original permissions.</figcaption>
</figure>

<div class="case-note"><strong>Contents</strong>
<nav class="rm-index" aria-label="Write-up sections">
<a href="#rm-2">02 Challenge</a>
<a href="#rm-3">03 Environment</a>
<a href="#rm-4">04 Observations</a>
<a href="#rm-5">05 Browser behavior</a>
<a href="#rm-6">06 Container identity</a>
<a href="#rm-7">07 Final run</a>
<a href="#rm-8">08 Verification</a>
<a href="#rm-9">09 Impact</a>
<a href="#rm-10">10 Remediation</a>
<a href="#rm-11">11 Timeline</a>
<a href="#rm-12">12 Lessons</a>
<a href="#rm-13">13 Investigation</a>
<a href="#rm-14">A–F Appendices</a>
</nav></div>

## 02 · Challenge overview
{: #rm-2 }

> “It guards one soul it has sworn never to read. But every hunt leaves a scar in its memory, and scars can be opened.”

Reaper’s Mark gave me one input, a URL. A bot called RedHacker opened the submitted page in headless Firefox, stayed for roughly ten seconds and disappeared. The objective was to recover a protected file. The only hint was that the browser remembered something after the visit ended.

I split the problem into three questions. What survived from one visit to the next? Which observations belonged to the current visit? And how could I tell that a value came from the protected file rather than from the page itself?

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/challenge.webp"><img src="/assets/img/reapers-mark/challenge.webp" width="1440" height="640" alt="Reaper’s Mark challenge page with the RedReaper crest, a URL field and the Unleash button"></a>
<figcaption><strong>Figure 0</strong> · The live challenge page at 00:29 UTC. The DORMANT indicator below the crest showed that no hunt was queued.</figcaption>
</figure>

### The interface

The challenge called each visit a *hunt* and the submitted URL a *mark*. The **Unleash** button submitted a mark. The status display answered a different question, whether the bot was already busy. A successful submission alone gave me no reason to assume Firefox had loaded the page.

### Operating constraints

| Constraint | What it meant for the investigation |
| --- | --- |
| One hunt at a time | Submission and execution had separate timestamps. |
| About ten seconds per visit | The browser could close before the last network event arrived. |
| No interactive desktop | The runner and collector had to establish what the browser had done. |
| Persistent profile | An earlier visit could affect the interpretation of a later result. |
| HTTP 429 | Rapid submissions were rate-limited. A rejected request did not count as a completed hunt. |

### Instance lifetime

CTFd created the instance on demand and stopped it after a fixed window. A **503** response saying “This instance is not running” indicated that the container had stopped. After a restart I could still see earlier profile state.

## 03 · Environment and lab reconstruction
{: #rm-3 }

I worked from an x86-64 Parrot Linux host. The local lab used a separate Firefox profile, a Python HTTP service bound to loopback and a temporary Cloudflare tunnel. I kept the access log separate from the request bodies so I could distinguish a connection from a successful return of data.

The bot reported Firefox 138. My local environment ran Firefox 153 ESR. That difference affected how much weight I could give a local test. I could use the workstation to study the profile and inspect the saved data, but I couldn’t reproduce the same browser behavior there.

| Record | What it established | What it left open |
| --- | --- | --- |
| Submission response | A hunt entered the queue | Whether Firefox had opened the page |
| Runner log | When a visit began and ended | What data the browser returned |
| Collector access log | When a request arrived | Whether it contained the answer |
| Saved request body | The actual data returned | Whether I had interpreted it correctly |

The distinction between acceptance and execution mattered. A successful submission could sit in the queue. I used the timestamps in the runner and collector records to tell those events apart.

### What the local tests could establish

The local browser was useful for comparing ordinary navigation, cached responses and the files Firefox retained after closing a page. The important negative result came when I tried to reproduce the disclosure. The same page produced ordinary load events on the local browser. The reference error visible in the challenge never appeared there. I used the local observations to interpret profile behavior and the competition logs to establish what happened on the bot.

## 04 · Observing the bot
{: #rm-4 }

### 4.1 · Queue behavior

RedHacker used two pieces of state to describe its workload. One indicated whether the bot was visiting a page. The other counted pending jobs. A queue depth of zero could coexist with an active visit, so I recorded both fields. That distinction also mattered at shutdown.

A run could end in three visibly different ways. A rejected submission never entered the queue. An accepted job could complete without a message reaching the collector. And a successful visit could leave both a request and a body. My early measurements showed why it was worth keeping the full sequence instead of a single success column.

### 4.2 · The Firefox profile

The profile contained browser preferences, container metadata, local databases and cached files. They had different lifetimes. A browser window disappearing after ten seconds told me very little about which files remained on disk.

| Profile component | What I found |
| --- | --- |
| Preferences | A collection of settings written by Firefox |
| Container metadata | Separate identities associated with browser storage |
| Cache and extensions | Browser-managed directories that appeared outside the site database |
| IndexedDB | Site data that persisted beyond the lifetime of the page |

### 4.3 · The first false lead

At 11:28 UTC I had a set of **169 browser preferences**. None contained the flag. I could account for the preferences I had read, but I still had no evidence that the protected file was accessible. I moved the preference dump into the negative results column.

## 05 · Browser behavior
{: #rm-5 }

### 5.1 · Persistent storage

Firefox keeps some IndexedDB data in files on disk. The profile diagram separates the browser’s own databases from data associated with a website. The protected file appears below the profile boundary. That placement is important to the impact of the result.

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/profile.webp"><img src="/assets/img/reapers-mark/profile.webp" width="1520" height="778" loading="lazy" alt="Firefox profile tree with browser preferences, databases and separate site storage"></a>
<figcaption><strong>Figure 3</strong> · The profile included 169 preferences. The protected file was outside that directory tree.</figcaption>
</figure>

### 5.2 · Two visits, one profile

I separated the sequence into events observed by the runner, the collector, the challenge API, Firefox and the filesystem. A request logged by the collector established that Firefox had reached it. An earlier item in the browser profile established persistence. Neither event alone proved a disclosure.

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/sequence.webp"><img src="/assets/img/reapers-mark/sequence.webp" width="1520" height="912" loading="lazy" alt="Sequence diagram showing the runner, collector, API, browser and profile disk"></a>
<figcaption><strong>Figure 4</strong> · Each column represents a separate source of evidence. I matched the final return to the collector against the saved body.</figcaption>
</figure>

### 5.3 · Error isolation in Firefox

[Mozilla’s advisory for CVE-2025-5263](https://www.mozilla.org/en-US/security/advisories/mfsa2025-42/#CVE-2025-5263) describes a failure to isolate script errors from web content. The challenge browser exposed a name in a reference error. The value carried information about the protected file. A plain failure would have told me only that a script had failed. Here, the error itself contained text that the page should never have received. The local browser did not expose the same information.

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/encoding.webp"><img src="/assets/img/reapers-mark/encoding.webp" width="1520" height="655" loading="lazy" alt="Data representation diagram showing 52 bytes, 26 code units and the recovered length"></a>
<figcaption><strong>Figure 5</strong> · I checked the byte count at both ends. The final 52 bytes contained no trailing newline or padding.</figcaption>
</figure>

### 5.4 · Delivery limits

The runner could finish normally even when a response was missing. During earlier trials, bursts of requests through the tunnel left gaps in the collector log. I treated any trial with a missing body as inconclusive. For the successful run, the access log and the saved body agreed.

The ten-second window set an upper bound on what I could observe. On the final visit, the first activity appeared four seconds after submission. The body arrived a second later, well before the browser closed. The later disk timestamp belonged to my workstation.

### 5.5 · The decoy

One recovered value looked meaningful. It decoded to an instruction that pointed to a file, but the named file didn’t exist. I kept the value in the evidence set because it gave me a useful check on the decoder. A decoder that could only produce the expected flag would have been weak evidence.

I also compared two interpretations of the same data. One produced readable content. The other produced a syntax error at column 10. That failure let me reject one interpretation before comparing the recovered strings.

## 06 · Hunt numbers and container identities
{: #rm-6 }

A hunt number identified a queued job. Firefox’s `userContextId` identified a storage context. Those numbers came from different counters. Treating them as equivalent made a persistent profile look as though it had lost data.

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/timeline.webp"><img src="/assets/img/reapers-mark/timeline.webp" width="1520" height="608" loading="lazy" alt="Numbered hunts and browser contexts with successful observations in green and an empty context in red"></a>
<figcaption><strong>Figure 2</strong> · The red square marks the empty context at 38. The green circles show where earlier browser state was still present.</figcaption>
</figure>

During the evening session I found data from an earlier visit. Later I recorded an empty result in context 38. The two observations were compatible once I kept the visit and storage records separate. I preserved the empty result because it ruled out my assumption that every context would contain data.

## 07 · The final run
{: #rm-7 }

At 23:54 UTC I confirmed that the profile still contained earlier state. Four intervening visits helped explain the mismatch between job numbers and browser contexts. By the start of hunt 40 the bot was idle and there were no pending jobs.

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/runner.webp"><img src="/assets/img/reapers-mark/runner.webp" width="680" height="213" loading="lazy" alt="Runner output with the initial idle status and timestamps for hunt 40"></a>
<figcaption><strong>Evidence 1</strong> · The runner recorded submission at 23:57:56, activity at 23:58:00 and a local save at 23:58:14 UTC.</figcaption>
</figure>

I compared the runner timestamps with the collector’s access log. The first request identified the browser context associated with the visit. A second record contained the result. That gave me two distinct observations within the same five-second interval.

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/collector.webp"><img src="/assets/img/reapers-mark/collector.webp" width="680" height="282" loading="lazy" alt="Collector output for the winning visit showing two activity records"></a>
<figcaption><strong>Evidence 2</strong> · The collector independently recorded activity for context 40. I checked the saved body separately before accepting the answer.</figcaption>
</figure>

## 08 · Evidence and verification
{: #rm-8 }

### 8.1 · Exact length

There were two plausible-looking strings in the logs. The decoy occupied 58 bytes. The candidate answer occupied 52. I compared the raw byte counts before relying on how either string looked in a terminal.

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/result.webp"><img src="/assets/img/reapers-mark/result.webp" width="680" height="167" loading="lazy" alt="Terminal capture showing a 52-byte result and the flag label"></a>
<figcaption><strong>Evidence 3</strong> · The length and competition prefix matched. The next check was whether a separate reading produced identical bytes.</figcaption>
</figure>

### 8.2 · Independent check

My first reading came from the live run. I then used a separate decoder against the saved logs. It recovered both the decoy and the same answer I had recorded by hand. These were two checks of one successful visit, not two separate solves.

<div class="case-note"><strong>Recovered flag</strong><br><code>RxR{</code><span role="img" aria-label="Redacted" style="display:inline-block;width:7ch;height:.95em;background:#000;border:1px solid #555;border-radius:2px;vertical-align:middle"></span><code>}</code> · 52 bytes · no padding or trailing newline</div>

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/verify.webp"><img src="/assets/img/reapers-mark/verify.webp" width="680" height="374" loading="lazy" alt="Two decoder records showing a 58-byte decoy and a 52-byte answer"></a>
<figcaption><strong>Evidence 4</strong> · The same decoder recovered two different lengths and two different contents. Only the second value matched the answer recorded during the visit.</figcaption>
</figure>

### 8.3 · Evidence integrity

I recorded SHA-256 digests for the four files used to verify the result. These identify the exact versions of the logs and decoder used in the comparison.

<details class="case-note rm-digests"><summary>SHA-256 · four evidence files</summary>
<p>Winning capture · hitv7_p5_40.txt</p><code>bbff3951cec26d751344862c4e53d55f561750503e633a5a848e1d43a9f6bda2</code>
<p>Request bodies · post4.log</p><code>a0ff0bb2f782b83a55bdfec690ab6afbadc54d684b0592df9514f88b9c245b43</code>
<p>Collector access log · access4.log</p><code>964fc456eefd48c7153dfc26fa808efcaa0b69e43161c7d900ac268d212bc71c</code>
<p>Decoder · decode_soul.py</p><code>c66c506a9fe17b72e01de154877ccf5814755959791570ddb96d5869b3c9e8d3</code>
</details>

### 8.4 · Alternative explanations

- **Was the answer already in a page I served?** I compared the served content with the returned data. The answer was absent from the pages and present in the record associated with the protected file.
- **Had I mistaken the decoy for the answer?** The two recovered values had different contents. The decoy was an instruction, and its destination was missing.
- **Did a local test prove the remote result?** My newer browser behaved differently. The competition logs supplied the evidence for the actual solve.
- **Could either byte order explain the result?** One interpretation failed with a syntax error at column 10. It returned no content.

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/idle.png"><img src="/assets/img/reapers-mark/idle.png" width="1200" height="213" loading="lazy" alt="Status response showing no active hunt and zero pending jobs"></a>
<figcaption><strong>Evidence 5</strong> · The last status capture shows an idle instance and an empty queue. At 00:37 UTC I recorded shutdown of my supporting infrastructure.</figcaption>
</figure>

## 09 · Impact and limits
{: #rm-9 }

In this instance, a page visit exposed data from a local file readable by the browser process. The evidence supports a file disclosure. It doesn’t establish command execution, access beyond the browser account’s permissions or reliable recovery of arbitrary binary files.

The file was outside the profile and inside the container. The browser could read it under its existing account. I found no evidence of a container escape, host compromise or privilege escalation. The recovered text also had a particular representation. The same result cannot be assumed for long files or data with incompatible characters.

### Why the deployment mattered

The bot opened submissions automatically. An ordinary browser user might decide whether to follow a link, but this service made navigation its entire job. The persistent profile also connected visits that appeared independent to anyone using the queue.

For a service that renders untrusted pages, the first question I would ask is what the browser account can read. A mounted configuration file, a service token or session data could be exposed if the process can access it. The competition demonstrated disclosure of the challenge file. I have no evidence that any of those other classes of data were read.

## 10 · Remediation
{: #rm-10 }

### Browser updates

Mozilla included the fix in [Firefox 139](https://www.mozilla.org/en-US/security/advisories/mfsa2025-42/#CVE-2025-5263). For an automated browser service I would verify the version running inside the job image as well as the version installed on the host. An updated workstation says little about a pinned container image.

### Browser isolation

| Control | What it changes |
| --- | --- |
| Restrict navigation to HTTP and HTTPS | Keeps local file navigation outside the job’s allowed behavior. |
| Give each visit a disposable profile | A later job starts without the previous visitor’s state. |
| Discard the browser container after each job | A completed job leaves no running browser behind. |
| Use a read-only root with isolated temporary storage | Limits changes outside the working directory. |
| Keep secrets out of the browser container | The browser account has fewer sensitive files within reach. |
| Separate storage across untrusted jobs | Prevents one job from inheriting another job’s browser context. |
| Restrict outbound connections | Limits the destinations a browser can contact. |

### Detection

For a URL review service, I would investigate a local file navigation during an ordinary web visit. I would look for unusual growth in site storage followed by reads from a later job, then correlate script failures with unexpected outbound requests from the same job. The job ID and browser version matter because several visits can pass through the same network address.

## 11 · Timeline
{: #rm-11 }

All times are UTC. The last two entries fall after midnight.

| Time | Observation |
| --- | --- |
| ~04:31 | First contact with RedHacker and initial measurement of visit timing |
| ~05:00–05:10 | First successful browser storage experiments |
| ~09:00 | Instance restart and all four challenge hints available |
| 11:23 | Observed persistent browser data in context 32 |
| 11:28 | Captured 169 preferences without a flag |
| 23:31 | Challenge instance available again after restart |
| 23:38 | Recorded another successful storage observation in context 32 |
| 23:54 | Hunt 34 confirmed the earlier context |
| 23:54 | Hunt 35 recorded the next test case |
| 23:55–23:57 | Hunts 36–39 documented the counter mismatch and empty context 38 |
| 23:57:56 | Submitted hunt 40 |
| 23:58:00 | Collector recorded the first activity |
| 23:58:01 | Received the 52-byte result |
| 23:58:14 | Saved the evidence to disk |
| 00:29 | Captured the challenge page |
| 00:37 | Confirmed an empty queue and shut down the supporting infrastructure |

Five seconds elapsed between submission and receipt. The final disk write occurred thirteen seconds later. Using the save time as the end of the browser visit would have made the run appear to exceed the time limit.

## 12 · Lessons learned
{: #rm-12 }

1. **Account for time spent investigating.** Roughly twelve hours separated the early profile observations from the final result. The winning visit lasted only seconds.
2. **Keep trial settings separate from observations.** When I compared runs, I needed to know which inputs had changed and what the browser actually returned.
3. **Check delivery.** A missing collector entry can indicate a network problem. It doesn’t settle what the browser did.
4. **Record both counters.** Job numbers and browser identities described different things. The gap between them explained the empty result.
5. **Keep negative evidence.** The preference dump, failed interpretation and empty context each ruled out a different explanation.
6. **Record the exact browser build.** Local Firefox helped explain storage behavior. Its error handling differed from the challenge build.
7. **Test the decoy as seriously as the answer.** A readable value was only a candidate until I could explain its source and repeat the interpretation.

## 13 · Investigation and artifacts
{: #rm-13 }

### 13.1 · From the first visit to a verified answer

I started with a queue and no view of the browser desktop. The first useful milestone was being able to distinguish an accepted job from an active one. The next was finding evidence that survived after the browser closed. The preference dump established persistence but answered the wrong question. It told me what was in the browser profile, while the challenge asked about a file outside it.

The local experiments narrowed what I could claim. I could reproduce the storage behavior, but my Firefox build handled errors differently. I kept those tests separate from the remote evidence. The container mismatch then explained why a later visit could return nothing even though a previous one had observed data.

The last part of the solve was deciding which result to trust. I saved the misleading string alongside the successful one. Recovering both from the logs let me compare their lengths, sources and contents after the instance was idle.

### 13.2 · Artifact inventory

| Record | Role in the investigation |
| --- | --- |
| Challenge HTML and response headers (`chal_index.html`, `hdr.txt`) | Original interface and service behavior |
| First client and later runner revisions | Job order and visit timing |
| Temporary tunnel log (`cf.log`) | Availability of the route to the collector |
| Local HTTP and Firefox logs (`localtest/http.log`, `ffA.log`, `ffB.log`) | Browser comparisons, caching and profile experiments |
| Earlier and final server revisions | Which test configuration each visit used |
| Trial configuration | Which observations belonged to each run |
| Collector access log (`access4.log`) | Request arrival times and browser context |
| Request body log (`post4.log`) | Returned data used for the second reading |
| Winning capture (`hitv7_p5_40.txt`) | The result isolated from hunt 40 |
| Decoder and rendered captures | Byte comparison and visual evidence |

The logs from before 23:31 UTC document earlier experiments. I did not repeat those trials during the final session. The evidence for the solve comes from the runner output, collector records and saved result for hunt 40.

## Appendices
{: #rm-14 }

### A · Collector and server

The Python service handled concurrent requests and wrote two records. The access log recorded that a request arrived. The body log preserved the data it carried. This separation let me check timing without treating every network event as a successful result.

### B · Hunt runner

The runner kept a chronological record of submissions, queue state, observed browser activity and local saves. The first and last timestamps in evidence 1 belong to different operations. Only the browser portion was subject to the ten-second window.

### C · Trial configuration

I kept the test inputs associated with each run. That made it possible to compare an empty observation with the preceding successful one without assuming that both visits used the same browser context.

### D · Decoder

The decoder displayed the length of each byte sequence before removing any terminal nulls for display. The 58-byte instruction and 52-byte answer provided separate test cases. The second reading agreed with the live observation.

### E · Final capture

| Field | Recorded value |
| --- | --- |
| Hunt | 40 |
| Browser | Firefox 138 |
| Visit activity | 23:58:00 UTC |
| Result received | 23:58:01 UTC |
| Answer length | 52 bytes |
| Trailing newline | None |
| Pending jobs at shutdown | 0 |

### F · References

- [Mozilla Foundation Security Advisory 2025-42](https://www.mozilla.org/en-US/security/advisories/mfsa2025-42/#CVE-2025-5263) · Firefox 139, 27 May 2025. Mozilla credits terjanq for the script error isolation finding.
- [CWE-346 · Origin Validation Error](https://cwe.mitre.org/data/definitions/346.html) · Background on validating the origin of data.

## Competition result

I completed the challenge on the dedicated competition instance using its submission interface. After recording the idle state, I shut down the collector and temporary tunnel.

<figure class="case-evidence">
<a href="/assets/img/reapers-mark/standings.webp"><img src="/assets/img/reapers-mark/standings.webp" width="1485" height="859" loading="lazy" alt="RedHacker team page showing IngeniA in first place with 1,500 points and FadiX as captain"></a>
<figcaption><strong>RedReaper CTF Finals 2026</strong> · I competed as FadiX, captain of IngeniA. The scoreboard shows first place and 1,500 team points.</figcaption>
</figure>

