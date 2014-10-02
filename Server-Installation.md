When it comes to installing into production or a QA environment, there are
naturally lots of options. This is one solution for what has worked for us.

This solution has the following features:

- The server is running Ubuntu Server 14.04 without a X-Server component.
- The server is located on the clinic premises on a local network, i.e. it
  does not have a pubic IP address.
- The web application is required to use SSL for all communications with web
  clients (laptops/desktops/tablets).
- The database is located on the server (though it could be on another server
  at the premises without issue naturally).
- The web application is not directly exposed to the network but instead
  listens on localhost only. Traffic with the clients is handled through a
  reverse proxy on the server.
- The server hosts an Nginx instance which serves as a reverse proxy for the
  web application.
- The application will run as a service.
- A domain name will be purchased for the server and a valid SSL certificate
  obtained for it. Though the server will not be publicly accessible, the
  non-self-signed SSL certificate will enable to browser clients to connect to
  the web application without issuing warnings as browsers do when connecting
  to self-signed certificates.
- The server will run a DNS service in order to provide name resolution to the
  clients on the local network for the domain name that the server uses. This
  will allow the SSL connection to work properly.
- The wireless router(s) will be configured to offer all DHCP clients the
  mercy server local IP address as the primary DNS server in order to insert
  the local IP address for the domain name instead of the public IP address
  (which may be parked, etc.).

### Prerequisites

The same as the basic installation above plus ...

- [Nginx](http://nginx.org/en/)
- Linux server
  - We are using Ubuntu Server 14.04
- iptables
  - [Uncomplicated Firewall](https://wiki.ubuntu.com/UncomplicatedFirewall) makes this easy.
- DnsMasq

### Installation and configuration

- See [[Installation|Installation]] for details because they all apply for
  server installation too.
- 



