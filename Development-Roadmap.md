# SecureDrop Development Roadmap

This document describes the current priorities for the SecureDrop project. If you have thoughts, you are welcome to [file an issue](https://github.com/freedomofpress/securedrop/issues/new) on GitHub or drop by our [Gitter chatroom](https://gitter.im/freedomofpress/securedrop) to talk with us. 

Please note that this is a tentative roadmap. As releases approach, tickets will become more fine grained. Items may be added, removed or modified. The versioning here may also change - e.g. if bugfixes need to be pushed out, there may be some deviation from this roadmap. 
## Current project status

### Most recent release

SecureDrop 2.7.0 was released on November 7, 2023. It includes a migration from GnuPG to Sequoia for OpenPGP cryptography functionality, updates to support continuous localization via Weblate, and miscellaneous other bugfixes and updates.

### SecureDrop Workstation Pilot

A pilot project is underway to evaluate the use of Qubes OS as the foundation of an integrated SecureDrop Workstation, with a graphical SecureDrop Client application. See our [blog post announcing the pilot](https://securedrop.org/news/piloting-securedrop-workstation-qubes-os/) for more information. We intend to end the pilot period with the release of Qubes 4.2, incorporating lessons learned into an updated version of SecureDrop Workstation that will act as the base for a general release. See our [blog post describing future directions for Securedrop](https://securedrop.org/news/future-directions-for-securedrop/) for more information on that and other plans.

## Roadmap

### Legend

**SecureDrop Core:** the SecureDrop server code, and any other code required to operate a traditional SecureDrop installation. See the [securedrop](https://github.com/freedomofpress/securedrop) repository for more information.  SecureDrop Core releases are coupled to the [Tails release calendar](https://tails.boum.org/contribute/calendar/) where possible.

**SecureDrop Workstation:** an integrated workstation environment that can connect to a SecureDrop server. See the [securedrop-workstation](https://github.com/freedomofpress/securedrop-workstation) repository for more information.

[[Roadmap/Archive]]

**⋯ = started**\
**✔ = completed**

### Q4 2023
- **SecureDrop Workstation:**
  - ⋯ Update Fedora base template version to fedora38 
  - ⋯ Export submissions to Veracrypt drives
  - ⋯ Support viewing of additional file types
  - ⋯ Qubes 4.2 support:
    - ⋯  Update base template creation process
    - ⋯  Update Qubes RPC policy formats
    - ⋯  Simplify system provisioning
    
- **SecureDrop Server:**
  - ⋯ Use Sequioa for GPG operations :heavy_check_mark: 
  - ⋯ Use continuous workflow for localization :heavy_check_mark: 

### Q1 2024                                                           
- **SecureDrop Workstation:**                                                   
  - ⋯ Add support for cancelling downloads in the SecureDrop Client                                           
  - ⋯ Add network performance information in the SecureDrop Client              
  - ⋯ Qubes 4.2 support:       
    - ⋯  Simplify system provisioning (ongoing)                                                 
    - ⋯  Use Qubes updater for template updates, replacing custom update code   
    - ⋯  Update SecureDrop Client launcher                                      
    - ⋯  Improve installation process                                           
    - ⋯  Add backup/restore for system configuration                            
                                                                                
- **SecureDrop Server:**                                                            
  - ⋯ Add support for Tor PoW-based DDoS protection                             
  - ⋯ Update administration tools for Tails Debian 12 upgrade 
