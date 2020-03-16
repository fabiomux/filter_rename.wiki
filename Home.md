# Welcome to the filter_rename wiki!
FilterRename is a bulk renaming tool, based on the concept of _filters_ as small operations
to perform over parts of the full filename logically organized in _targets_.

The main purpose was to create a CLI tool to rename files without missing any GUI file manager
and be able to manipulate a wide range of data that a filename can include with ease.

## Why _filters_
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

