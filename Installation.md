### Basic installation

The minimal required in order to bring up the system (such as in a development environment or to test) is Nodejs and MySQL. Development and testing has been done using Ubuntu Linux. Your mileage may vary with Mac or Windows. Running Mercy within a Linux instance running in [VirtualBox](https://www.virtualbox.org/) is known to work well.

#### Prerequisites

- [Nodejs](http://nodejs.org/)
   - version 0.10.x
   - [nvm](https://github.com/creationix/nvm) is nice but not necessary.
- [MySQL](http://dev.mysql.com/) or [MariaDB](https://mariadb.org/)
   - Of course it might be easiest to install with the package management system of your OS.
- Git (or get the source as a zip file)

#### Nodejs

- Get the source code

```
git clone https://github.com/kbsymanz/mercy-maternity.git
cd mercy-maternity
npm install
```

### Server Installation

When it comes to installing into production or a QA environment, there are naturally lots of options. This is the solution we use.

#### Prerequisites

The same as the basic installation above plus ...

- [Nginx](http://nginx.org/en/)
- Linux server


