The amplet2 client is currently packaged only for Debian Wheezy and Debian Jessie. Other Linux distributions will need to install from source.

## Install Local RabbitMQ Broker (optional)

Using a local broker helps improve reliability when reporting results, and ensures that measurements are not lost if the central collector is unavailable or unreachable. Results are sent to a [RabbitMQ](http://www.rabbitmq.com/) broker running on the local machine where they are stored in a (RAM and disk backed) queue before attempting to send them to the central collector. Without the local broker the AMP client will discard results if it fails to contact the central collector.

Your distribution may package erlang and the RabbitMQ server and you are free to use those, though depending on your distribution they are probably rather outdated. You are encouraged to use up to date versions from the official providers.

On Debian you can install `erlang` using the [official instructions](https://www.erlang-solutions.com/resources/download.html):

    $ wget https://packages.erlang-solutions.com/erlang-solutions_1.0_all.deb
    $ sudo dpkg -i erlang-solutions_1.0_all.deb

Install `rabbitmq-server` on a Debian client using the [official instructions](http://www.rabbitmq.com/install-debian.html). The default configuration should be fine for our purposes, though you may wish to review what ports the server is listening on externally.

    $ echo "deb http://www.rabbitmq.com/debian/ testing main" |
            sudo tee /etc/apt/sources.list.d/rabbitmq.list
    $ wget -O- https://www.rabbitmq.com/rabbitmq-release-signing-key.asc |
            sudo apt-key add -
    $ sudo apt-get update
    $ sudo apt-get install rabbitmq-server


## Install Newer libcap (Debian Jessie)

The version of `libpcap` available in Debian Jessie has a bug that can break the `tcpping` test in some situations. You will need to install at least `libpcap0.8` >=1.7.4, which can be [downloaded](https://packages.debian.org/jessie-backports/libpcap0.8) as a `.deb` or using the `jessie-backports` [repository](http://backports.debian.org/Instructions/). This isn't an issue in `libpcap0.8` 1.3.0 on Debian Wheezy.


## Install amplet2 Client

Install the amplet2 client itself from the official repositories. If you have a local RabbitMQ broker then you should use the `amplet2-client` package, otherwise you should install `amplet2-client-lite`.

    $ echo "deb http://amp.wand.net.nz/debian/ `lsb_release -c -s` main" |
            sudo tee /etc/apt/sources.list.d/amplet2.list
    $ wget -O- http://amp.wand.net.nz/debian/pubkey.gpg | sudo apt-key add -
    $ sudo apt-get update
    $ sudo apt-get install amplet2-client

The client will need [SSL certificates](https://github.com/wanduow/amplet2/wiki/Amplet2-Client-SSL-Configuration) and [configuration](https://github.com/wanduow/amplet2/wiki/Configuring-the-Amplet2-Client) before it will run. It also has no [tests scheduled](https://github.com/wanduow/amplet2/wiki/Writing-a-Test-Schedule) to be performed.