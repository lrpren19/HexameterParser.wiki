# Proposed Method

Composition: Number of dactyls and spondees in each line 

Arrangement: Specific placement of each dactyl and spondee 

Out of the six feet of a line of hexameter, five of them can either be a dactyl or spondee; this variation creates the difficulty in scanning a line. To determine how many different possible lines can exist, each different ‘composition’ must be analyzed. There are 6 different compositions, ranging from 5 dactyls to 5 spondees and everything in-between. The permutations in Table 1 account for the fact that two spondees or dactyls next to each other produce an identical arrangement. 

**Table 1**

|5 Dactyls |  4D 3S |    3D 2S   |    2D 3S   |  1D 4S | 5 Spondees |  
|----------|--------|------------|------------|--------|------------| 
| 5!/5!=1  | 5!/4!=5| 5!/(3!2!)=10 | 5!/(2!3!)=10 | 5!/4!=5|   5!/5!=1  |  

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

Note that 4 lines are missing from the sum total of lines in my text of _The Iliad_- I could not figure out the reason.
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

At the suggestion of Prof. Smith, I started to turn parserByRegex2.sc into an object containing a series of discrete functions in the file HexameterParser.scala. I made several small changes to the steps leading up to scanning the lines, but nothing drastic. I did, however, make a large change to the actual scanning process, described in the function 'scanner'. I addressed the problem of lines that can be scanned multiple ways according to the rules of the program. I also noticed double or triple epic correption among the failures (e.g. 1.138 "**οἴη ἐ**ν ἀθανάτοισιν ἀεικέα λοιγὸν ἀμῦναι"); I marked this as an issue and resolved it with a look ahead.Table 3 shows the distribution of possible scansions: 

**Table 3**


|Possible Ways To Scan a Line| Count|
|:-:|---|
0|	434
1|	14420
2|	576
3|	77
4|	20  

'0' refers to those lines to which the parser could not match any arrangement.


Table 4 Shows how many different times the scanner counted a possible arrangement (note that the sum exceeds the number of lines in *The Iliad*) :

**Table4**

|Arrangement|Count|
|:-:|---|
1_1	|	1
2_1	|	12
2_2	|	15
2_3	|	29
2_4	|	13
2_5	|	61
3_1	|	19
3_2	|	43
3_3	|	101
3_4	|	228
3_5	|	66
3_6	|	38
3_7	|	157
3_8	|	37
3_9	|	182
3_10	|	565
4_1	|	1188
4_2	|	590
4_3	|	261
4_4	|	64
4_5	|	524
4_6	|	921
4_7	|	174
4_8	|	1025
4_9	|	156
4_10	|	51
5_1	|	2051
5_2	|	2237
5_3	|	746
5_4	|	1316
5_5	|	212
6_1	|	2800
Sum     |      15883

At this point I also created the file parserByRegex3.sc to preserve the first version and to use as a practice space to move code in and out of the REPL. 

## The Mute-Liquid Exception:

I noticed a pattern amongst the failures: the mute-liquid exception. An exception to the rule that states a vowel is long if it precedes two consonants is if the two consonants are a mute (κ,γ,χ,π,β,φ,τ,δ,θ) followed by a liquid (λ,ρ,μ,ν). I had previously ignored this exception. Although the code is easy applying this rule universally completed changes the results from Table 3. Tables 5 and 6 show the results if the only change to the code is to make all vowels uncertain followed by a mute and liquid. 

**Table 5**  

|Possible Ways To Scan a Line| Count|
|:-:|---|
0	|	112
1	|	13966
2	|	1121
3	|	260
4	|	53
5	|	6
6	|	4
7	|	3
10	|	2  
 
  


|Arrangement|Count|
|:-:|---|
1_1	|	1
2_1	|	14
2_2	|	15
2_3	|	32
2_4	|	18
2_5	|	63
3_1	|	24
3_2	|	57
3_3	|	109
3_4	|	283
3_5	|	75
3_6	|	44
3_7	|	186
3_8	|	40
3_9	|	221
3_10	|	615
4_1	|	1259
4_2	|	674
4_3	|	305
4_4	|	84
4_5	|	665
4_6	|	1018
4_7	|	206
4_8	|	1086
4_9	|	173
4_10	|	61
5_1	|	2226
5_2	|	2330
5_3	|	884
5_4	|	1405
5_5	|	245
6_1	|	2877
sum	|	17295		 

While this method more than halves the number of lines on which the parser fails, it also introduces more ambiguity to the rest of the lines. This is a great example of a wider pattern I have noticed while creating this program. The more rules placed on the hexameter, the harder it is to scan. If we marked every syllable ambiguous, the parser would scan all the lines except those outside of the 12-17 syllable range. The parser, however, would claim that each line could be scanned multiple different ways. So with the mute-liquid exception more ambiguity is introduced, less syllables are marked long, so there are less failures, but this means that there are also more lines that can be scanned multiple ways.   

The two lines that can be scanned 10 different ways are a clear outlier and worth examining:

      6.89   οἴξασα κληῗδι θύρας ἱεροῖο δόμοιο    -??????????????

      24.318 ἀνέρος ἀφνειοῖο ἐῢ κληῗσ' ἀραρυῖα    ???????????????

In the case of these two lines the parser claims that they can be scanned as any of the arrangements of composition 4 (3 dactyls, 2 spondees, 1 anceps).


