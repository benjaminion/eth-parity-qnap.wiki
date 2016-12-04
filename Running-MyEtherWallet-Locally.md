MyEtherWallet is awesome.

I wanted to try running [MyEtherWallet](https://myetherwallet.com) (MEW) locally on the QNAP box for use with my [Ledger Nano S](https://www.ledgerwallet.com/products/12-ledger-nano-s). This is mainly because I had trouble accessing the node's Parity UI on the laptop I use most, but also because MEW works so beautifully with the Ledger device. Of course I could just use the Web version of MEW, but if you're going to go to all the trouble of running your own Ethereum node, you might as well use it.

The following is based on the [instructions](https://github.com/kvhnuke/etherwallet/tree/gh-pages#use-your-own-servernode-guide) on the MEW GitHub pages, but it turns out to be a bit more complicated if you are not running MEW on the same machine as you are browsing from. I ended up doing a fair bit of hacking around. The below gets the job done but may not be optimal.

If you are using the Ledger Nano S, MEW insists that you connect with HTTPS; otherwise you can use HTTP. I've noted below where the configurations differ - HTTP is a little bit easier of course.

In the below I have applied the following settings. Feel free to change them for your own environment. As long as you are consistent it should all be fine.
* Hostname: `mew.local`
* QNAP IP address: `192.168.1.202`
* MEW API port: `3000`
* MEW web page port: `8081`

Note that I am just accessing the local MEW instance from my LAN, behind a NAT gateway and firewall. Instructions for putting up an Internet facing instance would differ, and security would be a big deal.

## Setting up the API Server on the QNAP

1. Install _Node.js v4_ from QNAP AppCenter.
2. Follow the [official instructions](https://github.com/kvhnuke/etherwallet/tree/gh-pages#use-your-own-servernode-guide) steps 1 through 4 (download and extract source repository; run `npm install` in the _json\_relay\_node_ directory; open the _response.js_ file).
3. In _response.js_ set both of the host addresses to `127.0.0.1`. This assumes that you are running Parity with default options for JSON RPC (i.e. the JSON RPC interface is running only on _localhost_).

Now we need to insert some extra steps to configure the _runServer.js_ file. Depending on whether you plan to use HTTPS or HTTP, use one of the following scripts.

Notes:
* With the HTTPS set-up, the certs are self-signed by QNAP and the Chrome browser will complain bitterly. In the end it will all work, though. I found this key and certificate ready-installed on my QNAP box. YMMV.
* The vhost name is up to you. I chose `mew.local` for consistency with other things on my network.
* The port number (3000 below) is also up to you. The QNAP already has a lot of ports open, so I just chose a number that wasn't already in use.

#### _runServer.js_ With HTTPS
```javascript
var fs = require('fs');
var vhost = require('vhost');
var express = require('express');
var https = require('https');
var privateKey  = fs.readFileSync('/etc/ssl/private/myhost.key', 'utf8');
var certificate = fs.readFileSync('/etc/ssl/certs/myhost.crt', 'utf8');
var credentials = {key: privateKey, cert: certificate};
var app = express();
app.use(vhost('mew.local', require('./index.js').app));
var httpsServer = https.createServer(credentials, app);
httpsServer.listen(3000);
```

#### _runServer.js_ With HTTP
```javascript
var vhost = require('vhost');
var express = require('express');
var http = require('http');
var app = express();
app.use(vhost('mew.local', require('./index.js').app));
var httpServer = http.createServer(app);
httpServer.listen(3000);
```

Next steps:
1. Edit the _/etc/hosts_ file on the QNAP to add the line `192.168.1.202 mew.local`, changing the IP address here to the IP address of the QNAP which is connected to your LAN.
2. Run `node runServer.js` and it should not return any errors.

**TODO:** Find a good way to persist these changes. I.e. get the server to run at startup, and to reinsert the mew.local address automatically since the _/etc/hosts/_ change does not survive a reboot.

Testing the API server on the QNAP is difficult since there is no Web browser installed. In the end I found that the following seems reliable.  If the relevant `wget` command below returns a "400 Bad Request" error, it means everything is fine (strange, but true). Any other error, particularly 404, means it is not working.

#### Testing with HTTPS
```
wget --no-check-certificate https://mew.local:3000/api.mew
```

#### Testing with HTTP
```
wget http://mew.local:3000/api.mew
```

Note that you can run the API server with debugging as follows to check that queries are reaching it. If it doesn't output anything when you try to interact with the local MEW site or run the above commands then the queries aren't reaching it.
```
DEBUG=express:* node runServer.js
```

## Installing the MEW Web pages
1. On the QNAP, in _Control Panel_ -> _Applications_ -> _Web Server_ -> _Virtual Host_ set up a vhost for mew.local. Choose either HTTP or HTTPS consistent with how you set things up above and assign a port. I'm using HTTPS on port 8081.
2. Download the MEW distribution, _dist-vxxx.zip_, from https://github.com/kvhnuke/etherwallet/releases/latest (TODO: work out if we can just copy/paste from the source distribution above).
3. Unpack this so that the _dist/_ directory becomes the directory you set up for the vhost in step 1. (Rename the directory if you like: mine's called _mew.local_ for obvious resons.)
4. Edit _js/etherwallet-master.js_ to set `ajaxReq.SERVERURL = "https://mew.local:3000/api.mew";` or `ajaxReq.SERVERURL = "http://mew.local:3000/api.mew";` depending on your HTTPS or HTTP choice.

That's it for the QNAP configuration.

## Client-side config
All that you need to do on the PC you'll be using to access the local MEW is to set up the hostname.  On Linux, edit the _/etc/hosts_ file. On Windows try _C:/Windows/System32/drivres/etc/hosts_. Add a line to this file as follows, where the IP address is that of the QNAP box, and the hostname is whatever you chose above.
```
192.168.1.202 mew.local
```

Now you should be good to go!

For use with the Ledger, the Chrome browser seems best. Otherwise Firefox also works fine.  Visit either `https://mew.local:8081/` or `http://mew.local:8081` depending on your set-up. For HTTPS the browser will complain about the certificates being self-signed, and not being for the correct domain, but you can proceed anyway and all will be well.

If you find that MEW can't display your account balances, it means something is broken somewhere. Double check all the steps. Make sure that the API server is running, look at the debug output to see if messages are reaching it.