# Amazon Image (AMI) for Opa
**Try and Hack Opa in 10 min with the [Opa AMI](#how-to)!**

This page explains how to hack the Opa framework itself. If you just want to write applications with Opa, read [Getting started](https://github.com/MLstate/opalang/wiki/Getting-started).

### ![AWS icon](https://www.skydera.com/site_media/static/img/clouds/aws_icon_large.jpg) Table of Contents

[How to](#how-to) | [FAQ](#faq)

# Introduction

[Try](#try) | [Hack](#hack) | [Contribute](#contribute)

<a name="try"></a>
### Try

This image has everything installed to try Opa in a few seconds:

```sh
opa create myapp
cd myapp
make run
```

But it's much more!

<a name="hack"></a>
### Hack

You want to compile Opa from [sources](https://github.com/MLstate/opalang) and hack the code, but you don't have the time to install the dependencies and developments tools?
This image is ready to use. More information in the [how-to section](#how-to).

```sh
git commit -m "[feature] Something new for Opa"
```

<a name="contribute"></a>
### Contribute

If you added a new feature or fixed a bug, send us a pull-request and join the [contributors wall](https://github.com/MLstate/opalang/graphs/contributors).

<a name="how-to"></a>
# How to

Launch the <a href="https://console.aws.amazon.com/ec2/home?region=us-east-1#launchAmi=ami-c9388ca0" target="_blank">Opa AMI (ami-c9388ca0)</a>. In the meantime, [fork](https://github.com/MLstate/opalang/fork_select) the opalang repository.

When your instance is ready, connect via ssh:

```sh
ssh -i key.pem ubuntu@ec2-xxx-xxx-xxx-xxx.compute-x.amazonaws.com
```
Clone the forked opalang repository:

```sh
git clone https://github.com/username/opalang.git
```

Configure:

```sh
cd opalang
./configure
```

It will check that all required dependencies are installed (and of course they are!). 

Compile the code and install:

```sh
make
sudo make install
```

<a name="faq"></a>
# FAQ

## What type of instance should I use?

A `Medium Instance` is a good start, it will take approximatively 10 min to compile the code the first time on it. But if you are patient then a two times slower `Small Instance` is ok.

A `Micro Instance` can be used to try Opa, but is too slow and doesn't have enough memory to hack and compile the code. 

## What is the distribution?

We forked the official Ubuntu Server 12.04 LTS AMI.