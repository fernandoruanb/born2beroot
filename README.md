
<p align="center">
  <img src="https://github.com/ayogun/42-project-badges/raw/main/covers/cover-born2beroot-bonus.png" width="100%">
</p>

<h1 align="center">
  <a href="https://github.com/fernandoruanb/born2beroot">
    <img src="https://github.com/ayogun/42-project-badges/raw/main/badges/born2berootm.png" alt="Born2BeRoot badge">
  </a>
  <br>
  Born2BeRoot
  <br>
</h1>

<h4 align="center">
  A system administration project focused on virtual machines, Linux fundamentals, security policies, user management, monitoring, and practical command-line mastery.
</h4>

<p align="center">
  <img src="https://img.shields.io/badge/Final%20Score-125%2F125-00C853?style=for-the-badge" alt="Final Score 125/125">
  <img src="https://img.shields.io/badge/System-Debian-A81D33?style=for-the-badge&logo=debian" alt="System Debian">
  <img src="https://img.shields.io/badge/Category-System%20Administration-blueviolet?style=for-the-badge" alt="System Administration">
  <img src="https://img.shields.io/badge/Bonus-Included-brightgreen?style=for-the-badge" alt="Bonus Included">
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Status Completed">
</p>

<p align="center">
  <a href="#about-the-project">About</a> •
  <a href="#why-virtual-machines-matter">Why Virtual Machines Matter</a> •
  <a href="#project-scope">Project Scope</a> •
  <a href="#why-i-chose-debian">Why I Chose Debian</a> •
  <a href="#security-and-system-administration">Security and System Administration</a> •
  <a href="#monitoring">Monitoring</a> •
  <a href="#bonus-services">Bonus Services</a> •
  <a href="#practical-walkthrough">Practical Walkthrough</a> •
  <a href="#what-this-project-teaches">What This Project Teaches</a> •
  <a href="#team">Team</a>
</p>

---

## About the Project

<html>
<p align="center">
  <img src="./assets/born2beroot_vm.png" alt="Born2BeRoot virtual machine illustration" width="100%">
</p>
<p align="center">
  <sub>Virtual machine environment used as the foundation of the project</sub>
</p>
</html>

**Born2BeRoot** is an introduction to **virtualization, Linux system administration, security policies, and command-line based server management**.

More than simply installing a Linux system, the project pushes us beyond the mindset of a regular user and closer to the perspective of a **system administrator**.

Its purpose is to teach, in practice, how a Linux system is structured and managed:

- how virtual machines work
- why isolation matters
- how Linux folders and services are organized
- how users and groups are created
- how password policies are enforced
- how logs are inspected
- how scheduled tasks work
- how monitoring scripts can summarize the health of a system

It does not aim to be equivalent to a full certification such as **LPIC-1**, but it clearly introduces several important topics from that world and does so through direct practice, configuration, and oral defense during evaluation.

That practical dimension is what makes the project so valuable.

You are not just reading about administration.

You are configuring, verifying, defending, and proving that you understand what the system is doing.

---

## Why Virtual Machines Matter

Before virtual machines became widespread, testing and isolating systems was far more expensive and inconvenient.

If a company needed multiple environments, different operating systems, or isolated test platforms, the usual solution was often to buy and maintain **more physical machines or servers**.

That introduced many problems:

- higher hardware cost
- more energy consumption
- more maintenance
- more updates to manage
- underused resources sitting idle
- greater operational complexity

Virtual machines help solve that.

They allow us to run an isolated operating system inside another system through a **hypervisor**, reserving part of the host machine's resources to create a controlled environment.

This makes it possible to:

- test different operating systems on one machine
- isolate experiments safely
- reduce infrastructure cost
- simulate server setups without extra hardware
- analyze risky behavior in a contained environment
- work with repeatable system configurations

This is one of the major reasons virtualization became so important in modern computing.

It gave companies, researchers, and developers a practical way to create multiple isolated systems using the same physical machine.

Later, this idea would be taken even further with automation and orchestration tools such as **Vagrant** and **Ansible**, and in another direction with containers such as **Docker**, which becomes especially relevant in future infrastructure-oriented projects like **Inception**.

But for Born2BeRoot, the core lesson is clear:

> **Virtual machines are a foundation for safe, reproducible, and cost-effective system experimentation.**

---

## Project Scope

For this project, the system had to be installed and configured using either:

- **Debian**
- or **Rocky Linux**

The subject also forbids the use of a graphical environment, which is completely coherent with the objective of the project.

The focus is the **CLI — Command Line Interface**.

That means the student must interact with the operating system directly through the terminal, configuring the environment manually and understanding what is happening at each step.

This includes practical contact with topics such as:

- operating system installation
- disk partitioning
- Linux file system structure
- user and group management
- password aging and expiration rules
- hostname and sudo configuration
- service control
- logs and monitoring
- crontab
- shell scripting
- system verification during defense

Born2BeRoot is therefore not just a Linux setup project.

It is a guided entrance into the logic of **real administrative responsibility**.

---

## Why I Chose Debian

For this project, I chose **Debian**.

The reason was strategic.

