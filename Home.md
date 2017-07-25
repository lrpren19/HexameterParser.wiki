# Proposed Method

Composition: Number of dactyls and spondees in each line 

Arrangement: Specific placement of each dactyl and spondee 

Out of the six feet of a line of hexameter, five of them can either be a dactyl or spondee; this variation creates the difficulty in scanning a line. To determine how many different possible lines can exist, each different ‘composition’ must be analyzed. There are 6 different compositions, ranging from 5 dactyls to 5 spondees and everything in-between. The permutations in Table 1 account for the fact that to spondees next to each other are identical. 

Table 1  

|5 Dactyls |  4D 3S |    3D 2S   |    2D 3S   |  1D 4S | 5 Spondees |  
|----------|--------|------------|------------|--------|------------| 
| 5!/5!=1  | 5!/4!=5| 5!/(3!2!)=10 | 5!/(3!2!)=10 | 5!/4!=5|   5!/5!=1  |  

Using this method, it becomes clear that a total of 32 different arrangements are possible. Without looking at anything but the number of syllables in a line the composition of a line can be determined. If you consider 5 spondees as the base line, each dactyl added contributes a single syllable to the total syllable count of the line, ranging from 12 to 17 syllables. While on their own individual syllables can have ambiguous length, within the context of the whole line their nature becomes clear. The methodology of this project is to first find what is known for certain and then attempt to complete the scansion of the whole line. 

# parserByRegex2

The file parserByRegex2.sc is my first attempt at scanning the _Iliad_. Its name includes "regex" because I found regular expressions as one of the strongest tools for the parser. In this file a vector is continuously transformed by replacing various regular expressions in each element. The parser marks long syllables "-" and short or syllables with an unknown length "?" due to the fact that short syllables can often be made long for metrical purposes. 

Each arrangement is written as a regular expression, for example: 

 