<h2>1. Database Server Setup</h2>

[Install MongodDB](http://docs.mongodb.org/manual/installation/)


<h2>2. Web Server Setup</h2>

NodeJS provides several binaries to choose from (See [NodeJS Download](http://nodejs.org/download/))


For Ubuntu/Linux distributions, node may be installed by running the following commands:

```sh
curl -sL https://rpm.nodesource.com/setup | sudo bash -
```
Followed by:
```sh
sudo yum install nodejs
```

Run

<h2>3. Git Setup</h2>

[Install git](http://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

```git clone https://github.com/ICBI/medturk.git```



<h2>4. Security Setup</h2>

Change directory to *medturk/node_js/security*. Run the following command:
```
sudo openssl req -nodes -x509 -newkey rsa:2048 -keyout medturk-key.pem -out medturk-cert.pem -days 365
```

This will generate a self-signed certificate valid for a year. It is recommended of course, you do not self-sign. This generates two files: **medturk-key.pem** and **medturk-cert.pem**

<h2>5. Configurations</h2>
TODO




You should now be able to [run medTurk](https://github.com/ICBI/medturk/wiki#running-medturk).