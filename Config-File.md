The **.tracy** folder in your home directory contains files used to store information about tracy. One of the files is the **tracy.json** file. This file contains the configuration options for the tracy tool.

The following is a list of the available parameters in the config file:

* tracers - This is a list of the type of tracers that will be used in the plugin. 
* default-tracer - This is the default tracer that will be used in autofill.
* tracer-server - The port that the API server will be listening on.
* proxy-server - The port that the proxy server will be listing on.
* auto-fill - Currently does nothing but should autofill in the default tag into all input fields in future
* server-whitelist - This whitelist is used to block the proxy from looking at these host. this is used right now to prevent recursion.
* auto-launch - This tells tracy if you want to auto launch the browser when you start the program. There is three options default(this will launch in the default browser), off(This will make this a no-op), and if you put anything else here it will run it as a command on launch.. be careful with this option and don't do something silly. 
* public-key-loc - The location of the public key used by the proxy
* private-key-loc - The location of the private key used by the proxy

Note: The public and private key are really powerful as they all you to MITM anything that has the certificate imported into it. If your using this certificate on your host's certificate store be careful as anyone that gets a hold of the private key can MITM your traffic. As a precaution we often use a browser that is dedicated to testing only, for example Firefox has its own key store so if you use it as your test browser it will not effect the security of your whole system. If you do think your key has been compromised remove it from your systems certificate store.  


Here is the default contents of the config file:

`
{
  "tracers": {
    "zzPLAINzz": "[[ID]]",
    "zzXSSzz": "\\\"'<[[ID]]>",
    "GEN-XSS": "\\\"'<[[ID]]>",
    "GEN-PLAIN": "[[ID]]"
   },
  "default-tracer": "zzPLAINzz",
  "server-whitelist": [
    "localhost:8081",
    "127.0.0.1:8081",
    "localhost:3000",
    "127.0.0.1:3000",
    "127.0.0.1:6001",
    "localhost:6001"
  ],
  "tracer-server": "127.0.0.1:8081",
  "proxy-server": "127.0.0.1:7777",
  "auto-fill": false,
  "auto-launch": "default",
  "public-key-loc": "C:\\Users\\StandardUser\\.tracy\\cert.pem",
  "private-key-loc": "C:\\Users\\StandardUser\\.tracy\\key.pem",
  "version": "0.1"
}
`