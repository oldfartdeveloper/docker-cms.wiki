# Introduction

This is taken from my notes on the [Pivotal card titled "Spin up production-level CMS box for staging on EC2"](https://www.pivotaltracker.com/story/show/87680672).

## Purpose (Feb 5, 2015)

In preparation for having to replace our existing CMS prod box.  The purpose here is to generate an EC2 box using Docker and test it in staging first in verify w/o having to risk problems in prod right away.

# Links

* [AWS Standard Ubuntu Installation](https://docs.docker.com/installation/amazon/#standard-ubuntu-installation)
* [Docker for Ubuntu 12.04 Installation](https://docs.docker.com/installation/ubuntulinux/)

# AWS EC2 Box Info (Feb 5, 2015)

There is an AWS EC2 `m1.large` box that I spun up last night (Feb 4) named **Rails Docker**.

## SSH

You can `ssh` into it:

```bash
ssh -i /Users/SSmith/work/hedgeye-cms/resources/ec2/ProductionKeys2.pem ubuntu@ec2-54-161-198-199.compute-1.amazonaws.com
```

Feel free to add your own RSA public key to the `.ssh/authorized_keys` file.

## Installing Docker on a new EC2 Instance

> NOTE!  The following steps have already been done on this instance, you do NOT have to run them again!

I read how to do this in [Docker for Ubuntu 12.04 Installation](https://docs.docker.com/installation/ubuntulinux/) (about 1/2 way down the page):

1.  `ssh` into the above box.

    ```bash
ssh -i /Users/SSmith/work/hedgeye-cms/resources/ec2/ProductionKeys2.pem ubuntu@ec2-54-161-198-199.compute-1.amazonaws.com
    ```

1.  Run the following sequence of commands to install Docker:

    ```bash
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 36A1D7869245C8950F966E92D8576A8BA88D21E9
sudo apt-get update
sudo apt-get install lxc-docker
    ```

## Installing Ubuntu 12.04 image:

Next command was to download the ubuntu image.  So, while ssh'd into the new EC2 box:

```bash
sudo docker run -i -t ubuntu /bin/bash
```

Running this command gave me the following response:

```bash
Unable to find image 'ubuntu:latest' locally
ubuntu:latest: The image you are pulling has been verified

511136ea3c5a: Pull complete
27d47432a69b: Pull complete
5f92234dcf1e: Pull complete
51a9c7c1f8bb: Pull complete
5ba9dab47459: Pull complete
Status: Downloaded newer image for ubuntu:latest
root@7eaa6bbf8166:/#
```

As suggested by the document, I `exit`d and ssh'd back in.  This time is showed that the latest Ubuntu 12.04.5 had been installed and now Docker is running:

```bash
Welcome to Ubuntu 12.04.5 LTS (GNU/Linux 3.2.0-69-virtual x86_64)

 * Documentation:  https://help.ubuntu.com/

  System information as of Thu Feb  5 03:03:26 UTC 2015

  System load:  0.0               Processes:              74
  Usage of /:   18.7% of 7.87GB   Users logged in:        0
  Memory usage: 2%                IP address for eth0:    10.28.140.26
  Swap usage:   0%                IP address for docker0: 172.17.42.1

  Graph this data and manage this system at:
    https://landscape.canonical.com/

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

New release '14.04.1 LTS' available.
Run 'do-release-upgrade' to upgrade to it.



Last login: Thu Feb  5 02:32:49 2015 from wsip-98-191-202-33.oc.oc.cox.net
```

## Installing Desired Software Packages

*TODO: need to copy Dockerfiles down from the EC2 instance.*


