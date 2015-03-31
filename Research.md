##*General Research*

1. **Configure the complexity level of the Sudoku game in list In Progress**
  * Acceptance
    * The configuration settings should support different levels according a range of missing numbers.
    * Each level should contain, the level name, top and bottom limits for the holes

R. http://www.mecs-press.org/ijmecs/ijmecs-v5-n3/IJMECS-V5-N3-7.pdf
<pre>Sudoku puzzle ( [1]-[3],[[5]-[7],[15]-[16]) consists of
9*9 grid and 3*3 blocks for all 81 cells. Each puzzle,
which has unique solution, has some cells that have
already been filled in. The objective of the puzzle is to
fill the remaining blank cells with the value 1 through 9
by maintaining the following 3 constraints.1).Each
horizontal row should contain value within 1 through 9
without repeating any.2).Each vertical column should
contain value within 1 through 9 without repeating
any.3).Each block should contain value from 1 to 9
without any repetition.
In other words, the problem can be formulated as an
optimization problem as follows:
9 9 9 9 9

Minimize z= &#931; | &#931; x(i, j)-45|+&#931; |&#931; x(i, j)-45| + &#931; |
&#931;x(l, m) - 45| (1)
i=1i=1 j=1 i=1 k=1 (l, m)ЄB(k)
where xij = cell at row i and column j , which has
integer value from 1 to 9; and
Bk = set of coordinates for block k .
B. Sudoku and Solution
The Sudoku and corresponding its solution are
furnished in Fig 1 and Fig 2.
5 3 6 7
8 5 2 4
9 8 4 2 6 3
9 1 3 2 6
3
5 7 2 6 9 8
4 5 9 3 8
1 5 7 2
8 1 4 7
Figure 1. Sudoku
2 5 4 3 1 6 8 9 7
7 6 3 9 8 5 1 2 4
1 9 8 4 2 7 6 5 3
9 8 1 7 5 3 2 4 6
6 3 2 8 4 9 7 1 5
5 4 7 2 6 1 9 3 8
4 7 5 6 9 2 3 8 1
3 1 9 5 7 8 4 6 2
8 2 6 1 3 4 5 7 9
Figure 2. Sudoku Solution
C. Harmony Search Parameters
In harmony search algorithm, many parameters have
been used. They have been defined as follows
1) HMS (Harmony memory Size)- It defines the size
of the harmony memory. It is generally varies from 1
to 100. (typical value = 30)
2) HMCR (Harmony memory considering rate) - It
defines the rate of choosing a value from the harmony
memory. It generally varies from 0.7 to 0.99. (typical
value = 0.9)
3) PAR ( Pitch Adjustment Rate)- It shows the rate
of choosing a neighboring value. It is generally varies
from 0.1 to 0.5. (Typical value = 0.3)
4) Memory Initialization- The harmony memory
matrix is initially filled with randomly generated
solution vectors within the defined range.
D. Difficulty level of Sudoku
Difficulty level of Sudoku has been determined by its
time complexity i.e. the more computational time is
required to solve the Sudoku. Basically, depending

upon difficulty and as per research, there are five
difficulty level in Sudoku. The five difficulty levels
have been defined as
Level 1- Ultra Easy
Level 2- Easy
Level 3- Medium
Level 4- Hard
Level 5- Evil.
E. Terminologies of Probability Metric
The different terminology in probability metrics are
as follows
1) Valid Node (V) – The attempt to solve the Sudoku
is represented as tree. The nodes through which
incomplete Sudoku puzzle is solved are known as valid
node (V). In this paper, the harmony search algorithm
has been used to solve Sudoku, the number of valid
node of Sudoku is counted from the maximum iteration
which is needed to solve of a given Sudoku.
2) Invalid Node (IV) – The nodes though which
incomplete puzzle cannot be solved is known as invalid
node (IV). In this paper, the harmony search algorithm
has been used to solve Sudoku; the number of invalid
node (IV) of Sudoku is counted from the wrong entry
after applying the equation 1 and equation 2 in proposed
algorithm to fill up the Sudoku. The summation of
wrong entries is known as Invalid node.
3) Success Rating (SR):
∑Value (V) ∕ ﴾∑Value (V) +∑Value (IV) ﴿
4) Difficulty Coefficient (DC) - Difficulty
Coefficient is used to define the range of probability
value for different difficulties levels. It is defined as
DC=(1-SC).The different probabilities ranges are
furnished in Table I.
TABLE I. THE LEVEL OF SUDOKU AND ITS DIFFICULTY
COEFFICIENT VALUE
Level Level1 Level2 Level3 Level4 Level5
DC
Value
0 0-0.5 
0.5-0.75
0.75-0.9
0.9-1
</pre>