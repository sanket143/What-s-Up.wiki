
NOTES
- Shells don't care where on or in the command line you do the file redirection. **The file redirection is done by the shell, then the redirection syntax is removed from the command line before the command is called**. The command actually being run doesn't see any part of the redirection syntax; the number of arguments is not affected. 

All of the following commands are equivalent
```sh
$ echo hi there mom > file
$ echo hi there > file mom
$ echo hi > file there mom
$ echo > file hi there mom
$ > file echo hi there mom
```

### Exercise 1

Q. Answer the following question

a. Explain this sequence of commands

```sh
$ mkdir empty # Creates empty directory
$ cd empty # change current directory to empty
$ cp a b # throws error because there is no 'a' file
cp: cannot stat 'a': No such file or directory
$ cp a b > a # read first point of NOTES
```

b. Explain this sequence of commands

```sh
$ date # shows date of course
Fri Apr 19 02:06:35 IST 2019
$ date > a # redirect stdout of date to file 'a'
$ cp a b # copies content of 'a' to file 'b'
$ cat b # outputs `date`
Fri Apr 19 02:06:35 IST 2019
$ cp a b > a
$ cat b # b is empty because in previous command because of '>' file 'a' is emptied and content of 'a' is redirected into file 'b'
```

c. Explain this sequence of commands

```sh
$ rm # requires second argument
rm: missing operand
$ touch file
$ rm > file # requires second argument a file to be removed `read NOTES[1]`
$ rm nosuchfile # 🤦🏻‍♂️
rm: cannot remove `nosuchfile': No such file or directory 
$ rm nosuchfile > nosuchfile # read NOTES[1]
```

### Redirecting ``stdout`` and ``stderr``

``stdout``: Normal Output
``stderr``: Error and warning messages

```bash
$ ls /etc/passwd nosuchfile > out 2> errors # could also use '1>' for stdout instead of just '>'
$ cat out
/etc/passwd
$ cat errors
ls: cannot access 'nosuchfile': No such file or directory
$ ls /etc/passwd nosuchfile > out 2>&1 # sends stderr where stdout is going    --(1)
$ cat out # Compare with next `out`
ls: cannot access 'nosuchfile': No such file or directory
/etc/passwd
$ ls /etc/passwd nosuchfile 2> out 1>&2 # sends stdout where stderr is going   -(2)
$ cat out # Note the output
ls: cannot access 'nosuchfile': No such file or directory
/etc/passwd
```

``stderr`` gets flushed before ``stdout`` always in shell
[read more](http://mywiki.wooledge.org/BashFAQ/055)

### Redirection of ``stdin``

Descriptor for ``stdin`` in '0' as for ``stdout`` and ``stderr`` is '1' and '2' respectively.

```sh
$ echo "Hello World" > file
$ cat file # stdouts the file content
Hello World
$ cat < file # gives content of the file as stdin to cat
Hello World
$ cat 0< file # '0' for stdin
Hello World
```

This will sort everything out
```cpp
// main.cpp
#include <iostream>

using namespace std;

int main(){
    string str;
    cin >> str;
    cout << str;
    return 0; 
}
```
```sh
$ g++ main.cpp
$ ./a.out < file # will take input from file 'file'
Hello
```

### Pipes

One example is enough for this
```sh
$ cat file | ./a.out
Hello
```
output of first command fed to next command as ``stdin``. That's it

[more about redirection](https://wiki.bash-hackers.org/howto/redirection_tutorial)
### Exercise 2

a. Create a command line that displays only lines 6-10 of the password file.
```sh
$ head /etc/passwd -n 10 | tail -n 5
```

b. Create a command line that displays only the second-last line of the password file. 
```sh
$ tail /etc/passwd -n 2 | head -n 1
```

c. Create a command line that lists the five largest files in current directory.
```sh
$ ls -S | head -n 5 # OR
$ ls -s1 | sort | head -n 5 # OR
$ ls -sh1 | sort | head -n 5
```

[sort](https://linux.die.net/man/1/sort) |
[head](https://linux.die.net/man/1/head) |
[tail](https://linux.die.net/man/1/tail) |
[ls](https://linux.die.net/man/1/ls) |
[chmod](https://linux.die.net/man/1/chmod)

### Exercise 3

```bash
#!/bin/bash
# getsize.sh
# TODO: Find a way to do this using cut, ls and wc :man_shrugging: 

if [ $# -eq 0 ]; then
    
    echo "ERROR: Require file";
else
    stat --printf="%s" "./$1";
    printf "\n";
fi
```
:man_shrugging: