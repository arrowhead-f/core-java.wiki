# Introduction
The [RabbitMQ message broker](http://www.rabbitmq.com/) is used by the Gateway Core Systems to send Application System messages between each other (Inter-Cloud orchestration scenario). This way a provider and consumer Application System do not need to see each other directly on a network, but the message broker has to hosted on a server that is reachable from the open internet. 

This guide will show you:
* The simplest way to install RabbitMQ on Ubuntu 18.04
* Configurations needed to use the broker with Arrowhead
* RabbitMQ management options

# Installation
The RabbitMQ site has detailed [installation guides](http://www.rabbitmq.com/download.html) for major Linux distributions, Mac OS and Windows. **This guide will go over the [Debian installation](http://www.rabbitmq.com/install-debian.html), showing the simplest way one can install RabbitMQ on Ubuntu 18.04.**

### Installing Erlang
RabbitMQ has a dependency called Erlang/OTP that has to be manually installed. Some Linux distributions come with Erlang already installed, but these are usually old verions, and does not meet the requirements of the latest RabbitMQ brokers.

The Erlang/OTP and RabbitMQ packages will be installed from the repositories of the RabbitMQ team, so the first step is to add their signing key to `apt-key`:

1. `sudo apt-key adv --keyserver "hkps.pool.sks-keyservers.net" --recv-keys "0x6B73A36E6026DFCA"`

We add the bintray repository to apt by creating a new file in `/etc/apt/sources.list.d/`:

2. `sudo nano /etc/apt/sources.list.d/bintray.erlang.list`

And copy-paste the following line into this new file:

3. `deb https://dl.bintray.com/rabbitmq/debian bionic erlang`

Save the file and exit by pressing CTRL+X -> Y -> Enter.

Here the 1st parameter is the code name for the Linux distribution (bionic for Ubuntu 18.04), the 2nd parameter (erlang) specifies the erlang version (the latest in this case). 

Finally we can install the Erlang package:

4. `sudo apt-get update && sudo apt-get install erlang-nox`

### Installing RabbitMQ 
Installing the RabbitMQ server has similar steps. Create a file for the RabbitMQ repository in apt:

1. `sudo nano /etc/apt/sources.list.d/bintray.rabbitmq.list`

Copy-paste the following line into the file:

2. `deb https://dl.bintray.com/rabbitmq-erlang/debian bionic main`

Save the file and exit by pressing CTRL+X -> Y -> Enter.

Next up: 

3. `echo "deb https://dl.bintray.com/rabbitmq/debian bionic main" | sudo tee /etc/apt/sources.list.d/bintray.rabbitmq.list`

And finally:

4. `sudo apt-get update && sudo apt-get install rabbitmq-server`

RabbitMQ automatically starts as a daemon service when the installation is done. 

# Management
The RabbitMQ service can be started/stopped as any other service on Ubuntu:

`sudo service rabbitmq-server start`

`sudo service rabbitmq-server stop`

To enable a web based management UI, enter the following command:
`sudo rabbitmq-plugins enable rabbitmq_management`

By default (after it was enabled) the UI is available at `http://{node-hostname}:15672`.

To have an administrator user that can log into this management UI, issue the following commands:

1. `sudo rabbitmqctl add_user [newuser] [password]` (Create a new user for authenticated connections)

2. `sudo rabbitmqctl set_user_tags [newuser] administrator` (Gives the new user administrator privileges)

3. `sudo rabbitmqctl set_permissions -p / [newuser] ".*" ".*" ".*"` (Gives the new user full control of exchanges / queues)

More information about the capabilities of the management UI can be found [here](http://www.rabbitmq.com/management.html).

There are also command line tools available for broker management, more about them [here](http://www.rabbitmq.com/cli.html).

## Using the RabbitMQ message broker as a relay in Arrowhead
The Gatekeeper Core Systems negotiate a relay to use during Inter-Cloud Orchestration. The Gatekeeper requesting the service will send a list of relays it knows about to the receiving Gatekeeper, which will select one relay it also knows and accepts. Relay information is stored in the [Broker](https://github.com/arrowhead-f/core-java/blob/develop/core-common/src/main/java/eu/arrowhead/common/database/Broker.java) database table currently.

The Broker table can look like this for example:

| id  | address  | port  | is_secure  |
|:-:|:-:|:-:|:-:|
|  1 | arrowhead-relay.tmit.bme.hu  | 5672  | N  |
|  2 | arrowhead-relay.tmit.bme.hu  | 5671  | Y |
|  3 | arrowhead-relay2.tmit.bme.hu  | 5672  | N  |
|  4 | arrowhead-relay2.tmit.bme.hu  | 5671  | Y  |

If the Gatekeeper is in secure mode (using TLS), then it will only use secure relays as well, non-secure otherwise. (5672-5671 are the [default port numbers in RabbitMQ](https://www.rabbitmq.com/networking.html#ports) for insecure/secure AMQP connections. The newly installed RabbitMQ broker needs to be added to the Broker database table in order to be used by the Gatekeeper. This can be done by either:

1. Adding the information directly to the database (using CLI or GUI tool)

2. Calling the correct [Gatekeeper REST endpoint](https://github.com/arrowhead-f/core-java/blob/develop/gatekeeper/src/main/java/eu/arrowhead/core/gatekeeper/GatekeeperApi.java#L240)

Example payload for the request (POST @ /gatekeeper/mgmt/brokers):

`[
  {
    "address": "my.host.com",
    "port": 5671,
    "secure": true
  },
  {
    "address": "my.host.com",
    "port": 5672,
    "secure": false
  }
]`


# TLS Configuration
The configuration file should be at `/etc/rabbitmq/rabbitmq.conf`. Please note that prior to RabbitMQ version 3.7.0, the config file was called rabbitmq.config, and it had a different formar (more about that [here](http://www.rabbitmq.com/configure.html#configuration-files)).

Place the following key-value pairs inside the config file:

```
listeners.tcp.default = 5672
listeners.ssl.default = 5671
loopback_users.guest = false
ssl_options.verify               = verify_peer
ssl_options.fail_if_no_peer_cert = false
ssl_options.cacertfile           = /etc/rabbitmq/cert/master_arrowhead_cert.pem
ssl_options.certfile             = /etc/rabbitmq/cert/broker.pem
ssl_options.keyfile              = /etc/rabbitmq/cert/broker.key
```
The test certificates listed here can be found here: https://github.com/arrowhead-f/core-java/tree/develop/certificates/broker

Download them, and place them inside the folder at `/etc/rabbitmq/cert`. 

# Alternative Options
Right now the Gateway Core System uses the RabbitMQ AMQP client, but there are other message brokers that could be considered. Namely we need to examine if ActiveMQ is sufficiently capable or not for the Arrowhead Framework. Both the broker installation process and client codes are much more simple for this message broker, which is an important point of view for the project.