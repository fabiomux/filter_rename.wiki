Logically filters are split into four different areas, depending on how the target to operate on is interpreted by the filter
itself:
- some of them consider a string just a list of words;
- others interact with only numbers or occurrences;
- it might be a collection of substrings created with a regular expression;
- last but not least a miscellanea group of filters that might have different use cases.

## Word filters

<dl>

<dt>--append-as-word-to TEXT,TARGET</dt>
<dd>Append the TEXT to TARGET as a word

    input: images/image 20191224081015.jpeg
    
    params:
      TEXT: summer
      TARGET: folder
     
    output: images summer/image 20191224081015.jpeg
</dd>

<dt>--append-word-from NTH,TARGET</dt>
<dd>Append the NTH word from TARGET to the current target

```
input: summer images/image 20191224081015.jpeg

params:
  NTH: 1
  TARGET: folder

output: summer images/image 20191224081015 summer.jpeg
```
</dd>

<dt>--append-word-to NTH,TARGET</dt>
<dd>Append the NTH word from the current target to the destination TARGET

```
input: summer/image 20191224081015.jpeg

params:
  NTH: 1
  TARGET: folder

output: summer image/image 20191224081015.jpeg
```
</dd>

<dt>--append-to-word NTH,TEXT</dt>
<dd>Append the given TEXT to the NTH word in the current target

```
input: summer/image 20191224081015.jpeg

params:
  NTH: 1
  TEXT: -outdoor

output: summer/image-outdoor 20191224081015.jpeg
```
</dd>

<dt>--capitalize</dt>
<dd>Capitalize each word in the current target

```
input: Summer/IMAGE AQUAPARK 20191224081015.jpeg

params:

output: Summer/Image Aquapark 20191224081015.jpeg
```
</dd>

<dt>--capitalize-word NTH</dt>
<dd>Capitalize the NTH word in the current target

```
input: summer/image aquapark 20191224081015.jpeg

params:
  NTH: 2

output: summer/image Aquapark 20191224081015.jpeg
```
</dd>

<dt>--copy-word NTH1,NTH2</dt>
<dd>Copy the NTH1 word to the NTH2 place

```
input: images/image aquapark summer 20191224081015.jpeg

params:
  NTH1: 1
  NTH2: 3

output: images/image aquapark image 20191224081015.jpeg
```
</dd>

<dt>--delete-word NTH</dt>
<dd>Remove the NTH word

```
input: images/image aquapark summer 20191224081015.jpeg

params:
  NTH: 1

output: images/aquapark image 20191224081015.jpeg
```

</dd>

<dt>--insert-after-word NTH,WORD</dt>
<dd>Insert the WORD after the NTH word

```
input: images/image aquapark 20191224081015.jpeg

params:
  NTH: 1
  WORD: summer

output: images/image aquapark summer 20191224081015.jpeg
```
</dd>

<dt>--insert-before-word NTH,WORD</dt>
<dd>Insert the WORD after the NTH word

```
input: images/summer 20191224081015.jpeg

params:
  NTH: 1
  WORD: aquapark

output: images/aquapark summer 20191224081015.jpeg
```
</dd>

<dt>--join-words NTH1,NTH2,NTH3</dt>
<dd>Join the words NTH1 and NTH2 and replace NTH3 with it

```
input: images/aquapark summer 20191224081015.jpeg

params:
  NTH1: 1
  NTH2: 2
  NTH3: 2

output: images/aquaparksummer 20191224081015.jpeg
```
</dd>

<dt>--lowercase</dt>
<dd>Lowercase each word

```
input: images/AQUAPARK SUMMER 20191224081015.jpeg

params:

output: images/aquapark summer 20191224081015.jpeg
```
</dd>

<dt>--lowercase-word NTH</dt>
<dd>Lowercase the NTH word

```
input: images/AQUAPARK SUMMER 20191224081015.jpeg

params:
  NTH: 2

output: images/AQUAPARK summer 20191224081015.jpeg
```
</dd>

<dt>--move-word NTH1,NTH2</dt>
<dd>Move the NTH1 word to the NTH2 place

```
input: images/image aquapark summer 20191224081015.jpeg

params:
  NTH1: 1
  NTH2: 3

output: images/aquapark image 20191224081015.jpeg
```
</dd>

<dt>--move-word-to NTH,TARGET</dt>
<dd>Move the NTH word to TARGET

```
input: images/image aquapark summer 20191224081015.jpeg
targets:
  tmp: 

params:
  NTH: 1
  TARGET: tmp

output: images/aquapark summer 20191224081015.jpeg
targets:
  tmp: image
```
</dd>

