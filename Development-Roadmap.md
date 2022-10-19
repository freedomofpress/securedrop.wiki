# SecureDrop Development Roadmap

This document describes the current priorities for the SecureDrop project. If you have thoughts, you are welcome to [file an issue](https://github.com/freedomofpress/securedrop/issues/new) on GitHub or drop by our [Gitter chatroom](https://gitter.im/freedomofpress/securedrop) to talk with us. 

Please note that this is a tentative roadmap. As releases approach, tickets will become more fine grained. Items may be added, removed or modified. The versioning here may also change - e.g. if bugfixes need to be pushed out, there may be some deviation from this roadmap. 
## Current project status

### Most recent release

SecureDrop 2.5.0 was released on Oct 18 2022.  In addition to other fixes and improvements, it included new server-side session handling for the Journalist Interface and API, updates to production dependencies, and miscellaneous improvements in the Source and Journalist interfaces. For more information, see the [full list of SecureDrop releases](https://github.com/freedomofpress/securedrop/releases).

### SecureDrop Workstation Pilot

A pilot project is underway to evaluate the use of Qubes OS as the foundation of an integrated SecureDrop Workstation, with a graphical SecureDrop Client application. See our [blog post](https://securedrop.org/news/piloting-securedrop-workstation-qubes-os/) for more information.

## Roadmap

### Legend

**SecureDrop Core:** the SecureDrop server code, and any other code required to operate a traditional SecureDrop installation. See the [securedrop](https://github.com/freedomofpress/securedrop) repository for more information.  SecureDrop Core releases are coupled to the [Tails release calendar](https://tails.boum.org/contribute/calendar/) where possible.

**SecureDrop Workstation:** an integrated workstation environment that can connect to a SecureDrop server. See the [securedrop-workstation](https://github.com/freedomofpress/securedrop-workstation) repository for more information.

[[Roadmap/Archive]]

**⋯ = started**\
**✔ = completed**

### Q1 2022
- **Cross-project**
  - ✔ Onboard new team members
- **SecureDrop Workstation:**
  - ⋯ Read receipts for journalist replies
  - ⋯ Make SecureDrop Client translatable via Weblate
  - ⋯ Deletion performance improvements
  - ⋯ "Download conversation"
- **SecureDrop Server:**
  - ✔ Deleted user management improvements
  - ✔ Upgrade to Flask v2.0 
  - ✔ Conclude accessibility improvements for JI/SI
  - ✔ Support 11th-gen Intel chipsets for servers (kernel)
  - ✔ Spam management improvements
 
### Q2 2022
- **Cross-project**
  - ✔ Onboard new team members
- **SecureDrop Workstation:**
  - ✔ Read receipts for journalist replies 
  - ✔ Make SecureDrop Client translatable via Weblate
  - ✔ Deletion performance improvements
  - ✔ "Download conversation"
  - ✔ fedora-35
  - ⋯ Qubes 4.1 compatibility
  - ⋯ Signing key udpate
- **SecureDrop Server:**
  - ✔ Source Interface design standardization
  - ✔ Allow removal of unsupported languages
  - ✔ 2FA security fixes
  - ✔ Signing key update
  - ✔ Source keyring management improvements
  - ✔ demo.securedrop.org improvements (deployment branch; landing page contents in public repo)
  - ⋯ Inverted sign-in flow for Source Interface
  - ⋯ Unified sessions for Journalist Interface and API
  - ⋯ Functional test refactoring (community contribution)
