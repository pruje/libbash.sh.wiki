**This page is currently writing. Come later to see improvements!**

# Introduction
Develop in BASH can really be a nightmare if you are not aware of some details about it.
Even if libbash.sh helps you a lot 😃, here are some tips and tricks you should know:

# Table of contents
* [Spaces and quotes](#spaces-quotes)
  * Quotes in paths
  * Quotes in arguments
  * Quotes in comparison statements
  * Quotes in variables attribution
  * Quotes in parsing arguments
  * Quotes in arrays
  * Quotes in commands
  * Simple quotes or double quotes?
* [Return codes](#return-codes)
  * The last command result
  * Function returns
  * return command VS exit command
* Arrays (coming soon...)
  * Syntax
* [Running commands](#running-commands)
  * Commands and spaces

<a name="spaces-quotes"></a>
# Spaces and quotes
You should ALWAYS put double quotes around your variables! Let's see why:

## Quotes in paths
If you make any operation on paths and files, put ALWAYS double quotes around them, or paths with spaces will fail to open. Example:
```bash
$ file="/path/file with spaces.txt"
$ cat $file
cat: /path/file does not exists!
cat: with does not exists!
cat: spaces.txt does not exists!
```
You should have done:
```bash
cat "$file"
```
## Quotes in arguments
Consider this example:
```bash
mycommand() {
    first=$1
    second=$2
    ...
}
arg1="argument with spaces"
arg2=1234
mycommand $arg1 $arg2
```
In this case, `$first` has `argument` and `$second` has `with`. To avoid this, call:
```bash
mycommand "$arg1" "$arg2"
```

## Quotes in comparison statements
Consider this example:
```bash
spaces="  "
if [ -z $spaces ] ; then ...
```
In this example, the `$spaces` variable will be considered empty. So you should put quotes in comparison statements:
```bash
if [ -z "$spaces" ] ; then ...
```
Consider another example:
```bash
$ var=""
$ if [ $var == hello ] ; then ...
bash: [: == : unary operator expected
```
If `$var` is empty, the if statement will fail with a bash crash (code 2) and will print and error on stderr.
With quotes, it will never crash, even if variable is empty:
```bash
$ if [ "$var" == hello ] ; then ...
```
Surprisingly, the `case` statement does not need quotes:
```bash
var="some text"
case $var in ...
```

## Quotes in variables attribution
Variable attribution is a rare case where you don't need quotes. The following example is correct:
```bash
var1="variable with spaces"
var2=$var1
```
But if you cant to concatenate with another string, don't miss the quotes:
```bash
var1="variable with spaces"
var2="$var1 and something else"
```

## Quotes in parsing arguments
Consider this example:
```bash
mycommand() {
    for arg in $* ; do
        echo $arg
    done
}
arg1="argument with spaces"
arg2=1234
mycommand "$arg1" "$arg2"
```
It will return:
```bash
argument
with
spaces
1234
```
To avoid that, you can parse arguments with the shift command:
```bash
mycommand() {
    while [ $# -gt 0 ] ; do
        echo $1
        shift
    done
}
```

## Quotes in arrays
Consider this example:
```bash
array=("hello world" "this is John")
for a in ${array[@]} ; do
   echo $a
done
```
This will return:
```bash
hello
world
this
is
John
```
To avoid that, you have to parse your array using ids:
```bash
for ((i=0; i < ${#array[@]}; i++)) ; do
   echo ${array[i]}
done
```
You can see that `${#array[@]}` is the number of array items and so the last item is addressed to that number minus 1.

## Quotes in commands
See chapter `Commands and spaces` in [Running commands](#running-commands) section.

## Simple quotes or double quotes?
You should prefer double quotes, but it depends what you want to do. While `var="some text"` and `var='some text'` does exactly the same, it will not work properly if you include variable names inside simple quotes:
```bash
$ var='some text'
# bad call
$ echo '$var with spaces'
$var with spaces
# good call
$ echo "$var with spaces"
some text with spaces
```

<a name="return-codes"></a>
# Return codes
## The last command result
The last command result code (0-255) may have some unexpected values regarding context:
```bash
mycommand               # $? = result of mycommand
var=$(mycommand)        # $? = result of mycommand
local var=$(mycommand)  # $? ALWAYS = 0 because local command is OK
```
```bash
if [ "$var" == "result" ] ; then
   echo OK
fi
# even if var="result", $? ALWAYS = 0 because the if syntax was OK
```
```bash
if [ "$(mycommand)" == "result" ] ; then
   echo OK
fi
# even if mycommand fails, $? ALWAYS = 0 because the if syntax was OK
```
```bash
if false ; then
   echo OK
fi
# even if the if statement will always be false, $? ALWAYS = 0 because the if syntax was OK
```

## Function returns
If you don't call the `return` command at the end of a function, the function will return the last command result (similar to `return $?`). See above for more details about last command results.

## return command VS exit command
- `return` without argument will return the last command result (similar to `return $?`)
- `exit` without argument will return code 0

# Arrays (coming soon...)
## Syntax

<a name="running-commands"></a>
# Running commands
Because of the spaces (again!), running commands can fail. See why below.

## Commands and spaces
Consider this example:
```bash
rsync_command="rsync -e 'ssh -p 2222' myserver:/path /path"
# execute command
$rsync_command
```
In this example, the command will fail, because the `-e` option has spaces inside it and bash execute it as:
```bash
rsync -e ssh -p 2222 myserver:/path /path
```
Every time you are running commands from variables, the only way to avoid spaces bugs is to use an array:
```bash
rsync_command=(rsync -e 'ssh -p 2222' myserver:/path /path)
# execute command; DO NOT FORGET THE QUOTES!
"${rsync_command[@]}"
```