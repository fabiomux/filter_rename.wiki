# Welcome to the filter_rename wiki!
FilterRename is a bulk renaming tool, based on the concept of _filters_ as small operations
to perform over parts of the full filename logically organized in _targets_.

The main purpose was to create a CLI tool to rename files without missing any GUI file manager
and be able to manipulate a wide range of data that a filename can include with ease.

## What filters are
The idea came from photographic applications, where applying a bunch of mini operations
in cascade, we adapt or adjust the original file step by step to create the final result.

As we need to rotate, crop, adjust the color curve of our RAW file, we might want to move
words, delete them, replace a certain string, apply a counter and increase it...

Many of these small operations are available and for those thinking that a set of these
operations might be good candidates to create a new filter, _macros_ are there for that.

### Filters in action
There are three groups of filters:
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
Targets help to better handle the filename string, but in other formats like mp3, pdf, and jpeg we can
take advantage of their tags in read/write mode and consider them as targets too.

For each file we can get the list of targets available using the command *--targets*, switch to them with
the filter *--select* and overwrite its content with several other filters.

