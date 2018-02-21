## About SecureDrop project

[SecureDrop](https://securedrop.org) is an open-source whistleblower submission system that media organizations can use to securely accept documents from and communicate with anonymous sources. It was originally created by the late Aaron Swartz and is currently managed by [Freedom of the Press Foundation](https://freedom.press).

The project has a few different parts, the actual web application is a Python Flask application which gets deployed in the news organizations along with a monitoring service on a second computer. The admin and journalists access the system using separate laptops and Tails based USB sticks. The access to the application is only available over [Tor](https://www.torproject.org) network.

### Contacting the developers and rest of the community

We use a [gitter channel](https://gitter.im/freedomofpress/securedrop) and a [forum](https://forum.securedrop.club/c/development) for all the communication related to the development of the project. We also have daily video stand up meetings at 18:00UTC. Any interested student should come to the gitter channel and say "Hi". The developers of the project are located in different timezones all across the world, so it may take sometime before someone replies on the channel.

### Links to read before everything else

* [How To Ask Questions The Smart Way](http://catb.org/~esr/faqs/smart-questions.html)
* [Communication guidelines](http://www.shakthimaan.com/downloads/glv/presentations/communication-guidelines.pdf)

### Getting started with development of SecureDrop

We maintain a [full section of documents](https://docs.securedrop.org/en/latest/development/getting_started.html) on how to get started with development of SecureDrop. Please start from there and ask any question you have in the [gitter channel](https://gitter.im/freedomofpress/securedrop) or the [forum](https://forum.securedrop.club/c/development) .

### Tips for writing GSoC application

Please mention *SecureDrop* in the title of your student application. Use the [student template](http://python-gsoc.org/studenttemplate.html) from the PSF to write your application. Remember to showcase all of your previous Open Source contribution and also provide the URL of your blog.

## Project Ideas

The following are the project ideas we already have. Students can choose any of the following to work, or they can come the gitter channel mentioned above to discuss any new ideas.

### Improve monitoring of SecureDrop source interfaces

- **Description**: We currently use Nagios to monitor source interfaces. We send alerts to SecureDrop administrators when we detect their source interfaces are down. Unfortunately the current approach leads to a lot of false positives, which causes admin frustration and confusion. The student’s project would be to develop an improved monitoring solution using the Tor stem library and integrate it into the securedrop.org directory (being migrated to Django).
- **Skills required** Python, Django, stem
- **Difficulty level**: Intermediate
- **Related links to read**: [stem documentation](https://stem.torproject.org/)
- **Potential mentors**: [redshiftzero](https://github.com/redshiftzero), [kushaldas](https://github.com/kushaldas)

### Add SecureDrop packages to Debian GNU/Linux and tails

- **Description** Rewrite [ansible based package creation](https://github.com/freedomofpress/securedrop/tree/develop/install_files/ansible-base/roles/build-generic-pkg) for the [SecureDrop app](https://github.com/freedomofpress/securedrop/tree/develop/install_files/ansible-base/roles/build-securedrop-app-code-deb-pkg) into proper [Debian GNU/Linux packages](https://www.debian.org/doc/debian-policy/) and submit them to Debian GNU/Linux.  After the packages are part of the official Debian GNU/Linux distribution, propose them for integration in [tails](https://tails.boum.org/).
- **Skills required** Ansible, Python, Debian GNU/Linux packaging
- **Difficulty level** Intermediate
- **Related links to read** [pdf-redact-tools added to Debian GNU/Linux](https://github.com/firstlookmedia/pdf-redact-tools/issues/26), [pdf-redact-tools package proposal to tails](https://labs.riseup.net/code/issues/15052)
- **Potential mentors** [Loïc Dachary](mailto:loic@dachary.org), [heartsucker](https://github.com/heartsucker), [kushaldas](https://github.com/kushaldas)

### Reproducible builds for SecureDrop Debian packages
- **Description**: The Debian packages used for SecureDrop are built from a signed git tag on the GitHub repository, then distributed via an apt repository. The package build process is not reproducible, however, so users who wish to verify the integrity of the packages beyond trusting the SecureDrop Release Signing Key cannot easily do so. 
- **Skills required** Debian, packaging, diffoscope
- **Difficulty level**: Intermediate
- **Related links to read**
- **Potential mentors**: [conorsch](https://github.com/conorsch),  [kushaldas](https://github.com/kushaldas)

### Prototype client-side cryptography for use in SecureDrop
- **Description**: SecureDrop currently encrypts submissions server-side. An attacker that is able to compromise the SecureDrop server can read submissions in server memory before submissions are written (encrypted) to disk. SecureDrop does not perform client-side cryptography, as we recommend sources to disable JavaScript, as it may be an attack vector to serve JavaScript-based exploits from an attacker-controlled server (a watering hole attack). However, if we used a browser extension ([see one approach here](https://github.com/tasn/webext-signed-pages)) that for example, only executes code that is signed by a developer, then we could perform encryption client-side while preventing the execution of potentially malicious code, thus ensuring end-to-end encryption of SecureDrop submissions.
- **Skills required** JavaScript, cryptography, UI/UX
- **Difficulty level**: Hard
- **Related links to read**: [SecureDrop issue #92: client-side crypto](https://github.com/freedomofpress/securedrop/issues/92), [Background on the use of JavaScript exploits to deanonymize Tor users](https://arstechnica.com/information-technology/2013/08/attackers-wield-firefox-exploit-to-uncloak-anonymous-tor-users/)
- **Potential mentors**: [redshiftzero](https://github.com/redshiftzero),  [emkll](https://github.com/emkll)

### Prototype Greenfield Re-Design of the Logging story with Elasticsearch-Logstash + OSSEC
A SecureDrop production deployment today currently utilizes a second physical instance dedicated to running [ossec HIDS](https://ossec.github.io/) and sending out email alerts. The current design is frail and barrages the administrator with messages that are not directly actionable. Internally at FPF, we have a lot of experience with the ELK stack (Elasticsearch-Logstash-Kibana) coupled with Elastalert for generating actionable alerts. We need someone to go one step further, do further research, and integrate a HIDS (OSSEC the first likely candidate) into the system and get actionable alerts firing again!
- **Skills required** Python, Docker 
- **Difficulty level**: Hard
- **Potential mentors**: [msheiny](https://github.com/msheiny),  [conorsch](https://github.com/conorsch)

### Develop SecureDrop admin client
- **Description**: SecureDrop instances are installed and administered using a basic command-line administration tool (a combination of ansible, bash and python scripts). The goal of this project would be develop a user-friendly graphical interface to allow an easy and user-friendly way to install and maintain a SecureDrop instance. This would reduce SecureDrop’s administrative burden and decrease the technical skill level required for a SecureDrop administrator.

- **Skills required** Python, UI/UX
- **Difficulty level**: Easy
- **Related links to read**: [SecureDrop issue #2976: add securedrop-admin upgrade command](https://github.com/freedomofpress/securedrop/issues/2976)- **Potential mentors**: [redshiftzero](https://github.com/redshiftzero), [kushaldas](https://github.com/kushaldas)