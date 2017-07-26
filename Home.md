# Proposed Method

Composition: Number of dactyls and spondees in each line 

Arrangement: Specific placement of each dactyl and spondee 

Out of the six feet of a line of hexameter, five of them can either be a dactyl or spondee; this variation creates the difficulty in scanning a line. To determine how many different possible lines can exist, each different ‘composition’ must be analyzed. There are 6 different compositions, ranging from 5 dactyls to 5 spondees and everything in-between. The permutations in Table 1 account for the fact that two spondees or dactyls next to each other produce an identical arrangement. 

**Table 1**

|5 Dactyls |  4D 3S |    3D 2S   |    2D 3S   |  1D 4S | 5 Spondees |  
|----------|--------|------------|------------|--------|------------| 
| 5!/5!=1  | 5!/4!=5| 5!/(3!2!)=10 | 5!/(3!2!)=10 | 5!/4!=5|   5!/5!=1  |  

Using this method, it becomes clear that a total of 32 different arrangements are possible. Without looking at anything but the number of syllables in a line the composition of a line can be determined. If you consider 5 spondees as the base line, each dactyl added contributes a single syllable to the total syllable count of the line, ranging from 12 to 17 syllables. While on their own individual syllables can have ambiguous length, within the context of the whole line their nature becomes clear. The methodology of this project is to first find what is known for certain and then attempt to complete the scansion of the whole line. 

# parserByRegex2

## Overview:

The parser scanned all but 554 lines of The Iliad, in other words it scanned 96% of the epic. The parser works as it was intended to. It does not make ‘mistakes’ per say, but it does give a specific reading of the meter, not necessarily the only one. 
***


The file parserByRegex2.sc is my first attempt at scanning the _Iliad_. Its name includes "regex" because I found regular expressions as one of the strongest tools for the parser. In this file a vector is continuously transformed by replacing various regular expressions in each element. The parser marks long syllables "-" and short or syllables with an unknown length "?" due to the fact that short syllables can often be made long for metrical purposes. 

Each arrangement is written as a regular expression, for example: 

    val arrang4_2="""\A(-|\?)\?\?(-|\?)(-|\?)(-|\?)(-|\?)(-|\?)\?\?(-|\?)\?\?(-|\?)(-|\?)\z""".r

This accounts for the composition of the line by using the start of input (\A) and end of input (\z) characters. It also matches the specific arrangement, allowing for short syllables to become long, but long syllables cannot be marked short. This first parser produced the data found in Table 2. 

**Table 2**

|Arrangement|Count|
|:-:|--- |
|6_1|   2903|
|5_5|	170|
5_4|	1283
5_3|	650
5_2|	2097
5_1|	2136
4_10|	30
4_9|	113
4_8|	910
4_7|	149
4_6|	894
4_5|	434
4_4|	49
4_3|	233
4_2|	503
4_1|	1153
3_10|	487
3_9|	132
3_8|	25
3_7|	106
3_6|	25
3_5|	52
3_4|	194
3_3|	92
3_2|	43
3_1|	15
2_5|	41
2_4|	11
2_3|	21
2_2|	5
2_1|	11
1_1|	2
fails|	554
sum|	15523  

Note that 4 lines are missing from the sum total- I could not figure out the reason.
***
## Observations:
I went through and scanned the first 100 lines of book one to check if there were any errors. While no lines were scanned incorrectly, a few interesting things happened. The first is in line 14 “στέμματ᾽ ἔχων ἐν χερσὶν ἑκηβόλου Ἀπόλλωνος.” The parser gave the following metrical reading: 

     -   u   u|-  - | -  u  u|- u  u|- -| - x   
    στέμματ᾽ ἔχων ἐν χερσὶν ἑκηβόλου Ἀπόλλωνος

Instead of this reading:

        -  u   u|-  u   u| -  -|- -|-  u u|-  x  
      στέμματ᾽ ἔχων ἐν χερσὶν ἑκηβόλου Ἀπόλλωνος
 
The parser chose the first reading over the second reading because of two vowels that were marked long by position. The first is ‘εν χ’ and the second is the first omicron in ‘Ἀπόλλωνος’. Perhaps this is the correct choice for this line, but it is indicative of what I saw in several lines. The parser never breaks the rules of long by position, or long by nature (except in the case of epic correption). My concern is that occasionally breaking one of these rules might be the better option. 

My other concern, though I have found no evidence of this in the first 100 lines, is that there might be an instance where two different readings of the line are possible, or at least are possible according to this program, but the program only marks one. The parser matches the lines against the various hexameter arrangements one at a time, and if the line matches, it replaces the line with its identification number. So, if a line a could scan two different ways, it would just be marked as the first arrangement it was checked against that it matches. 
	
I also noticed that it seems lines that the program can’t scan appear in groups. 

#  HexameterParser.scala

At the suggestion of Prof. Smith, I started to turn parserByRegex2.sc into an object containing a series of discrete functions in the file HexameterParser.scala. I made several small changes to the steps leading up to scanning the lines, but nothing drastic. I did, however, make a large change to the actual scanning process, described in the function 'scanner'. I addressed the problem of lines that can be scanned multiple ways according to the rules of the program. Table 3 the distribution of uncertain lines: 

**Table 3**


|Possible Ways To Scan a Line| Count|
|:-:|---|
Failed|	562
1|	14226
2|	610
3|	103
4|	24
5|	2


'Failed' refers to those lines to which the parser could not match any arrangement.


Table 4 Shows how many different times the scanner counted a possible arrangement (note that this is far over the total number of lines in *The Iliad*) :

**Table4**

|Arrangement|Count|
|:-:|---|
1_1|	5
2_1|	23
2_2|	14
2_3|	38
2_4|	17
2_5|	71
3_1|	22
3_2|	53
3_3|	111
3_4|	227
3_5|	71
3_6|	42
3_7|	172
3_8|	38
3_9|	160
3_10|	580
4_1|	1235
4_2|	539
4_3|	272
4_4|	86
4_5|	507
4_6|	953
4_7|	194
4_8|	997
4_9|	183
4_10|	57
5_1|	2089
5_2|	2165
5_3|	737
5_4|	1285
5_5|	242
6_1|	2676