# Proposed Method

Composition: Number of dactyls and spondees in each line 

Arrangement: Specific placement of each dactyl and spondee 

Out of the six feet of a line of hexameter, five of them can either be a dactyl or spondee; this variation creates the difficulty in scanning a line. To determine how many different possible lines can exist, each different ‘composition’ must be analyzed. There are 6 different compositions, ranging from 5 dactyls to 5 spondees and everything in-between. The permutations in Table 1 account for the fact that two spondees or dactyls next to each other produce an identical arrangement. 

Table 1  

|5 Dactyls |  4D 3S |    3D 2S   |    2D 3S   |  1D 4S | 5 Spondees |  
|----------|--------|------------|------------|--------|------------| 
| 5!/5!=1  | 5!/4!=5| 5!/(3!2!)=10 | 5!/(3!2!)=10 | 5!/4!=5|   5!/5!=1  |  

Using this method, it becomes clear that a total of 32 different arrangements are possible. Without looking at anything but the number of syllables in a line the composition of a line can be determined. If you consider 5 spondees as the base line, each dactyl added contributes a single syllable to the total syllable count of the line, ranging from 12 to 17 syllables. While on their own individual syllables can have ambiguous length, within the context of the whole line their nature becomes clear. The methodology of this project is to first find what is known for certain and then attempt to complete the scansion of the whole line. 

# parserByRegex2

The file parserByRegex2.sc is my first attempt at scanning the _Iliad_. Its name includes "regex" because I found regular expressions as one of the strongest tools for the parser. In this file a vector is continuously transformed by replacing various regular expressions in each element. The parser marks long syllables "-" and short or syllables with an unknown length "?" due to the fact that short syllables can often be made long for metrical purposes. 

Each arrangement is written as a regular expression, for example: 

    val arrang4_2="""\A(-|\?)\?\?(-|\?)(-|\?)(-|\?)(-|\?)(-|\?)\?\?(-|\?)\?\?(-|\?)(-|\?)\z""".r

This accounts for the composition of the line by using the start of input (\A) and end of input (\z) characters. It also matches the specific arrangement, allowing for short syllables to become long, but long syllables cannot be marked short. This first parser produced the data found in Table 2. 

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