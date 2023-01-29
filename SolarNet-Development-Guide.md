# SolarNet Development Guide

This guide explains how to setup a development environment for contributing to or modifying the
SolarNet application code. If you haven't already read the general [Build Guide](Build-Guide) then
quickly go read that, especially the [SolarNet section](Build-Guide#building-solarnet) which
explains how to get the SolarNet code and database setup scripts.

> :warning: **Note** the [Developer VM](Developer-VM) guide provides a more streamlined way to get
> a SolarNetwork development environment set up, using a pre-configured virtual machine. This guide
> is useful if you would like to use Eclipse on your native development machine, instead of relying
> on a virtual machine.

The SolarNet project consists of a set of applications:

 * **SolarIn** - for collecting data from nodes, and providing instructions to them
 * **SolarJobs** - for running batch jobs like data export and data aggregation and maintenance
 * **SolarQuery** - provides the API for querying collected node data
 * **SolarUser** - provides a web UI and API for managing SolarNet user accounts

When all applications are deployed they form a complete SolarNet platform. Although Eclipse is not
actually required, the remainder of this guide will describe setting up Eclipse for viewing and
running the code for development purposes.

## Database requirements

SolarNet requires a [PostgreSQL](http://www.postgresql.org/) database, version 12, and some specific
extensions. Please note that newer versions of Postgres may work, but have not been tested.

On macOS, Postgres can be installed via Homebrew (`brew install postgresql@12`) or
[Postgres.app](https://postgresapp.com/) is very convenient.

The following extensions are required:

 * citext
 * pgcrypto
 * uuid-ossp
 * [timescaledb](https://docs.timescale.com/install/latest/self-hosted/)
 * [aggs_for_vecs](https://github.com/pjungwir/aggs_for_vecs)

The `citext`, `pgcrypto`, and `uuid-ossp` are standard Postgres "contrib" extensions that can often
be installed from a `-contrib` package, or might already just come with your Postgres distribution.

### Timescale extension

See the [Timescale](https://docs.timescale.com/install/latest/self-hosted/) docs for information on
installing that. On macOS if you are using [Postgres.app](https://postgresapp.com/) then you can
build Timescale from source lke this:

```sh
# install cmake and openssl from Homebrew
brew install cmake openssl

# clone Timescale Git repo
git clone https://github.com/timescale/timescaledb.git

# checkout version tag
cd timescaledb
git checkout 2.5.1     # or some other release

# perform build with Postgres.app psql on path and Homebrew OpenSSL
export PATH=/Applications/Postgres.app/Contents/Versions/12/bin:$PATH
OPENSSL_ROOT_DIR=/usr/local/opt/openssl ./bootstrap -DREGRESS_CHECKS=OFF
cd build && make
make install
```

Be sure to update `postgresql.conf` to include `timescaledb` in the `shared_preload_libraries`
setting:

```
shared_preload_libraries = 'timescaledb'
```

See the [Timescale docs](https://docs.timescale.com/install/latest/self-hosted/installation-source/#configuring-postgresql-after-installing-from-source)
for more information.

### aggs_for_vecs extension

See the [aggs_for_vecs](https://github.com/pjungwir/aggs_for_vecs) docs for information on
installing that (you will need a working compiler installed). On macOS if you are using
[Postgres.app](https://postgresapp.com/) then a command like this would be used:

```sh
cd aggs_for_vecs
make clean install PG_CONFIG=/Applications/Postgres.app/Contents/Versions/12/bin/pg_config
```

If Postgres is running on a non-standard port then you can add `PGPORT=x` to the end of that.

### Restart Postgres after installing extensions

Do not forget to restart Postgres after installing any extensions!

## Database setup

Once Postgres and the required extensions are installed and Postgres is running, the
`solarnetwork-central/solarnet-db-setup/postgres/bin/setup-db.sh` script can be used to create
(or recreate) the SolarNetwork database tables. For example to create a database user `solarnet`
and a database owned by that user named `solarnetwork`:

```sh
cd solarnetwork-central/solarnet-db-setup/postgres
./bin/setup-db.sh -mrv -u solarnet -d solarnetwork
```

To create a unit test user named `solartest` and a database owned by that user named
`solarnetwork_unittest`:

```
cd solarnetwork-central/solarnet-db-setup/postgres
./bin/setup-db.sh -mrv -u solartest -d solarnetwork_unittest
```

> :warning: **Note** that the `-m` argument creates the given database user. If you already have
> created the database user, you can omit the `-m` argument.


## Application settings

The SolarNet applications have default settings configured in their respective
`src/main/resources/application.yml` files. For example the SolarIn settings are in the
`solarnetwork-central/solarnet/solarin/src/main/resources/application.yml`.

By default the applications are configured in "unit test" mode. For example, the default database
connection settings use a database user `solartest` and a database named `solarnetwork_unittest`.
You won't want to use those settings to run the applications, however. For that, the SolarNet
applications make use of _profiles_ and specifically a profile named `development`. To tweak the
settings to match your development environment, you can create a `application-development.yml` file
in each application's project directory. In those files you can copy/paste settings from the
`application.yml` file and modify them to whatever you need.

```
solarnetwork-central/solarnet/solarin/
├── README.md
├── application-development.yml            # local SolarIn configuration
├── build/
├── build.gradle
├── docs/
└── src/
solarnetwork-central/solarnet/solarjobs/
├── README.md
├── application-development.yml            # local SolarJobs configuration
├── build.gradle
├── docs/
└── src/
solarnetwork-central/solarnet/solarquery/
├── README.md
├── application-development.yml            # local SolarQuery configuration
├── build.gradle
└── src/
solarnetwork-central/solarnet/solaruser/
├── README.md
├── application-development.yml            # local SolarUser configuration
├── build.gradle
└─ src/
```

The most common settings you will need to configure are the database connection and logging
settings.For example, if you wanted to tweak the logging levels in SolarIn, in the
`solarnetwork-central/solarnet/solarin/application-development.yml` file you could have:

```yml
logging:
  level:
    net.solarnetwork.central: "DEBUG"
    net.solarnetwork.mqtt: "TRACE"
    net.solarnetwork.central.in.web.BulkJsonDataCollector: "TRACE"
```

If you wanted to tweak the database connection because you have Postgres on a non-standard port, or
running on a remote machine, you could add:

```
app:
  datasource:
    url: "jdbc:postgresql://localhost:5412/solarnetwork"
```

## Running or debugging SolarNet applications in Eclipse

The SolarNet applications are all normal Java applications that can be launched in Eclipse using the
**Java Application** type. View the launch configurations by going to **Run > Run Configurations...**
in Eclipse. For example here is the SolarIn launch configuration:

![Screen shot of Eclipse SolarNet application launch configurations](images/eclipse/eclipse-launch-solarinapp.png)

### Import launch configurations

The [solarnetwork-dev][solarnetwork-dev] repository has [launch configurations][app-launch-configs]
that you can import into Eclipse. Download the **Solar*App.launch** files and then in Eclipse go to
**Import > Run/Debug > Launch Configurations** and you will be able to select those files and import
them.

### Launching applications

Once you have the launch configurations set up, you can run them by go to
**Run > Run Configurations...** and selecting the application you want to launch and then click
the **Run** button.

You can use the Eclipse debugger by instead going to **Run > Debug Configurations...** and selecting
the application you want to debug and then click the **Debug** button. You can then set break points
in any source file to step through the code in the debugger.

Here is a screen shot of debugging the SolarQuery app in Eclipse:

![Screen shot of debugging SolarQuery in Eclipse](images/eclipse/eclipse-debug-solarqueryapp.png)

[1]: http://www.eclipse.org/
[2]: Eclipse-Setup-Guide
[app-launch-configs]: https://github.com/SolarNetwork/solarnetwork-dev/tree/master/eclipse
[solarnetwork-dev]: https://github.com/SolarNetwork/solarnetwork-dev/
