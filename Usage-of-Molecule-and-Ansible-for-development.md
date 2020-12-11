We use Ansible heavily in SecureDrop project. Except the actual installation process, we use Molecule along with ansible for the other steps.
All the available molecule scenarios can be found at `./molecule/` directory.

- builder-xenial
- builder-focal
- testinfra
- vagrant-packager
- fetch-tor-packages
- libvirt-staging-xenial  
- libvirt-staging-focal
- qubes-staging-focal
- qubes-staging-xenial
- upgrade
- virtualbox-staging-xenial

## Builder Xenial and builder Focal

These 2 scenarios build the debian packages for the `SecureDrop` server code and related packages.
For the following, we will examine the `builder-focal` scenario.

Let us dig into the files in the scenario.

<dl>
<dt>ansible-override-vars.yml</dt>
<dd>The file contains two variables which are used in conditions to mark that we are building for Focal. These are used inside of the actual package building roles.</dd>
<dt>aptpreferences.conf</dt> 
<dd>Apt file</dt>
<dt>create.yml</dt>
<dd>This creates all the containers defined in the molecule.yml file.</dd>
<dt>destroy.yml</dt>
<dd>Destroys the containers created in the create step</dd>
<dt>Dockerfile</dt>
<dd>Dockerfile for the builder container image, this needs to pushed to the container repository</dd>
<dt>image_hash</dt>
<dd>Hash of the container image</dd>
<dt>Makefile</dt>
<dd>The make file</dd>
<dt>molecule.yml</dt>
<dd>Main file which defines all configurations, from where to find the Ansible roles, and what all steps should be takes for this scenario.</dd>
<dt>playbook.yml</dt>
<dd>After the containers are running, this runs the various roles to build the actual packages. It also does the initial package testing. Check the various roles in "Build SecureDrop application Debian package from local repository." task to find which package gets build via which container.</dd>
<dt>push.sh</dt>
<dd>To push the container image.</dd>
<dl>