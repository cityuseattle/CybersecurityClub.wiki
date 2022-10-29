## [Installing](https://www.kali.org/get-kali/)

![image](https://user-images.githubusercontent.com/92204097/198830310-1e459250-f955-42d2-95dc-e26f251cc67e.png)

**NOTE**: Check the TA Website for tips on how to install and set up the virtual machine

### Requirements

- [Documentation For Installation](https://www.kali.org/docs/installation/)
- This system could be installed on just about anything with a computer chip

---

### Default Credentials

![image](https://user-images.githubusercontent.com/92204097/198831185-abd3fc1b-ab34-486e-8610-b1e345a51c47.png)

Kali's Default Credentials
Kali changed to a [non-root user policy](https://www.kali.org/docs/policy/kali-linux-user-policy/) by default [since the release of 2020.1](https://www.kali.org/blog/kali-default-non-root-user/).

This means:

During the installation of [amd64 and i386 images](https://www.kali.org/docs/installation/), it will prompt you for a standard user account to be created.

Any default operating system credentials used during Live Boot, or pre-created image (like [Virtual Machines](https://www.kali.org/docs/virtualization/) & [ARM](https://www.kali.org/docs/arm/)) will be:

User: kali
Password: kali
Vagrant image (based on their [policy](https://www.vagrantup.com/docs/boxes/base.html)):

Username: vagrant
Password: vagrant
[Amazon EC2](https://www.kali.org/docs/cloud/aws/):

User: kali
Password: <ssh key>
[Default Tool Credentials](https://www.kali.org/docs/introduction/default-credentials/#default-tool-credentials)
Some tools shipped with Kali, will use their own default hardcoded credentials (others will generate a new password the first time its used). The following tools have the default values:

[BeEF-XSS](https://www.kali.org/tools/beef-xss/)

Username: beef
Password: beef
Configuration File: /etc/beef-xss/config.yaml
MySQL

User: root
Password: (blank)
Setup Program: mysql_secure_installation
[OpenVAS](https://www.kali.org/tools/gvm/)

Username: admin
Password: <Generated during setup>
Setup Program: openvas-setup
[Metasploit-Framework](https://www.kali.org/tools/metasploit-framework/)

Username: postgres
Password: postgres
Configuration File: /usr/share/metasploit-framework/config/database.yml
PowerShell-Empire/Starkiller

Username: empireadmin
Password: password123

### Other

- [Blog](https://www.kali.org/blog/)


