
Resolve this by the following instructions here.

You can resolve this by modifying the file:

```sh
/var/www/medturk/node_js/node_modules/mongodb/node_modules/bson/ext/index.js
```
And replacing the two passages of text of:

 ```sh
require('../build/Release/bson')
```

with

 ```sh
require('bson')
```
After this, change directory:

```sh
cd /var/www/medturk/node_js
```

And execute the following:

 ```sh
sudo npm install bson
```
