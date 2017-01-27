# Running SkillDirectory Locally
**1)** Make sure Golang is installed, and your GOPATH is set 
(see https://golang.org/doc/install).

**2)** Install glide by running `brew install glide` (You'll need to have 
[Homebrew](http://brew.sh/) installed to do that).

**3)** Clone the repo onto your machine:
```
cd $GOPATH/src # MUST clone into this specific directory!
git clone https://github.com/maryvilledev/skilldirectory.git
```

**4)** Install/download the dependencies:
```
cd $GOPATH/src/skilldirectory
glide install
```

**5)** Run `./make` to start the server locally on port `8080` (see https://github.com/maryvilledev/skilldirectory/wiki/Make-File for more info on the `make` file).

**Note: Make sure you have the Cassandra database from [skilldirectoryinfra](https://github.com/maryvilledev/skilldirectoryinfra) running, and listening on port `9042`, or the API will not be able to do anything.**

If you haven't already, I suggest reading the [REST Requests](https://github.com/maryvilledev/skilldirectory/wiki/REST-Requests) page to learn how to interact with SkillDirectory once you've got it running.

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
