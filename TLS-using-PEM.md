All configurable files are placed within the ```config``` directory. If you want Wrapperr to utilize HTTPS instead of HTTP, place your certificate files there. 

- Create your certificate file, name it ```cert.pem```, place it in the directory.
- Create your certificate private key file, name it ```key.pem```, place it in the directory.
- Restart Wrapperr and notice it says it started using HTTPS.

Here is how to create your PEM certificate files using OpenSSL:

```
$ openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes
```