Debian tends to feel more approachable for students who are beginning their Linux journey, especially for those already familiar with the **APT** package manager through Debian-based systems such as Ubuntu.

Rocky Linux is also a strong option, especially for those who want closer contact with the Red Hat ecosystem, but for an introductory system administration project, Debian offered a more natural environment for my tests and exploration.

Its package management flow, familiarity, and accessibility made it a better fit for my learning path in this context.

So while both distributions were valid, **Debian** was the most coherent choice for me.

---

## Security and System Administration

A major part of **Born2BeRoot** is understanding that administration is not only about making the machine work.

It is about making the machine work **safely and predictably**.

That includes enforcing clear system rules.

Some of the important topics explored in the project are:

- creation of new users
- creation and management of groups
- sudo permissions
- password policy enforcement
- password aging rules
- applying security changes to existing users
- system logs inspection
- scheduled automation with `cron`
- writing verification and monitoring scripts

For example, when password policies are changed, existing users must also receive the correct rules, which is why commands such as `chage` become important in practice.

This is where the project becomes much more interesting than a superficial Linux introduction.

It teaches that configuration changes are not merely theoretical.

They must be applied, verified, and defended with precision.

And this is exactly the kind of mindset that starts separating a casual Linux user from someone who is beginning to understand **system administration logic**.

---

## Monitoring

The project goes beyond base machine configuration and enters the territory of **system observation and reporting**.

One of the most interesting parts of the bonus is the idea of collecting relevant machine information and displaying it in a clear and periodic way.

This reinforces a very important lesson:

> a good administrator does not only configure a system — they also observe it.

A machine should not be treated as a black box.

Its behavior, usage, and state must be visible.

That is why monitoring scripts are such an important extension of the project.

They help transform raw system data into operational awareness.

---

## Bonus Services

Because this version includes the **bonus**, the project goes beyond the mandatory system configuration.

For the bonus part, I set up a functional **WordPress website** using:

- **lighttpd**
- **MariaDB**
- **PHP**
- **WordPress**

This bonus stage expanded the machine beyond the base system administration requirements and introduced practical service deployment inside the virtual machine.

---

## Practical Walkthrough

Now comes the practical side of the project through images.

This is where the abstract explanation becomes concrete.

The screenshots below can be used to demonstrate the full environment step by step:

- operating system installation
- partition layout
- encrypted or protected structures if configured
- hostname and user setup
- sudo and group configuration
- password policy files
- `chage` verification
- cron configuration
- monitoring script output
- service and log inspection

<html>
<p align="center">
  <img src="./assets/install.png" alt="System installation" width="100%">
</p>
<p align="center">
  <sub>System installation and initial configuration</sub>
</p>
</html>

<html>
<p align="center">
  <img src="./assets/partitions.png" alt="Disk partition structure" width="100%">
</p>
<p align="center">
  <sub>Disk partitioning and system structure</sub>
</p>
</html>

<html>
<p align="center">
  <img src="./assets/users_and_groups.png" alt="Users and groups management" width="100%">
</p>
<p align="center">
  <sub>User, group, and privilege management</sub>
</p>
</html>

<html>
<p align="center">
  <img src="./assets/password_policy.png" alt="Password policy rules" width="100%">
</p>
<p align="center">
  <sub>Password rules, aging policies, and verification</sub>
</p>
</html>

<html>
<p align="center">
  <img src="./assets/cron_monitoring.png" alt="Cron and monitoring script" width="100%">
</p>
<p align="center">
  <sub>Cron scheduling and monitoring script output</sub>
</p>
</html>

These images are especially important because Born2BeRoot is a project that lives in the details.

A correct defense depends not only on having configured the system, but on being able to explain each decision clearly.

---

## What This Project Teaches

For me, **Born2BeRoot** is a project about changing perspective.

It teaches that Linux is not just an interface where commands are typed.

It is a structured system with rules, services, permissions, policies, logs, users, storage, and security decisions that must all work together.

More importantly, it teaches that virtualization is not just a convenience.

It is a key technological step that made modern infrastructure far more efficient, flexible, and testable.

This project also creates a bridge to future studies.

It prepares the mind for:

- deeper Linux administration
- server reasoning
- DevOps concepts
- automation tools
- containerization
- infrastructure projects

In that sense, Born2BeRoot is one of the first moments in the 42 journey where the student starts seeing the machine not only as a user, but as someone responsible for its structure and behavior.

---

## Team

**Born2BeRoot** is an individual project at **École 42**.

This version was developed as part of my journey into Linux, virtualization, security, and system administration fundamentals.

---

## Final Note

For me, **Born2BeRoot** was much more than a Linux setup project.

It was a project about:

- understanding why virtual machines were created
- seeing the practical value of isolation
- learning Linux from an administrative perspective
- managing users, groups, and permissions
- applying real password and security policies
- reading logs and configuring cron jobs
- observing the machine through monitoring
- building confidence in command-line based system management

What makes **Born2BeRoot** special is that it changes the student's relationship with the operating system.

You stop interacting with Linux only as a user.

You begin to understand it as a system that must be configured, maintained, protected, and explained.

**Final result:** `Born2BeRoot` (bonus included) — **125/125**  
**Status:** Completed