<dt>--prepend-to-word NTH,TEXT</dt>
<dd>Prepend the TEXT to the NTH word

```
input: images/aquapark summer 20191224081015.jpeg

params:
  NTH: 2
  TEXT: early-

output: images/aquapark early-summer 20191224081015.jpeg
```
</dd>

<dt>--prepend-word-from NTH,TARGET</dt>
<dd>Prepend the NTH word with the content of TARGET

```
input: images/aquapark summer 20191224081015.jpeg
targets:
  tmp: early

params:
  NTH: 2
  TARGET: tmp

output: images/early aquapark summer 20191224081015.jpeg
```
</dd>

<dt>--replace-word NTH,TEXT</dt>
<dd>Replace the NTH word with TEXT

```
input: images/image aquapark summer 20191224081015.jpeg
targets:
  tmp: early

params:
  NTH: 1
  TEXT: travel to

output: images/travel to aquapark summer 20191224081015.jpeg
```
</dd>

<dt>--split-word NTH,REGEX</dt>
<dd>Split the NTH word using a REGEX with capturing groups

```
input: images/image aquaparksummer 20191224081015.jpeg

params:
  NTH: 2
  REGEX: "(a.*k)(s.*)"

output: images/image aquapark summer 20191224081015.jpeg
```
</dd>

<dt>--swap-word NTH1,NTH2</dt>
<dd>Swap the NTH1 word with the NTH2

```
input: images/image aquapark summer 20191224081015.jpeg

params:
  NTH1: 1
  NTH2: 3

output: images/summer aquapark image 20191224081015.jpeg
```
</dd>

<dt>--uppercase</dt>
<dd>Uppercase each word

```
input: images/image aquapark summer 20191224081015.jpeg

params:

output: images/IMAGE AQUAPARK SUMMER 20191224081015.jpeg
```
</dd>

<dt>--uppercase-word NTH</dt>
<dd>Uppercase the NTH word

```
input: images/image aquaparksummer 20191224081015.jpeg

params:
  NTH: 2

output: images/image AQUAPARK summer 20191224081015.jpeg
```
</dd>

<dt>--wrap-words NTH,SEPARATOR1,SEPARATOR2</dt>
<dd>Wrap the NTH words with SEPARATOR1 and SEPARATOR2

```
input: images/image aquapark summer 20191224081015.jpeg

params:
  NTH: 3
  SEPARATOR1: (
  SEPARATOR2: )

output: images/image aquapark (summer) 20191224081015.jpeg
```
</dd>

</dl>

## Number filters

<dl>

<dt>--add-number NTH,NUM</dt>
<dd>Add NUM to the NTH number

```
input: images/aquapark summer 2022 #10.jpeg

params:
  NTH: 2
  NUM: 15

output: images/aquapark summer 2022 #25.jpeg
```
</dd>

<dt>--add-number-from NTH;TARGET</dt>
<dd>Add the number from TARGET to the NTH

```
input: images/aquapark summer 2022 #10.jpeg
targets
  tmp: 22

params:
  NTH: 2
  TARGET: tmp 

output: images/aquapark summer 2022 #32.jpeg
```
</dd>

<dt>--append-number-to NTH,TARGET</dt>
<dd>Append the NTH number to TARGET

```
input: images/aquapark summer 2022 #10.jpeg
targets
  tmp: 

params:
  NTH: 2
  TARGET: tmp

output: images/aquapark summer 2022 #10.jpeg
targets:
  tmp: 10
```
</dd>

<dt>--append-to-number NTH,TEXT</dt>
<dd>Append the TEXT to the NTH number

```
input: images/aquapark summer 2022 #10.jpeg

params:
  NTH: 1
  TEXT: -1

output: images/aquapark summer 2022 #10-1.jpeg
```
</dd>

<dt>--copy-number-to NTH,TARGET</dt>
<dd>Copy the NTH number to TARGET</dd>

<dt>--delete-number NTH</dt>
<dd>Remove the NTH number

```
input: images/aquapark summer 2022 #10.jpeg

params:
  NTH: 1

output: images/aquapark summer 2022 #.jpeg
```
</dd>

<dt>--format-number NTH,LENGTH</dt>
<dd>Format the NTH number adding leading zeroes to have LENGTH

```
input: images/aquapark summer 2022 #10.jpeg

params:
  NTH: 1
  LENGTH: 4

output: images/aquapark summer 2022 #0010.jpeg
```
</dd>

<dt>--move-number-to NTH,TARGET</dt>
<dd>Move the NTH number to TARGET</dd>

