## Design Objectives
### General Principles
- Declarative build syntax, top to bottom, as much as possible.
- Functional programming for that reason, and because correctness of steps is important.
- Determinism is a core feature. I want a build to work the way it's declared, and the way it's worked before, every time.
	- Version pinning is ~~probably~~ definitely required
	- Self contained packages with all run time dependencies linked in at pinned versions seems required too
	- Hashing and signing plays a bit of a factor here, I think.
	- Ideally, very, very little build time scripting as a result
- Statelessness follows from this. Any changes over time, should be directly included in the deterministic build code so that there's very, very low drift.
	- User prefs (and userspace packages, *probably*) an exception to this in a number of cases, or at least, they probably have to be changeable on the fly without a full rebuild.
	- The core functional process should be contained in the config, and not depend on ad hoc adjustments.
- No sudo, ideally no SUID whatsoever.
- Prioritize static binaries if possible. (This is a note if I build a new thing completely because it means less annoyance in packaging, and there's less tooling to build.)
	- Less filesystem hackiness to get them working.
- New or old doesn't *really* matter. Just best fit, and QoL.
### Personal Preferences
- I want to use broadly used and widely supported tools, but there's a lot of compromises with those.
- Keep things as absolutely minimal as possible to get to know the full capacity of the tools, rather than a little bit of a lot of tools.
	- This sort of implies a unified set of tooling from builds to config to deployment and orchestration, so there's less keeping track of what does what.
- Figure out how to drop in with a basic config set and be able to do things in a minimum viable setting
- Security matters, but I don't want it to get in the way of usage.
- Modular composability of configuration is important in that it helps keep things organized and able to be used by others.
- Documentation matters. Not just how, why. (Look up literate programming)
	- Attestation, hashing, signing, SBOMs and checks for all of that are a form of documentation. They're also tied to security. That's important.
