PHP2SHELL Research - Responsible Analysis & Detection
Academic research & exposure assessment for CVE-2026-109618 & CVE-2026-109619 ("PHP2Shell").

⚠️ This repository is for defensive detection only. It does not contain RCE payloads, does not perform heap spraying, session poisoning, or LFI (Local File Inclusion).
The complete weaponized PoC (OOM trigger + leak + zval spray) is being kept in a private lab for ethical and legal reasons, given that CISA lists it as actively exploited as of October 26, 2026.

What is PHP2SHELL?:

Contrary to many AI-generated write-ups that refer to “Session Poisoning + LFI,” PHP2Shell actually exploits memory corruption and OOM (Out-Of-Memory) exhaustion vulnerabilities at the level of the PHP interpreter or engine, which are as follows:

CVE-2026-109618: Memory corruption caused by an unauthenticated Out-Of-Memory (OOM) condition while the internal data of a request is only partially initialized, which can lead to remote code execution (RCE).
CVE-2026-109619: Use-After-Free (UAF) — The request state survives after memory is freed because it is not properly cleaned up following a fatal error and is reused in the same worker (stale global state).

Both are memory vulnerabilities in the PHP C core, with a CVSS v4.0 score of 9.2 (Critical). They allow remote code execution (RCE) without modifying the application code.

Real vector: PHP_SESSION_UPLOAD_PROGRESS in multipart → OOM (Out-Of-Memory) with the longjmp() function → dangling pointers in post_bytes_processed / current_file_bytes_processed → disclosure of base chunk (2MB aligned) and base libphp → fake HashTable → RCE (Remote Code Execution) via zif_system.

References: GHSA-w8hw-w9fx-j79w, GHSA-6wmf-4rv5-p3rp.

Many repositories combine the old 2011 technique (session poisoning + LFI) with the PHP2Shell set of exploits; these should not be confused, as they are not the same and operate at different levels.

This repository does not:

❌ Session poisoning + LFI (Local File Inclusion).
❌ Deserialization with a handler mismatch.
❌ Heap spray / zval spray / RCE (Remote Code Execution).

It does:

✅ PHP Version Detection.
✅ Vulnerable, patched, or unknown status for the stable builds 8.2.35, 8.3.36, 8.4.27, and 8.5.12.
✅ Correlation with CISA KEV / EPSS (optional).

Affected versions:

Vulnerable: PHP 5.4.0 - 8.5.11.

Patched versions: PHP 8.5.12, 8.4.27, 8.3.36, 8.2.35 (21 Oct 2026).

EOL (End of Life) ≤8.1: Vulnerable without official patches.

Temporary mitigation (in case a quick migration isn't possible): session.upload_progress.enabled=0 + restart of all PHP-FPM/Apache workers.

How to use the detection tool:

python3 php2shell_check.py https://your-site.local

python3 php2shell_check.py -i urls.txt --format json

Disclaimer:

For use only on internal systems (such as virtual machines or labs) or with explicit authorization. It does not execute actual code.