<dt>--multiply-number NTH,NUM</dt>
<dd>Multiply the NTH number with NUM</dd>

<dt>--prepend-to-number NTH,TEXT</dt>
<dd>Prepend the TEXT to the NTH number</dd>

<dt>--replace-number NTH,NUMBER</dt>
<dd>Replace the NTH number with NUMBER</dd>

<dt>--swap-number NTH1,NTH2</dt>
<dd>Swap the NTH1 number with the NTH2</dd>

</dl>

## Regexp filters

<dl>

<dt>--copy-to REGEX,TARGET</dt>
<dd>Copy the text selected by REGEX to TARGET or a numbered TARGET_n</dd>

<dt>--delete REGEX</dt>
<dd>Remove the text matching REGEX</dd>

<dt>--move-to REGEX,TARGET</dt>
<dd>Move the text selected by REGEX to TARGET or TARGET_n</dd>

<dt>--replace REGEX,REPLACE</dt>
<dd>Replace the text matching REGEX with REPLACE</dd>

<dt>--replace-from REGEX,TARGET</dt>
<dd>Replace the REGEX matching text with the TARGET content</dd>

<dt>--set-when REGEX,TEXT[,TARGET]</dt>
<dd>Set the current or given TARGET to TEXT when REGEX is matched</dd>

</dl>

## Occurrence filters

<dl>

<dt>--copy-occurrence-to NTH,REGEX,TARGET</dt>
<dd>Copy the NTH occurrence of REGEX to TARGET</dd>

<dt>--delete-occurrence NTH,REGEXP</dt>
<dd>Delete the NTH occurrence of REGEXP</dd>

<dt>--move-occurrence-to NTH,REGEX,TARGET</dt>
<dd>Move the NTH occurrence of REGEX to TARGET overwriting it</dd>

<dt>--replace-occurrence NTH,REGEXP,TEXT</dt>
<dd>Replace the NTH occurrence of REGEXP with TEXT</dd>

</dl>

## Miscellanea filters

<dl>

<dt>--macro MACRO1,[MACRO2,...]</dt>
<dd>Apply the MACRO</dd>

<dt>--append TEXT</dt>
<dd>Append the TEXT to the current target</dd>

<dt>--append-from TARGET</dt>
<dd>Append the text from TARGET</dd>

<dt>--append-to TEXT,TARGET</dt>
<dd>Append the TEXT to TARGET</dd>

<dt>--config PARAM:VALUE[,PARAMS2:VALUE2,...]</dt>
<dd>Set config PARAM to VALUE</dd>

<dt>--copy-from TARGET</dt>
<dd>Copy the text from TARGET</dd>

<dt>--left-justify N,CHAR</dt>
<dd>Add enough CHAR(s) to the right side to have a N-length string</dd>

<dt>--prepend TEXT</dt>
<dd>Prepend the current target with TEXT</dd>

<dt>--prepend-from TARGET</dt>
<dd>Prepend the current target with the text from TARGET</dd>

<dt>--replace-date FORMATSRC,FORMATDEST[,LANG]</dt>
<dd>Replace a date from FORMATSRC to FORMATDEST (placeholders: &lt;lt;m&gt;, &lt;lt;B&gt;, &lt;lt;b&gt;, &lt;lt;Y&gt;, &lt;lt;d&gt;)</dd>

<dt>--reverse</dt>
<dd>Reverse the string</dd>

<dt>--right-justify N,CHAR</dt>
<dd>Apply enough CHAR(s) to the left side to have a N-length string</dd>

<dt>--select name|ext|folder|...</dt>
<dd>Select the target where apply further transformations</dd>

<dt>--set TEXT[,TARGET]</dt>
<dd>Set the current or an optional TARGET with TEXT</dd>

<dt>--spacify CHAR1,CHAR2,...</dt>
<dd>Replace CHAR with a space</dd>

<dt>--squeeze CHAR</dt>
<dd>Squeeze consecutive CHARS in only one</dd>

<dt>--template TEMPLATE</dt>
<dd>Replace the <placeholders> in TEMPLATE with the relative targets</dd>

<dt>--translate-words GROUP,SUBGRPS,SUBGRPD</dt>
<dd>Replace words in GROUP from SUBGRPS to SUBGRPD</dd>

<dt>--trim</dt>
<dd>Remove trailing spaces</dd>

<dt>--wrap REGEX,SEPARATOR1,SEPARATOR2</dt>
<dd>Wrap the text matching REGEX with SEPARATOR1 and SEPARATOR2</dd>

</dl>
