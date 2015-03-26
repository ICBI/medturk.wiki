<h2>1. medTurk Download</h2>

If you do not have [git installed] (http://git-scm.com/book/en/v2/Getting-Started-Installing-Git), run the following command to download git.

```
sudo yum install git
```
Next, change your directory to ```/var/www``` (you may choose a different directory--this is where the web server will operate from) and run the following command:

```sudo git clone https://github.com/ICBI/medturk.git```

You should now have the folder ```/var/www/medturk``` with all of its contents.

<h2>2. Database Server Setup</h2>
medTurk uses mongoDB as its database server. To [install mongoDB](http://docs.mongodb.org/manual/installation/), create the file ```/etc/yum.repos.d/mongodb-org-3.0.repo``` with the following contents:

```sh
[mongodb-org-3.0]
name=MongoDB Repository
baseurl=http://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.0/x86_64/
gpgcheck=0
enabled=1
```

After this, run the following command:

```sh
sudo yum install -y mongodb-org
```

You can start mongoDB by executing the following command:

```sh
sudo service mongod start
```

If you run the following:

```sh
mongo
```

This should direct you into the mongo shell. From here, commands such as ```show dbs```, will show the available database. Now, we can start the web server.

If running the database as a separate server, ensure your local firewall rules allow incoming connections from the web server
```sh
iptables -I INPUT -s ip_address_of_web_server -p tcp --destination-port 27017 -m state --state NEW,ESTABLISHED -j ACCEPT
iptables -I OUTPUT -d ip_address_of_web_server -p tcp --source-port 27017 -m state --state ESTABLISHED -j ACCEPT
```

Where you replace ```ip_address_of_web_server``` with the IP address of your web server. Also, modify the ```/etc/mongod.conf``` as follows:

```sh
sslPEMKeyFile = etc/ssl/mongodb.pem
sslMode = true
bind_ip=127.0.0.1,ip_address_of_db_server
```

<h2>3. Web Server Setup</h2>
medTurk uses nodeJS as its web server. To install nodeJS, run the following commands:
```sh
curl -sL https://rpm.nodesource.com/setup | sudo bash -
```
```sh
sudo yum install nodejs
```
```sh
sudo yum install -y gcc-c++ make
```

After this, change to the medTurk/node_js directory with (unless you chose a different directory):

```sh
cd /var/www/medturk/node_js
```

From here, run the following command:

```sh
sudo npm install
```

This installs various node packages medTurk uses.


<h2>4. Security Setup</h2>

Change to the directory of **medturk/node_js/security**

```sh
cd /var/www/medturk/node_js/security
```

Now, run the following command:
```
sudo openssl req -nodes -x509 -newkey rsa:2048 -keyout medturk-key.pem -out medturk-cert.pem -days 365
```

This will generate a self-signed certificate valid for a year. It is recommended of course, you do not self-sign. This generates two files: **medturk-key.pem** and **medturk-cert.pem**

<h2>5. Configurations</h2>

**1.** Modify the line ```config['api_url'] = https://localhost ``` in the file ```/var/www/medturk/ui/js/config.js``` accordingly

**2.** Modify the line ```'api_url' : 'https://localhost'``` in the file ```/var/www/medturk/ui/js/config.js``` accordingly 

**3.** Run the following node script

```sh
node /var/www/medturk/node_js/setup.js
```

This creates a default user account of:

**username:** **admin**

**password:** **password**

It also creates indices in mongoDB to optimize performance.




<h2>6. Running medTurk</h2>

Execute the following:

```sh
sudo forever start server.js
```
<br/>
<i>NOTE: If you see the message <code>Failed to load c++ bson extension, using pure JS version</code>
resolve this by following [these instructions](https://github.com/ICBI/medturk/wiki/BSON-Error).</i>
<br/>


To stop the web server, execute the following:
```sh
ps axl | grep node
```

Locate the two node instances and kill them via:
```sh
kill pid
```
Where pid is the process id

