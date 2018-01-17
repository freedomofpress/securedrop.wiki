## About SecureDrop project

[SecureDrop](https://securedrop.org) is an open-source whistleblower submission system that media organizations can use to securely accept documents from and communicate with anonymous sources. It was originally created by the late Aaron Swartz and is currently managed by [Freedom of the Press Foundation](https://freedom.press).

The project has a few different parts, the actual web application is a Python Flask application which gets deployed in the news organizations along with a monitoring service on a second computer. The admin and journalists access the system using separate laptops and Tails based USB sticks. The access to the application is only available over [Tor](https://www.torproject.org) network.

### Contacting the developers and rest of the community

We use a [gitter channel](https://gitter.im/freedomofpress/securedrop) and a [forum](https://forum.securedrop.club/c/development) for all the communication related to the development of the project. We also have daily video stand up meetings at 18:00UTC. Any interested student should come to the gitter channel and say "Hi". The developers of the project are located in different timezones all across the world, so it may take sometime before someone replies on the channel.

### Getting started with development of SecureDrop

We maintain a [full section of documents](https://docs.securedrop.org/en/latest/development/getting_started.html) on how to get started with development of SecureDrop. Please start from there and ask any question you have in the [gitter channel](https://gitter.im/freedomofpress/securedrop) or the [forum](https://forum.securedrop.club/c/development) .

### Tips for writing GSoC application

Please mention *SecureDrop* in the title of your student application. Use the [student template](http://python-gsoc.org/studenttemplate.html) from the PSF to write your application.

## Project Ideas

The following are the project ideas we already have. Students can choose any of the following to work, or they can come the gitter channel mentioned above to discuss any new ideas.

### Add SecureDrop packages to Debian GNU/Linux and tails

- **Description**
Rewrite [ansible based package creation](https://github.com/freedomofpress/securedrop/tree/develop/install_files/ansible-base/roles/build-generic-pkg) for the [SecureDrop app](https://github.com/freedomofpress/securedrop/tree/develop/install_files/ansible-base/roles/build-securedrop-app-code-deb-pkg) into proper [Debian GNU/Linux packages](https://www.debian.org/doc/debian-policy/) and submit them to Debian GNU/Linux. 

After the packages are part of the official Debian GNU/Linux distribution, propose them for integration in [tails](https://tails.boum.org/).

- **Skills required**

* Ansible
* Python
* Debian GNU/Linux packaging

- **Difficulty level**

Intermediate

- **Related links to read**

* [pdf-redact-tools added to Debian GNU/Linux](https://github.com/firstlookmedia/pdf-redact-tools/issues/26)
* [pdf-redact-tools package proposal to tails](https://labs.riseup.net/code/issues/15052)

- **Potential mentors**

[Loïc Dachary](mailto:loic@dachary.org)
[heartsucker](https://github.com/heartsucker)
[kushaldas](https://github.com/kushaldas)

### Idea 2



- **Description**
- **Skills required**
- **Difficulty level**
- **Related links to read**
- **Potential mentors**
