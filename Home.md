# Welcome to the filter_rename wiki!

FilterRename is a bulk renaming tool, based on the concept of _filters_ as small operations
to perform over a selected section of the filename or its metadata, these sections are called
_targets_.

The main purpose is to create a command line tool to rename files without missing any similar
application offering a graphical interface which usually is way more comfortable to use to
rename files but not enough to be run in a shell.

## What filters are

The idea came from photographic applications which make use of filters as mini operations
applied one by one to achieve the final result.

As we need to rotate, crop, adjust the color curve of our image file or in a portion of it,
we might want to move words, delete them, replace a certain string, apply a counter and
increase it, and so on...

Appending more of these small operations in a single command call we are able to completely
transform the filename, not less not more than we would do manually for each file.

Once we get a satisfying setup we can collect them into groups called _macros_, which exist
in the local configuration file, some of them are already defined in the global config file
to be used as example.

### Filters in action

There are three basic filters, and the difference is in the way they accept the first parameter
which is used to *filter* the portion of text that will be altered by the function behind the filter
itself and, when requested, by the second argument provided:

*Regular expression*
: the first parameter is considered a regular expression as intended by the Ruby interpreter, where
  needed also capturing groups are supported.
  
*Word*
: the full string is considered a list of words separated by a configurable char (default is space ` `)
  and 1-based indexed. A word might contain also a single dash character separated by space by the other
  words.

*Number*
: consecutive digits form numbers which are 1-based indexed depending on their position in the string.
  Remember that only numbers are considered in that index, so in a string of `5` words where the last
  is a number, the position of that number is still `1`.

The *word* and *number* indexes allow also:
- intervals (using a couple of dots `..` as separator)
- list of items (using a colon `:` as separator)
- negative indexes starting from the end to start (`-1`, `-2`, `-3`, ...)

Beside them there are filters which act with a different logic, here some examples:
- *prepend <TEXT>* which prepends the *TEXT* to the current target;
- *prepend-from <TARGET>* which is a shortcut for "template <TARGET><CURRENT-TARGET>";
- *template <STRING>* which overwrite completely the current target with *STRING* replacing the placeholders,
   delmited by `<` and `>` with their respective targets;
- *select <TARGET>* makes one of the available target the current target where apply the next filters;
- *set <TEXT>,[<TARGET>]* fills the current or the optional TARGET with TEXT;
- *spacify <CHAR>* replace the CHAR with a space
- *trim* removes trailing spaces.

## The role of targets

Splitting the filename in targets helps to better handle the logical parts to rename, and at the same
time to easier recall themselves inside a *template* filter string.

Files with a particular format, like _mp3_, _pdf_, and _jpeg_, introduces more targets due to their metadata.
Some of these metadata can also be overwrite (id3 tags in the *mp3* files) other can only be used in readonly
mode, embedding their value within a template string, surrounding their name with the angular braces `<` and `>`.

For each file we can get the list of targets available using the *--targets* command, and directly work upon
them using the *--select* filter followed by other filters.

## A small example

To give an idea about the whole process, let's consider these files:
- image_20191224081015.jpg
- image_20191224081507.jpg
- image_20191225081803.jpg
- image_20191225082101.jpg

executing the following command:
```
$ filter_rename image*.jpg --delete "\d{6}$" \
                           --replace-date "<Y><m><d>,<Y>-<m>-<d>" \
                           --spacify "_" \
                           --delete-word 1 \
                           --prepend "Christmas Vacations " \
                           --template "<name> #<count>" \
                           --format-number -1,2 \
                           --apply
```

We obtain:
- Christmas Vacations 2019-12-24 #01.jpg
- Christmas Vacations 2019-12-24 #02.jpg
- Christmas Vacations 2019-12-25 #03.jpg
- Christmas Vacations 2019-12-25 #04.jpg

What the list of filters did is explained here below:
1. delete the last 6 digits
2. replace the date in the format *yearmonthday* as *year-month-day*
3. transform the underscore `_` in space ` `
4. delete the first word
5. prepend the current target string with "Christmas Vactions "
6. rewrite the current target using the template "<name> #<count>"
   (the placeholders will be replaced by their respective values)
7. format the last number as two digits number, prepending as much zeroes
   as needed.

Here below how the filename `image_20191224081015.jpg` evolved with every step:
1. image_20191224.jpg
2. image_2019-12-24.jpg
3. image 2019-12-24.jpg
4. 2019-12-24.jpg
5. Christmas Vacations 2019-12-24.jpg
6. Christmas Vacations 2019-12-24 #1.jpg
7. Christmas Vacations 2019-12-24 #01.jpg



