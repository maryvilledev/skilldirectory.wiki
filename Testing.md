Go provides it's own unit testing library. See <https://golang.org/pkg/testing/>

The [test](https://github.com/maryvilledev/skilldirectory/blob/master/test) script can be used to quickly test the repository. It provides correctness and coverage testing. It has the following options:
* `-a|--all`: Test all modules in the directory
* `-m|--module`: Add a specific module the the directory. This flag may be used many times.
* `-w|--whitelist`: All modules added after this will not be subjected to coverage testing.
* `-t|--threshold`: Set the threshold for coverage testing. Default is 80 if unset.