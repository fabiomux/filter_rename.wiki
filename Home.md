# Welcome to the filter_rename wiki!
FilterRename is a bulk renaming tool, based on the concept of _filters_ as small operations
to perform over sections of the full filename logically organized in _targets_.

The main purpose was to create a CLI tool to rename files without missing any GUI application
and be able to manipulate a wide range of data smoothly.

## What filters are
The idea came from photographic applications which make use of filters as mini operations
in cascade to achieve the final result.

As we need to rotate, crop, adjust the color curve of our RAW file, we might want to move
words, delete them, replace a certain string, apply a counter, and increase it...

Many of these small operations are available and can be collected into groups called _macros_.

### Filters in action
There are three kinds of filters:
1. *Regular expression* oriented: they allow to manipulate the selected target with the help
   of regular expressions to grab the wanted portion and supporting also the capturing groups;
2. *Words* oriented: the string is considered a list of words separated by a configurable char 
   (space ` ` is the default) and we can refer to them with their 1-based index;
3. *Numbers* oriented: Only the numbers are evaluated and can refer to each one by their position
   in the string.

For better explain having these files:
    image_20191224081015.jpg
    image_20191224081507.jpg
    image_20191225081803.jpg
    image_20191225082101.jpg

we can exec:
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

To obtain:
    Christmas Vacations 2019-12-24 #01.jpg
    Christmas Vacations 2019-12-24 #02.jpg
    Christmas Vacations 2019-12-25 #03.jpg
    Christmas Vacations 2019-12-25 #04.jpg

## The role of targets
Targets help to better handle the filename string, but in other formats like _mp3_, _pdf_, and _jpeg_ we can
take advantage of their tags in read or write mode (mp3 only) and consider them as targets too.

For each file we can get the list of targets available using the command *--targets*, switch to them with
the filter *--select* and overwrite its content with several other filters.

