# Installing Cassandra on Ubuntu (AWS t3.small)

See [https://www.cyberithub.com/how-to-install-use-apache-cassandra-on-ubuntu-20-04-lts-focal-fossa/](https://www.cyberithub.com/how-to-install-use-apache-cassandra-on-ubuntu-20-04-lts-focal-fossa/)

## Step 1: Prerequisites

* You should have a running Ubuntu Ubuntu 22.04 LTS.
* You should have sudo or root access to run privileged commands.
* You should have apt or apt-get, curl and tee utility available in your Server.
* Assuming clean Ubuntu installation

## Step 2: Updating & upgrading OS

```bash
cat /etc/os-release
sudo apt update
sudo apt upgrade
sudo reboot
```

## Step 3: Installing Java (Open JDK 11)

```bash
sudo apt install openjdk-11-jdk
java -version
```

## Step 4: Installing Apache Cassandra and checking status

```bash
sudo apt install apt-transport-https
wget -q -O - https://www.apache.org/dist/cassandra/KEYS | sudo apt-key add -
echo "deb http://www.apache.org/dist/cassandra/debian 40x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list


sudo apt update
sudo apt install cassandra
systemctl status cassandra
nodetool status
```

## Step 5: Cassandra command line

```bash
cqlsh
```


