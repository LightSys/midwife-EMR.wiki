### Basic installation

The minimal required in order to bring up the system (such as in a development environment or to test) is Nodejs and MySQL. Development and testing has been done using Ubuntu Linux. Your mileage may vary with Mac or Windows. Running Mercy within a Linux instance running in [VirtualBox](https://www.virtualbox.org/) is known to work well.

#### Prerequisites

- [Nodejs](http://nodejs.org/)
   - version 0.10.x
   - [nvm](https://github.com/creationix/nvm) is nice but not necessary.
- [MySQL](http://dev.mysql.com/) or [MariaDB](https://mariadb.org/)
   - Of course it might be easiest to install with the package management system of your OS.
- Git (or get the source as a zip file)

#### Install the application

- Get the source code

```
git clone https://github.com/kbsymanz/mercy-maternity.git
cd mercy-maternity
npm install
npm install -g grunt-cli
grunt
npm install -g bower
bower install
cp config/config.sample.js config/config.development.js
```

- Configure the application

The configuration file is in `<ApplicationRoot>`/config. The file is named config.NODE_ENV.js where NODE_ENV is the value of the NODE_ENV environmental variable. Examples:

```
NODE_ENV=development node ./cluster.js
```

will use config.development.js as the configuration file.

Edit the appropriate configuration file to insure that at least the following settings are appropriate for your environment. See [[Configuration|Configuration]] for more details.

**cfg.site.title**: the name of your site

**cfg.site.languagesMap**: eliminate what you don't need or leave it. Can add to it later.

**cfg.host.name**: what host will this run on.

**cfg.host.port**: what is the non-SSL port it will listen on (if only to redirect to the SSL port).

**cfg.host.tlsPort**: the SSL port.

**cfg.tls.key**: JS to read in the private server key, e.g. `fs.readFileSync('cert/serverKey.pem');`. Set to false to disable SSL entirely (not recommended for production).

**cfg.tls.cert**: JS to read in the server certificate, e.g. `fs.readFileSync('cert/serverCrtBundle.pem');`.

**cfg.database.db**: name of the database.

**cfg.database.host**: name of the server the database is located on, e.g.
`localhost`.

**cfg.database.port**: port the server is listening on, e.g. `3306`.

**cfg.database.dbUser**: username for the database.

**cfg.database.dbPass**: password for the database.

**cfg.cache.userTTL**: time in seconds users can remain logged in without
activity.

**cfg.session.secret**: set this to something unique to you.

**cfg.cookie.secret**: set this to something unique to you.


### Server Installation

When it comes to installing into production or a QA environment, there are naturally lots of options. This is the solution we use.

#### Prerequisites

The same as the basic installation above plus ...

- [Nginx](http://nginx.org/en/)
- Linux server


