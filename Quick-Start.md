# Table Of Content

1. [Installation](https://github.com/Mr-Un1k0d3r/ThunderShell/wiki/Quick-Start#1-installation)
2. Configuration
3. Starting The Server
4. Using ThunderShell
   * CLI
   * WEB GUI

## 1. Installation
ThunderShell will automatically download and install the needed packages upon the first initiation but if you are curious about what it install here is the list:
```
apt install redis-server 
apt install mono-mcs 
apt install python3-tabulate 
apt install python3-redis 
apt install python3-flask 
apt install python3-dev 
apt install python3-pip 
apt install python3-gevent 
python3 -m pip install flask-socketio
```

## 2. Configuration
First, the configuration file needs to be configured properly. Here is an example of a configuration file `default.json`:

```
{
    "aliases": {
        "myalias": ""
    },
    "callback-url": "http://192.168.0.1:8443/",
    "cli-sync-delay": 5,
    "gui-host": "192.168.0.1",
    "gui-port": 13337,
    "http-default-404": "default.html",
    "http-download-path": "cat.png",
    "http-host": "192.168.0.1",
    "http-port": 8443,
    "http-profile": "profile.json",
    "http-server": "Microsoft-IIS/7.5",
    "https-cert-path": "cert.pem",
    "https-enabled": "off",
    "max-output-timeout": 5,
    "redis-host": "localhost",
    "redis-port": 6379
}
```

The `server-password` and `encryption-key` are generated automatically after the first successful initiation.

### HTTPS Configuration

If `https-enabled` is `on`, `https-cert-path` must point to a PEM file with this structure:

```
-----BEGIN RSA PRIVATE KEY-----
... (private key in base64 encoding) ...
-----END RSA PRIVATE KEY-----
-----BEGIN CERTIFICATE-----
... (certificate in base64 PEM encoding) ...
-----END CERTIFICATE-----
```

## 3. Starting The Server

The server, including the web interface, are started from the CLI:

```
$ python3 ThunderShell.py default.json MrUn1k0d3r
```

`default.json` is the configuration file. `MrUn1k0d3r` is the username for the session. By default the HTTP daemon and Web GUI will be launched. It can also be started without the httpd daemon and the web ui using the following switch `-nohttpd` and `-nogui` .



