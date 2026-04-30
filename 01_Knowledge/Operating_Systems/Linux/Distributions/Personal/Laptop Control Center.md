---
link: https://btt.community/t/monster-laptoplarda-linux-icin-control-center-ve-suruculerin-kurulumu/1746
aliases: cecd0200-c2cc-4a9a-b8a2-e301f1fe0dd6
modified: 2026-02-09 20:58:12
---

There were no keyboard lighting or fan controls on the Linux side of Monster computers. There was also no Control Center.

As it is known, Monster computers are made by the Clevo brand. That is why different brands in the world use the same computers as Monster. Tuxedo Computer, which uses Clevo laptops that support Linux, has written a driver and Control Center program for Linux.

Everything works without any problems. You can even activate different modes when on battery and when connected to an outlet.

My laptop is Monster Abra A5 v16.6 and it works fine. I haven't tried it on other models.

I'm leaving the link explaining the installation of the program and the GitHub repo here. If there are any changes in the future, you can check it out.

[Tuxedo-Control-Center Official Site Setup Guide](https://www.tuxedocomputers.com/en/Infos/Help-and-Support/Instructions/Add-TUXEDO-Computers-software-package-sources.tuxedo)

[Tuxedo-Control-Center Github Repository](https://github.com/tuxedocomputers/tuxedo-control-center)

## [](https://btt.community/t/monster-laptoplarda-linux-icin-control-center-ve-suruculerin-kurulumu/1746#p-6061-kurulum-1)Setup

### [](https://btt.community/t/monster-laptoplarda-linux-icin-control-center-ve-suruculerin-kurulumu/1746#p-6061-debian-ubuntu-2)Ubuntu

First, let's add the repos to the apt list (it says jammy because it's Ubuntu 22.04. Those who use different versions should change it):

`echo -e "deb https://deb.tuxedocomputers.com/ubuntu jammy main" | sudo tee -a /etc/apt/sources.list.d/tuxedocomputers.list`

Next, let's add gpg to apt:

`cd /etc/apt/trusted.gpg.d/ sudo wget https://deb.tuxedocomputers.com/0x54840598.pub.asc`

Then let's update the repos and install the program:

`sudo apt-get update && sudo apt-get install tuxedo-control-center`
