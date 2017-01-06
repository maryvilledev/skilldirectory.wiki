The SkillDirectory project uses a `make` file to run the tests, build the
project's executable, and set up the Docker containers to run it. The `make`
file is just a shell script named `make`, with no `.sh` extension - not to be
confused with a [Makefile](https://www.gnu.org/software/make/manual/make.html#Introduction)
for GNU Make. You probably won't have occassion to run `go build` directly, and
will usually just run the `make` file to test any code changes you make, as this
will build your code and run it in the Docker containers - saving you a lot of
manual effort.

## Running `make`
All you need to do to run the make file is:
```bash
cd $GOPATH/src/skilldirectory
./make
```

## Specifying Flags
The `make` file responds to a couple of different flags, listed below (more will
likely be added in the future). To use them, simply list them after `./make` - e.g.
```
./make --dropdata --nodebug
```

* `--dropdata` - This flag causes any running instances of the `cassandra_container`
docker image to be stopped with `docker stop`, and the `skill_directory_keyspace`
used by `cassandra_container` to be dropped and rebuilt. Use this flag if you
want to clean out Cassandra and remove all records you have created, or if you
have made changes to the database Schema by editing the  `cassandra/skill_directory_schema.cql`
file. **If you change the Schema and don't rebuild the keyspace, your changes will
not be put into effect.**
* `--nodebug` - This flag sets the logging level to `log.Info()`. The default
logging level is `log.Debug()`, so if you do not use this flag, then you will
see **all** output from the logger (Panic, Fatal, Error, Warn, Info & Debug).
This is usually what you want, but sometimes you may not want to see Debug
messages. If that is the case, using this flag will suppress the Debug-level
output from the logger, so you will only see Panic, Fatal, Error, Warn, and Info
level logs.
