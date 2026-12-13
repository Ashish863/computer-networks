# Install the Computer Networks notes update

Target: [Ashish863/computer-networks](https://github.com/Ashish863/computer-networks), compared against the public `main` snapshot on 9 December 2026. The separate Docker project is referenced as a practical case; it is not modified. This package does not require that you delete, re-create, or make changes directly on `main`.

## What changed

| Area | Live notes already had | This update adds |
|---|---|---|
| Ethernet and IP | Basic definitions, ARP, subnetting and route selection | WSL ARP-vs-ping evidence, VLAN dry run, worked CIDR and competing routes |
| TCP | Handshake, ACKs, windows and retransmission summaries | Actual sequence-number arithmetic, cumulative ACK/SACK dry run, practical window diagnosis and the course's offload capture |
| DNS | Hierarchy, records, TTL and Docker names | NODATA vs NXDOMAIN vs SERVFAIL, negative caching, resolver vantage points |
| HTTP, TLS and diagnostics | Statuses, a CORS description, proxy examples and tool lists | Separate TLS/proxy legs, certificate and CORS checks, decision tree and guided labs |
| LAN, performance and tunnels | DORA, VLANs, basic MTU arithmetic and VPN definitions | DHCP symptom-to-test map, PMTUD drills, bandwidth-delay arithmetic and VPN/proxy decisions |
| Backend and capstone | Generic Compose topology and incident checklist | Your actual Nginx/Express/MongoDB topology and what each test proved |
| Navigation and revision | Chapter links and a lesson mapping | Fixed later lesson numbers, early material grouped by topic, ten graded-by-answer recall checks |

## Option A: use Git

Save and extract the ZIP. In your local clone, start with a clean working tree and create a review branch from your current `main`.

```bash
git status --short
git switch main
git pull --ff-only
git switch -c docs/networking-revision
git apply --check "/path/to/extracted/networking-revision.patch"
git apply "/path/to/extracted/networking-revision.patch"
git status --short
git diff --check
```

Replace the patch path above with its actual path. If the check fails, stop instead of forcing it: review your changes and merge the relevant sections from `repo-files/` by hand. Review the changed and new files, commit them, and push the branch if you want to open a pull request.

```bash
git add README.md docs labs/course-evidence.md
git diff --cached --stat
git commit -m "Expand networking course revision notes and labs"
git push -u origin docs/networking-revision
```

## Option B: copy the Markdown files

Copy the contents **inside** `repo-files/` into the matching places in the cloned repository. Keep the existing `diagrams/`, `interview/`, and other labs. If you've edited a chapter since the snapshot, compare the two versions rather than overwriting your work. Commit and publish the Markdown files, not this ZIP, the patch, or the outer instructions.

Start with `docs/revision-guide.md` to revise, or `docs/lesson-index.md` to find a particular lesson.
