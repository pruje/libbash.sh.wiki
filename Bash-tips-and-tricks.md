**This page is currently writing. Come later to see improvements!**

# Introduction
Develop in BASH can really be a nightmare if you are not aware of some details about it.
Even if libbash.sh helps you a lot 😃, here are some tips and tricks you should know:

# Table of contents
* [Spaces and quotes](#spaces-quotes)
  * Quotes in paths
  * Quotes in arguments
  * Quotes in variables attribution
  * Quotes in parsing arguments
  * Quotes in arrays
  * Simple quotes or double quotes?

# Spaces and quotes
<a name="spaces-quotes"></a>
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
for ((i=0; ${#array[@]}-1; i++)) ; do
   echo ${array[i]}
done
```
You can see that `${#array[@]}` is the number of array items and so the last item is addressed to that number minus 1.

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