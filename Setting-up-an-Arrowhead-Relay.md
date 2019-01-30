This page is a work in progress

# Introduction
The [RabbitMQ message broker](http://www.rabbitmq.com/) is used by the Gateway Core Systems to send Application System messages between each other. This way a provider and consumer Application System do not need to see each other directly on a network, but the message broker has to hosted on a server that is reachable from the open internet. 

This guide will show you:
* The simplest way to install RabbitMQ on Ubuntu 18.04
* Configurations needed to use the broker with Arrowhead
* RabbitMQ management options

# Installation
The RabbitMQ site has detailed [installation guides](http://www.rabbitmq.com/download.html) for major Linux distributions, Mac OS and Windows. This guide will go over the [Debian installation](http://www.rabbitmq.com/install-debian.html), showing the simplest way one can install RabbitMQ on Ubuntu 18.04.

### Installing Erlang
RabbitMQ has a dependency called Erlang/OTP that has to be manually installed. Some Linux distributions come with Erlang already installed, but these are usually old verions, and does not meet the requirements of the latest RabbitMQ brokers.

The Erlang/OTP and RabbitMQ packages will be installed from the repositories of the RabbitMQ team, so the first step is to add their signing key to `apt-key`:
1. `sudo apt-key adv --keyserver "hkps.pool.sks-keyservers.net" --recv-keys "0x6B73A36E6026DFCA"`

# TLS Configuration

# Management

# Alternative Options