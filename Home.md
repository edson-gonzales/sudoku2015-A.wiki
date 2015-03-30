##**Welcome to Sudoku v2.0 wiki!**

**Description**
Sudoku is a python version of the classic game Sudoku, considering that this game. The game consists to fill a 9×9 grid with digits so that each column, each row, and each of the nine 3×3 sub-grids that compose the grid (also called "boxes", "blocks", "regions", or "sub-squares") contain all of the digits from 1 to 9. The puzzle setter provides a partially completed grid, which typically has a unique solution.
 
**Requirements**
R1.	 An administration interface to configure settings of the game
R2.	 The application should implement different algorithms to solve sudokus
a.	Backtracking (http://en.wikipedia.org/wiki/Backtracking )
b.	Peter Novig’s algorithm (http://norvig.com/sudoku.html )
c.	Any other (exact cover, brute force, etc)
R3.	The application should be able to solve any Sudoku using different input entries
a.	Read from a CSV file
b.	Read from a TXT file
R4.	The application should be able to generate Sudoku games with different complexity levels
a.	Should be able to export TXT files
R5.	Console integration 
a.	Administration screen to setup the game
b.	Allow users to play a game online
c.	Provide hints to the user
R6.	UI integration

**User stories for R1**
* As a user I should be able to read the default settings from an XML config file.
 * _Acceptance_ The configuration file should contain: 
   * Output type settings
    * Default algorithm to solve
     * Difficulty levels (easy, medium, hard, custom)

* As a user I should be able to configure the complexity level of the Sudoku game
 * _Acceptance_
   * The configuration settings should support different levels according a range of missing numbers.
    * Each level should contain, the level name, top and bottom limits for the holes.

* As a user I should be able to define the default output type of the solution
 * _Acceptance_
   * The output configuration should contemplate the next settings:
     * Path of the output file
      * Default file name

* The configuration could be overwritten when the user specify new values from the UI.
 * _Acceptance_
   * The output type should be configurable by UI
    * The custom difficult level should be configurable by UI
     * The algorithm that solve the game should be configurable by UI
      * If the configuration is saved the changes should overwrite the configuration file

**User stories for R2**
* As a user I should be able the time that it takes solve the each Sudoku.
* As a user I should be able to select which algorithm the application will use to solve Sudokus

**User stories for R3**
* As a user I should be able to read and solve a Sudoku game from a TXT file
 * _Acceptance_
   * The solver should be able to read a TXT file which include one Sudoku game to solve in the next format where the zeros represent the empty spots

    400000805
    030000000
    000700000
    020000060
    000080400
    000010000
    000603070
    500200000
    104000000

    * The solver should be able to validate the size of the input game (9x9) and show an error message when the input is incorrect

* As a user I should be able to read and solve a Sudoku game from a CSV file
 * _Acceptance_
   * The solver should be able to read a CSV file which include one Sudoku game to solve in the next format where the zeros represent the empty spots

    003020600,900305001,001806400,008102900,700000008,006708200,002609500,800203009,005010300

    * The solver should be able to validate the correctness of the input game (9x9) and show an error message when the input is not valid

* As a user I should be able to read and solve a Sudoku game from command line
 * _Acceptance_
   *The solver should be able to read from the command line and support the next format:

    003020600900305001001806400008102900700000008006708200002609500800203009005010300

    * The solver should be able to validate the correctness of the input game (9x9) and show an error message when the input is not valid

**User stories for R4**
* As a user I should be able to generate a Sudoku game and print to a TXT file
 * _Acceptance_
   * The text file should contain a game generated in the next format:

    <pre>. . 5 |3 . . |. . . 
    8 . . |. . . |. 2 . 
    . 7 . |. 1 . |5 . . 
    ------+------+------
    4 . . |. . 5 |3 . . 
    . 1 . |. 7 . |. . 6 
    . . 3 |2 . . |. 8 . 
    ------+------+------
    . 6 . |5 . . |. . 9 
    . . 4 |. . . |. 3 . 
    . . . |. . 9 |7 . .<pre>

     * The output files should be generated dynamically without override the previous one generated.

**User stories for R5**
* As a user I should be able to manage all the configuration of the settings using the console.
 * _Acceptance_
   * The user should be able to configure the next settings using the console and persist the changes.   
     * Output type settings
      * Default algorithm to solve
       * Difficulty levels (easy, medium, hard, custom)
     * The user should be able to start a new game using the console menu and quit the game at any time.
     * The user should be able to leave the program using the menu.

* The system should be able to provide hints to the user.
 * _Acceptance_
   * The user should be able to ask the system a hint during a game.

**User stories for R6**
* As a user I should be able to display a game using a UI interface