
Server options are used for all kind twino servers Web Server, MVC Web Server and WebSocket server. Server options should be set to their last values before server starts. After server started, changed will not be applied.

You can set options programmatically or from a json file. If you don't specify any server options, twino server will search "server.json" file in application folder. if not found will search "twino.json" file in same folder.

Let's look at how options JSON file seems

    {
      "PingInterval": 60000,
      "HttpConnectionTimeMax": 120,
      "MaximumRequestLength": 2097152,
      "MaximumUriLength": 1024,
      "MaximumHeaderLength": 4096,
      "MaximumPendingConnections": 512,
      "RequestTimeout": 60000,
      "ContentEncoding": "gzip,br,deflate",
      "Hosts": [
        {
          "Port": 80
        },
        {
          "Port": 443,
          "SslEnabled": true,
          "SslCertificate": "demo.pfx",
          "CertificateKey": null,
          "BypassSslValidation": true,
          "SslProtocol": "Tls12",
          "Hostnames": "example.com"
        }
      ]
    }

**PingInterval:** Ping Interval in milliseconds to active websocket connections. Default is 60 second.

**HttpConnectionTimeMax:** Maximum keep alive time in seconds for HTTP Requests. In this duration, server does not close the connection and waits for next HTTP requests. If you want to disable this feature, set value 0.

**MaximumRequestLength:** After each TCP Client is accepted, the first data (this is the first HTTP Request) length. Default is 1024KB.

**MaximumUriLength:** Maximum URL size for Request. Default is 750 bytes.

**MaximumHeaderLength:** Maximum bytes for Request Header. Default is 8KB

**MaximumPendingConnections:** For TcpListener objects, maximum pending connections waiting for being accepted by the server. If a client behind the maximum pending connections, it will be rejected immediately. Default is 0 (means disabled) For example, kestrel uses 512 as default.

**RequestTimeout:** HTTP Request timeout in milliseconds. Default is 30000 (30 secs)

**ContentEncoding:** Preferred content encoding method. brotli, gzip and deflate are supported.

**Hosts:** Host, port listening and SSL options. There can be multiple host options for each port.

### Hosts Options

**Port:** Listening port

**SslEnabled:** If true, connection will be encrypted with SSL certificate. Default is false.

**SslCertificate:** If SSL is enabled, certificate filename.

**CertificateKey:** If SSL certificate has a password, the password. otherwise null. Default is none.

**BypassSslValidation:** True, if you want to bypass SSL verification errors from client and accept all client certificates. Default is false

**SslProtocol:** Preferred SSL protocol. ssl3, tls and tls12 are supported.

**Hostnames:** Accepted hostnames. null for accepting all connections for all domain names. The type is strin array and you can set multiple hosts.