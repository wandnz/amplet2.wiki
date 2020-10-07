The amplet2 server components are packaged for Debian (Jessie, Stretch, Buster) and Ubuntu (16.04 Xenial, 18.04 Bionic). Other Linux distributions will need to install from source.

## Install Packages

Add the official AMP repositories and install the amplet2 server packages:

    wget -O- https://bintray.com/user/downloadSubjectPublicKey?username=wand | sudo apt-key add -
    echo "deb https://dl.bintray.com/wand/amp `lsb_release -c -s` main" | sudo tee /etc/apt/sources.list.d/bintray.amplet2.list
    sudo apt-get install apt-transport-https
    sudo apt-get update

    apt-get install nntsc ampy amp-web amppki

While installing ```ampy``` you will be prompted to create an administrator account which will have full access to data, test schedules and user account management. This account will be able to login through the web interface, unless manually removed from the database after creating your other user accounts.

While installing ```amppki``` you will be prompted for a fully-qualified domain name to create a certificate for. This should be the name used by amplet2 clients to connect to this machine - if the name in the certificate doesn't match the name the clients are expecting then they will drop the connection.

## Configure RabbitMQ

Copy the sample configuration file into position:

    sudo cp /usr/share/doc/amplet2-server/examples/server-rabbitmq.config /etc/rabbitmq/rabbitmq.config

Edit the locations of the various SSL files. If you're using ```amppki``` then the relevant options should look like:

    {cacertfile, "/etc/amppki/cacert.pem"},
    {certfile, "/etc/amppki/server/amppki-cert.pem"},
    {keyfile, "/etc/amppki/server/amppki-key.pem"},

Restart it so the changes take effect:

    sudo /etc/init.d/rabbitmq-server restart
