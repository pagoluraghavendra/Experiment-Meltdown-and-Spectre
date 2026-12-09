# Experiment-Meltdown-and-Spectre
# Experiment: Meltdown and Spectre

Proof-of-concept experiment with the **Meltdown** (CVE-2017-5754) and **Spectre**
(CVE-2017-5753) transient-execution attacks, for the Computer Architecture course.
The full write-up is in [`meltdown_report.pdf`](meltdown_report.pdf).

## What this is

Meltdown and Spectre are side-channel attacks that abuse speculative and
out-of-order execution. A transient window runs instructions that should never
commit, and a **Flush+Reload** cache channel carries the speculatively-read
secret out into normal state, where it is recovered by timing a probe array.

- **Spectre (v1)** tricks a process into leaking its *own* memory past a bounds check.
- **Meltdown** reads kernel memory from user space on affected CPUs.

## Environment

- **Platform:** GitHub Codespaces (Linux container, Ubuntu 24.04, x86-64)
- **CPU:** virtualized **AMD EPYC** (Zen-class) cloud host
- **Tools:** `gcc`, `git`
- CPU generation decides success. A modern, patched, virtualized CPU like this one
  does **not** leak; a clean leak needs an older unpatched chip (e.g. Intel
  Devil's Canyon i7-4790K) on Ubuntu 16.04 booted with `mitigations=off`.

## How to reproduce

```bash
sudo apt-get update && sudo apt-get install -y build-essential git
git clone https://github.com/speed47/spectre-meltdown-checker.git
git clone https://github.com/IAIK/meltdown.git
git clone https://github.com/flxwu/spectre-attack-demo.git
mkdir -p results

# 1) Vulnerability checker
sudo bash spectre-meltdown-checker/spectre-meltdown-checker.sh --batch text | tee results/checker.txt

# 2) Meltdown proof-of-concept
cd meltdown && make && ./test | tee ../results/meltdown_test.txt ; cd ..

# 3) Spectre proof-of-concept
cd spectre-attack-demo && gcc -O2 -o spectre spectre.c && ./spectre | tee ../results/spectre.txt ; cd ..
```

## Results (this AMD platform)

| Test | Outcome |
|------|---------|
| Checker — Meltdown (CVE-2017-5754) | **OK, not affected** (AMD architectural immunity) |
| Checker — Spectre v1/v2 | OK, held off by mitigations (usercopy/swapgs, retpolines) |
| Checker — SSB / Inception / TSA | VULN, *no microcode* (the VM hides the microcode) |
| Meltdown PoC (`./test`) | Leaks only **garbage**, not the secret → does not work |
| Spectre PoC | Runs all 100 bytes, every byte decodes to `0x00` → **no leak** |

So Meltdown is fixed at the architectural level and the Spectre PoC does not
recover a secret on this patched, virtualized CPU. Reproducing a clean leak
requires older, unpatched hardware.

## Fixes (summary)

- **Software:** KPTI (Meltdown), `lfence` / `array_index_nospec()` (Spectre v1),
  retpolines + IBPB/STIBP (Spectre v2), SSBD via `prctl`/`seccomp`.
- **Hardware:** AMD is immune to Meltdown by design; both vendors ship in-silicon
  Spectre-v2 hardening (AMD AutoIBRS, Intel Enhanced IBRS); microcode updates
  carry the IBPB/STIBP/SSBD controls.

## Files

- `meltdown_report.pdf` — full report (how the attacks work, setup, results, fixes)
- `results/checker.txt`, `results/meltdown_test.txt`, `results/spectre.txt` — raw tool output

## References

1. https://github.com/speed47/spectre-meltdown-checker
2. https://github.com/IAIK/meltdown
3. https://github.com/flxwu/spectre-attack-demo
