
NOTES
- Shells don't care where on or in the command line you do the file redirection. **The file redirection is done by the shell, then the redirection syntax is removed from the command line before the command is called**. The command actually being run doesn't see any part of the redirection syntax; the number of arguments is not affected. 

All of the following commands are equivalent
```sh
$ echo hi there mom > file
$ echo hi there > file mom
$ echo hi > there file mom
$ echo > hi there file mom
$ > echo hi there file mom
```

### Exercise 1

Q. Answer the following question

a. Explain this sequence of comman

```sh
$ mkdir empty # Creates empty directory
$ cd empty # change current directory to empty
$ cp a b # throws error because there is no 'a' file
cp: cannot stat 'a': No such file or directory
$ cp a b > a # read first point of NOTES
```