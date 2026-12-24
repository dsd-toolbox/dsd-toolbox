# Security policy

This repository holds no code. A vulnerability belongs to the project it is in. This page
says where to report it and what to expect.

## Where to report

Report privately, through GitHub's private vulnerability reporting of the project. Do not
open a public issue, pull request or discussion for a vulnerability.

| Project | Report privately | Policy |
|---|---|---|
| sacdfs | [new advisory](https://github.com/dsd-toolbox/sacdfs/security/advisories/new) | [SECURITY.md](https://github.com/dsd-toolbox/sacdfs/blob/main/SECURITY.md) |
| dsd2pcm-rs | [new advisory](https://github.com/dsd-toolbox/dsd2pcm-rs/security/advisories/new) | [SECURITY.md](https://github.com/dsd-toolbox/dsd2pcm-rs/blob/main/SECURITY.md) |
| dsd-upsample-rs | [new advisory](https://github.com/dsd-toolbox/dsd-upsample-rs/security/advisories/new) | [SECURITY.md](https://github.com/dsd-toolbox/dsd-upsample-rs/blob/main/SECURITY.md) |
| audioproof | [new advisory](https://github.com/dsd-toolbox/audioproof/security/advisories/new) | [SECURITY.md](https://github.com/dsd-toolbox/audioproof/blob/main/SECURITY.md) |
| scarletbook-rs | [new advisory](https://github.com/dsd-toolbox/scarletbook-rs/security/advisories/new) | [SECURITY.md](https://github.com/dsd-toolbox/scarletbook-rs/blob/main/SECURITY.md) |
| sacd-spec | [new advisory](https://github.com/dsd-toolbox/sacd-spec/security/advisories/new) | [SECURITY.md](https://github.com/dsd-toolbox/sacd-spec/blob/main/SECURITY.md) |
| pysacd | [new advisory](https://github.com/dsd-toolbox/pysacd/security/advisories/new) | [SECURITY.md](https://github.com/dsd-toolbox/pysacd/blob/master/SECURITY.md) |

If you do not know which project it is in, report it to the tool you were running. For a
problem that spans projects, use
[this repository](https://github.com/dsd-toolbox/dsd-toolbox/security/advisories/new).

If you are not sure that a problem is a security problem, report it privately anyway. A
private report can be made public later; a public one cannot be made private.

Do not send copyrighted disc contents. A synthetic image, or the few sectors involved, is
enough.

## What to expect

The projects are maintained by one person, so these are targets, not guarantees:

- an acknowledgement within 7 days;
- an assessment (confirmed or not, and how severe) within 14 days;
- a fix for a confirmed issue within 90 days, in a new release.

## Coordinated disclosure

Please keep the details private until a fixed release is out, or until 90 days after your
report, whichever comes first. If a fix needs longer, a date is agreed with you. If the
problem is already public or is being exploited, say so.

Once it is fixed, the issue is published as a GitHub security advisory. It says which
versions are affected and which release fixes it, and credits you unless you prefer not to be
named.

## Check a download

Every release file has a checksum and a build attestation:
[how to check them](QUALITY.md#check-a-download).
