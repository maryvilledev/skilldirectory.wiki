# Running SkillDirectory Locally
Make sure Golang is installed, and your GOPATH is set 
(see https://golang.org/doc/install).

Install glide by running `brew install glide` (You'll need to have 
[Homebrew](http://brew.sh/) installed to do that).

Install Docker (see https://docs.docker.com/docker-for-mac/)

Clone the repo onto your machine:
```
cd $GOPATH/src # MUST clone into this specific directory!
git clone https://github.com/maryvilledev/skilldirectory.git
```
Install/download the dependencies:
```
cd $GOPATH/src/skilldirectory
glide install
```
Run `./make` to start the server locally on port 8080 (see https://github.com/maryvilledev/skilldirectory/wiki/Make-File for more info on the `make` file).

If you haven't already, I suggest reading the [REST Requests](https://github.com/maryvilledev/skilldirectory/wiki/REST-Requests) page to learn how to interact with SkillDirectory once you've got it running.

### Troubleshooting
If you have trouble getting the `make` file to run (especially after a fresh install), then try restarting your machine and running the following commands:
```bash
cd $GOPATH/skilldirectory
docker rmi -f $(docker images)
docker-compose down
docker-compose rm
docker-compose build --force-rm --no-cache --pull
docker-compose up --force-recreate
Ctrl+C # To stop the "cassandra_container" process
./make # Should work after running above commands
```

# Contributing to the Codebase
All additions to the SkillDirectory codebase must be done by creating a new
branch that "fixes" an issue, e.g. `git branch issue50`. You can name the branch
whatever you want, but it is useful to incorporate the issue number into it
somehow. Also make sure to always **branch off of master**.

After creating a branch locally and adding your code, you'll need to make sure 
it is up-to-date with master:
```
git checkout master
git pull
git checkout issue50
git merge master
```
then, push it to the main repo: `git push origin issue50`. Finally, create a 
Pull Request to merge your branch into master.

# Adding a New Dependency
To add a new dependency:

1. Add the url to the list of imports in a file.
2. Run `glide config-wizard` to pull dependencies into `glide.yaml` & `glide.lock`.
3. Run `glide install` to add the code to the `/vendor` directory.

# [Start Writing Go!](https://memegenerator.net/instance/59721126)
You should now be ready to start tackling some issues/stories for the
SkillDirectory project. Check out the [Waffle board](https://waffle.io/maryvilledev/skilldirectory), 
or the [Issues](https://github.com/maryvilledev/skilldirectory/issues) page, and choose
one to start on. :thumbsup:
