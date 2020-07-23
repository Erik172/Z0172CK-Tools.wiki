
## Install Z0172CK Tools

### Install on Kali Linux

We must first have Python3 and PIP3

```
$ sudo apt install python3 python3-pip
```

{% hint style="info" %}
Z0172CK-Tools only works with python 3
{% endhint %}

We clone the repository from github [https://github.com/Erik172/Z0172CK-Tools](https://github.com/Erik172/Z0172CK-Tools)

```bash
$ git clone https://github.com/Erick172/Z0172CK-Tools
```

Install the dependencies found in the requirements.txt file

```bash
$ bash ./install.sh 
```

```bash
$ sudo pip3 install -r requirements.txt
```

#### Dependencies to install

* Shodan = 1.23.0
* Colorama = 0.4.3
* Ipinfo = 3.0.0

### Install on Termux

```bash
$ pkg install python3 python3-pip nmap 
```

{% hint style="warning" %}
Z0172CK-Tools only works with python 3
{% endhint %}

We clone the repository from github [https://github.com/Erik172/Z0172CK-Tools](https://github.com/Erik172/Z0172CK-Tools)

```bash
$ git clone https://github.com/Erick172/Z0172CK-Tools
```

```bash
$ pip3 install -r requirements.txt
```
