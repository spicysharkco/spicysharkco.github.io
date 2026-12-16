---
layout: page
title: Security
permalink: /security/
---

I report vulnerabilities I find in open-source model-serving and inference software to the maintainers, through the project's private channel when it has one.

## How I disclose

- **Private first.** If the project has GitHub private vulnerability reporting, I file there. Otherwise I follow its SECURITY.md, and I also look for a policy in the vendor's main repository.
- **Public only when there is no private route.** A report filed to a public issue tracker is public from day one. It names the file and line. It says what the default configuration does. It leaves out any request body or script that works against a deployment.
- **Verified from source.** I verify by reading the source. Any reproduction runs locally against a throwaway build, never against a live system.
- **One bug, one report.** Distinct root causes get separate reports, so each fix can be tracked and credited on its own.
- **On fix, or 45 days.** I publish details once a fix ships or the maintainer publishes an advisory. If neither happens within 45 days of the report, I publish the affected file, the bug class and the mitigation, not a working request. A maintainer can ask for more time with a reason. If I agree, I post the new date in the report thread. For a report filed before 2026-10-18, the 45 days run from a notice of this policy that I sent the maintainer. The notice states the date.

## Disclosures

An entry appears here after a fix ships, after the maintainer publishes an advisory, or after the 45 days pass. A report that was public from the start appears at once.

| Reported | Project | Summary | Status | Link |
|---|---|---|---|---|
| 2026-10-17 | michaelfeil/infinity | Server-side request forgery: the server fetched images and audio from any URL a client sent, without checking where the URL pointed | fixed in 0.0.78; CVE ID not yet assigned | [write-up]({% post_url 2026-10-19-infinity-media-url-fetch-ssrf-fixed-in-0-0-78 %}) |
| 2026-10-17 | SeldonIO/MLServer | Server-side request forgery: the Hugging Face runtime passes a client-supplied media string to a `transformers` pipeline, which fetches it as a URL | open (public issue) | [issue #2622](https://github.com/SeldonIO/MLServer/issues/2622) |
| 2026-10-17 | sgl-project/sglang | Unsafe deserialization: the weight loader retried legacy `.tar` checkpoints with `torch.load(weights_only=False)`, so a crafted checkpoint ran code when the server loaded it | fixed in 0.5.23; advisory GHSA-f4vj-wx52-xw47 and CVE-2026-15976 published 2026-12-16 (Critical, CVSS 9.8); independent duplicate of a fix already in progress, credited as reporter on the advisory | [advisory](https://github.com/sgl-project/sglang/security/advisories/GHSA-f4vj-wx52-xw47) |
| 2026-10-20 | kubeflow/hub | Credential disclosure: the skill preview endpoint let a caller name a stored git credential and a repository URL, and git then sent that credential to the host the caller chose | fixed in 0.3.18; advisory GHSA-f88h-rcrv-66j9 published 2026-10-23; CVE ID not yet assigned | [write-up]({% post_url 2026-10-23-kubeflow-hub-skill-preview-could-leak-a-stored-git-credential-fixed-in-0-3-18 %}) |
| — | LMCache/LMCache | Server-side request forgery: the frontend proxy passed a UNIX socket path from the caller to its HTTP client with no check and no authentication, so anyone who reached its port could reach services on local UNIX sockets | fixed in 0.5.8; advisory GHSA-hhqh-8jpj-27rf published 2026-11-23; independent duplicate, credited as finder on the advisory; CVE ID not yet assigned | [write-up]({% post_url 2026-11-24-lmcache-frontend-proxy-could-reach-any-local-unix-socket-fixed-in-0-5-8 %}) |
| — | urllib3/urllib3 | Repeated data and memory exhaustion: when a gzip member ended exactly at a streaming read's size limit, urllib3 kept the finished decompressor, so buffered data came back again and even a tiny response could exhaust client memory | fixed in 2.8.1 by my pull request [#5315](https://github.com/urllib3/urllib3/pull/5315); reported by another researcher; advisory GHSA-8qhf-47q9-4g2j (high) published 2026-12-15, credited as remediation developer; CVE-2026-141413 | [write-up]({% post_url 2026-12-15-urllib3-gzip-multi-member-read-repeats-data %}) · [advisory](https://github.com/urllib3/urllib3/security/advisories/GHSA-8qhf-47q9-4g2j) |

## Private reports

Other reports are filed privately with their maintainers. I name none of them until a fix ships, the maintainer publishes an advisory, or the 45 days pass.

## Method notes

- [The cheap gate I run before reading an inference server's code]({% post_url 2026-10-17-the-cheap-gate-i-run-before-reading-an-inference-servers-code %})
- [Loading model weights can run a stranger's code]({% post_url 2026-10-17-loading-model-weights-can-run-a-strangers-code %})
- [Your SSRF allowlist forgets the redirect]({% post_url 2026-10-17-your-ssrf-allowlist-forgets-the-redirect %})

## Report a vulnerability to me

To report a security problem in this site or in my GitHub repositories, email spicysharkco@gmail.com.

— spicysharkco
