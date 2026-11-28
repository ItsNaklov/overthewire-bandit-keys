# OverTheWire: Bandit — Passwords & Notes

Completed levels **1–33** of the [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) wargame (`ssh bandit<N>@bandit.labs.overthewire.org -p 2220`).

## Passwords

| Level | Password / Auth | Notes |
| :---: | :--- | :--- |
| 1 | `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR` | |
| 2 | `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB` | |
| 3 | `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME` | |
| 4 | `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq` | |
| 5 | `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG` | |
| 6 | `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW` | |
| 7 | `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3` | |
| 8 | `VR1ljMayciFxbnUokuQmJFw6QC9VKtub` | |
| 9 | `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl` | |
| 10 | `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG` | |
| 11 | `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro` | |
| 12 | `GROozWPO8QyN0mGrjUkID0WCYkZiQxrN` | |
| 13 | `qQYQiHOBPR8zR61qxYqX45quvihF2uzk` | |
| 14 | *SSH private key* | Retrieved from `bandit13` ([details](#level-14)) |
| 15 | `pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7` | |
| 16 | `kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V` | |
| 17 | *SSH private key* | Retrieved via SSL service ([details](#level-17)) |
| 18 | `OQxXZjELndr90zuhOTDYBEomI0SZITXI` | |
| 19 | `KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI` | |
| 20 | `4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA` | SUID & Effective UID ([details](#level-20)) |
| 21 | `bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY` | Job control & reverse connection ([details](#level-21)) |
| 22 | `RYVux2rHEm9tiXHmLFzuR7Vhx6AZQMEz` | Cron & tracing execution ([details](#level-22)) |
| 23 | `gKXDTAXnIz3OBxiPjRZ2uqutUlPZrBsw` | |
| 24 | `hVQMk3lJNsmQ7VF3ubyrNNBom7BOgVXv` | |
| 25 | `SoHfqMOEqIX2IYKVciZxvgpR9a2Djx4P` | |
| 26 | `jHdv2ELQhT22BkprMNDjybZDAkw1zeBJ` | |
| 27 | `STJLJBRRphMxKB392CT4iOr5CbzPU9ER` | |
| 28 | `y8Yd2ssKcpHpud7UvOSOxwamRMzIGIeQ` | |
| 29 | `Em7eGtqaMySwNFjCpwzzHhLhospOcdt0` | |
| 30 | `jq9Dfg2rXsfYsWMgFuKlXhphjdH7USgX` | |
| 31 | `82NkymblpGBYmIXG6ZQ8YldBYstHpfUf` | |
| 32 | `pWuj5jBQ6IgV0NXwiH6g1pXRF8S1YvbT` | Git & push challenge ([details](#level-32)) |
| 33 | `u4P2CyPOwPGLe94RdD9Uo2FxFwvnFswM` | |

## Notes & Takeaways

### Level 14
Logged in as `bandit13` and found `sshkey.private` in the home directory. Transferred it locally with `scp`, set permissions with `chmod 700`, and connected as `bandit14`:

```bash
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```

### Level 17
Identified open localhost ports with `nmap`, then used `openssl s_client` to find the right TLS service and submitted the `bandit16` password to obtain an RSA private key. Saved the key locally with `chmod 600` and connected using `ssh -i`.
- **Concepts practiced:** Port scanning, service discovery, SSH key (RSA) authentication.

### Level 20
- **SUID (SetUID):** Indicated by an `s` in file permissions; grants the executor temporary permissions of the file owner, which is critical for system security.
- **Effective UID:** The identity the OS uses for permission checks, distinct from the real user ID.

### Level 21
- **Job control (`&`):** Runs commands in the background, freeing up the terminal for other tasks.
- **Reverse connection:** Instead of connecting directly to a target, forcing the target to connect back to us (similar to reverse shell concepts).

### Level 22
- **Cron / Crontab:** Linux's scheduled task mechanism, essential for system administration tasks like backups.
- **Tracing execution:** Starting from a clue (cron configuration), locating the executed script, and reading its source to understand its behavior.

### Level 32
- A bit tricky around Git workflows and pushing.

## Reflection

The Bandit journey is complete. Overall it was a great experience—worth revisiting at least once a year as a refresher.
