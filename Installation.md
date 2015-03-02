**1.** [Install MongodDB](http://docs.mongodb.org/manual/installation/)


**2.** [Install NodeJS](http://nodejs.org/download/)

**3.** [Install npm](https://github.com/npm/npm)

**4.** ```git clone https://github.com/ICBI/medturk.git```

**5.** Change directory to *medturk/node_js*. Run: ```npm install```

**6.** Change directory to *medturk/node_js/security*. Run the following command:
```
sudo openssl req -x509 -newkey rsa:2048 -keyout medturk-key.pem -out medturk-cert.pem -days 365
```

This will generate a self-signed certificate valid for a year. It is recommended of course, you do not self-sign. This generates two files: **medturk-key.pem** and **medturk-cert.pem**


You should now be able to [run medTurk](https://github.com/ICBI/medturk/wiki#running-medturk).