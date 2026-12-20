# Agents

## Where to work

Each product is worked in exactly one place. dsdAmp (`dsd-toolbox/dsdAmp`) and this repository
(`dsd-toolbox/dsd-toolbox`) take commits on GitHub, and so do the clean-room projects
`dsd-toolbox/scarletbook-rs` and `dsd-toolbox/sacd-spec`, which only their own team may change
(no shared agents or automation touch them). Every other product is worked on the
project's internal Git server, and its copy on GitHub is a publish target only: do not commit,
push or merge there. Finished code is published from the internal Git server to GitHub. Outside
contributors to a mirrored repository send pull requests on GitHub, which maintainers bring over
by hand.
