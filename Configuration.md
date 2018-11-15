## Default configuration

The **~/.tracy** folder in your home directory contains files used to store information about `tracy`. One of the files is the **tracy.json** file. This file contains the configuration options for `tracy`.

The following is a list of the available parameters in the config file:

* **tracers** - This is a list of the type of tracers that will be used in the plugin. 
* **tracer-server** - The host:port tracy will be listening on.
* **server-whitelist** - This whitelist is used to block the proxy from looking at these host:port combination. This is used right now to prevent recursion, but could be used to prevent particular sites from not using the proxy.
* **auto-launch** - This tells `tracy` if you want to auto launch the browser when you start the program. It is a boolean value of 'true' or 'false'. 
* **public-key-loc** - The location of the public key used by the proxy
* **private-key-loc** - The location of the private key used by the proxy

*Note:* The public and private key are really powerful as they all you to man-in-the-middle (MiTM) anything that trusts these certificates. If you are using this certificate on your host's certificate store be careful as anyone that gets the private key can MiTM your traffic. As a precaution, we often use a browser that is dedicated to testing only. For example, Firefox has its own key store so if you use it as your test browser, it will not affect the security of your whole system. If you do think your key has been compromised remove it from your systems certificate store.  

Here is the default contents of the config file:

~~~json{
  "tracers": {
    "zzPLAINzz": "[[ID]]",
    "zzXSSzz": "\\\"'<[[ID]]>",
    "GEN-XSS": "\\\"'<[[ID]]>",
    "GEN-PLAIN": "[[ID]]"
  },
  "server-whitelist": ["tracy:80", "127.0.0.1:3000"],
  "tracer-server": "127.0.0.1:7777",
  "external-hostname": "",
  "auto-launch": "false",
  "public-key-loc": "",
  "private-key-loc": "",
  "version": "0.5"
}
~~~