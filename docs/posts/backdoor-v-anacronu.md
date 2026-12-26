---
date: 2026-12-26
tags:
  - cybersecurity
  - linux
  - open-source
---

# Backdoor v Anacronu na Debianu a Ubuntu

> anacron 2.3-46 through 2.3-53, including 2.3 before 2.3-50ubuntu1.1 in Ubuntu 26.10 (Stonking), has a local code-execution backdoor, exploitable by a user able to create /tmp content that matches a specific SHA-256 hash. This backdoored software executed by default, as root, in a current production non-LTS Linux desktop distribution (on initial release; later patched). A mitigating factor is that exploitation generally requires local access, and the content that matches the specific hash may realistically only be known by the backdoor's author. 2.3-53.1 is a fixed version.  
> -- [CVE-2026-159651](https://www.cve.org/CVERecord?id=CVE-2026-159651) ([via](https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html))
