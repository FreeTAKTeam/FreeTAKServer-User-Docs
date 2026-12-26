# FreeTAKServer


<img src="assets/FTSLOGOv2.png" width="200" height="200" alt="FTS Logo">

FreeTAKServer (FTS) is a Python3 implementation of a TAK Server.

!!! warning "Maintainer notice (December 26, 2026): Python FTS status and future Rust rewrite"
    I no longer have the capacity or intention to maintain the existing Python implementation. It should therefore be regarded as legacy software. Users should not assume that the current releases will receive security patches, dependency updates, or other maintenance from me, and should assess the risks of continuing to operate them, particularly on Internet-facing systems.

    My long-term intention is to rewrite FreeTAKServer in Rust. This is a future direction, not an active release commitment, and I am not announcing a delivery date.

    My main development effort today is [R3AKT](https://freetakteam.github.io/R3AKT/), which aims to be the spiritual successor of FTS, building on its original vision with expanded capabilities. It is not presented as a drop-in replacement for Python FTS.

    Thank you to everyone who has contributed to FTS, used it, and taken the time to report issues over the years.

    See [maintainer notice #757](https://github.com/FreeTAKTeam/FreeTakServer/issues/757).

## Quick Start

The following historical installation instructions are retained for reference for existing deployments. They are not a recommendation to start a new Python FTS deployment. The old Ansible-based ZeroTouch Installer and its dependencies are not guaranteed to work or receive security updates.

### Cloud: DigitalOcean 

[Create a droplet with Ubuntu 22.04 as the OS.](./Installation/platform/Cloud/DigitalOcean.md)
```bash
wget -qO - bit.ly/freetakhub2 | sudo bash
```
??? tip "Alternate, full path."
    ```bash
    wget -qO - https://raw.githubusercontent.com/FreeTAKTeam/FreeTAKHub-Installation/main/scripts/easy_install.sh | sudo bash
    ```

### Single Board Computer: Raspberry Pi 4

[Create an `sdcard` with Ubuntu 22.04 server x64 as the OS](./Installation/platform/RaspberryPi/Installation.md).

This case is not quite 'zero-touch' as you will need to first identify the IP address of your Raspberry Pi
and set an environment variable.
```bash
export MY_IPA=<the appropriate IP address>
```
??? example "Here is an example capturing the wired LAN address:"
    ```bash
    export MY_IPA=$(ip -4 addr show eth0 | grep -oP '(?<=inet\s)\d+(\.\d+){3}')
    ```

```bash
wget -qO - bit.ly/freetakhub2 | sudo bash -s -- --ip-addr ${MY_IPA}
```
??? tip "Alternate, full path."
    ```bash
    wget -qO - https://raw.githubusercontent.com/FreeTAKTeam/FreeTAKHub-Installation/main/scripts/easy_install.sh | sudo bash -s -- --ip-addr ${MY_IPA}
    ```

### Other

We can not predict all the ways in which these base cases may vary.
In that case you will need to read the [ZeroTouch Installer](Installation/mechanism/Ansible/ZeroTouchInstall.md).

## Overview

A TAK Server, like FTS, services end user devices running client applications such as...
[`ATAK-CIV`](https://play.google.com/store/apps/details?id=com.atakmap.app.civ),
[`WinTAK`](https://www.civtak.org/2020/09/23/wintak-is-publicly-available/),
and [`iTAK`](https://apps.apple.com/us/app/itak/id1561656396).
FTS is a cross-platform project that,
as of release 2.1,
provides Situational Awareness and other capabilities such as:

- Web administration
- Federation Service (Connecting two or more FTS instances)
- Data Package upload and retrieval
- Image transfer and storage
- CoT recording in a database
-  Data Sync / Mission Planning
- Execution of common task lists (using the `ExCheck` plugin for `WinTAK`; `ATAK` plugin only available to users with tak.gov access)
- SSL Encryption
- Command Line Interface for start and stop services
- REST API for the creation of information such as emergency, Enemy units, and so on
- Android Edition
- WebMap
- Pushing of information (video streams, certifications, etc.) to clients
- Component based architecture

The historical roadmap for the 2.x family included:

 - Cloud Management
 - ... Much more!

See the [historical roadmap](https://github.com/FreeTAKTeam/FreeTakServer/milestones?direction=asc&sort=due_date&state=open) for earlier plans; these do not represent current commitments.

## Community
The Python implementation is legacy software and is no longer actively maintained by the original maintainer. [Issues may still be reported](https://github.com/FreeTAKTeam/FreeTakServer/issues), but maintenance is not assured. Use [GitHub's private security reporting](https://github.com/FreeTAKTeam/FreeTakServer/security/advisories) for vulnerabilities.

### FreeTAKTeam
We are FreeTAKTeam, a group of individuals passionate about democratizing Situational Awareness through the power of technology.
Read our [manifesto](About/Manifesto.md).

### Get help!
We have create a customized AI that can answer to most of your questions! check the Pirate Parrot here: https://bit.ly/FTSPirateParrot

### FreeTAKTeam YouTube channel
We have created the [FreeTAKTeam YouTube channel is @freetakteam](https://www.youtube.com/@freetakteam) with tutorials, use cases, and more.

### Tell us what you think!
To discuss with our active developers, you may use:

- The [FTS Discord](https://discord.gg/m8cBzQM2te) Server

### Others

- Are you a fellow Redditor? Join us on the [TAK subreddit](https://www.reddit.com/r/ATAK/)!

### Donate Back
FTS was developed as an open solution through volunteer effort. Historically, contributions supported:

- Maintaining public and testing servers
- Investing in different technologies for R&D

If you feel that FTS is valuable to you,
and you are able to donate in these challenging times,
please consider sending a contribution: [DONATE](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=brothercorvo%40gmail.com&item_name=FreeTAKServer+R%26D&currency_code=CAD&source=url)
![FreeTAKTeamqrcode](https://user-images.githubusercontent.com/60719165/162584843-b7121ff7-40d9-4499-b274-a3ff87c3e587.png)

You can also support the project by buying one of our [T-Shirts](http://tee.pub/lic/elARpZYCmaw)

!!! note
    We are not big fans of `Paypal`,
    but it is the easiest and most accessible way we have found for enabling some form of funding.
    We hope to implement a more ethical system in the future.

### Public Instance

The former public FTS demo is no longer recommended. Its current availability, operator and maintenance status have not been verified. See the [Public Server notice](About/PubServer.md).

!!! warning
    The documentation for FTS is a work-in-progress.
    If you find any of the documentation confusing please discuss it on the [FTS Discord server](https://discord.gg/m8cBzQM2te) .
    Please [report any errors as an issue](https://github.com/FreeTAKTeam/FreeTAKServer-User-Docs/issue).
    
