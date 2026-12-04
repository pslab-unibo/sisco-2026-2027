Concurrent Systems a.y. 2026-2027 - ISI LM UNIBO - Cesena Campus

# Assignment #03

v1.0.0-20261203

The assignment concerns 3 points.

1) Implement a library called `MyLib` providing an **asynchronous  method** called `getPFDInventory`. The method has a single parameter - a directory D - and it must returns (asynchronously) an inventory, containing information about all PDF files found in the directory D (and in subdirectories, recursively), including - for each PDF file - its name, location, and number of pages. To work with PDF files, the [Apache PDFBox library](https://pdfbox.apache.org/) can be used. A simple example of usage is provided in the repo.  

    The library and the example program must be developed using two different programming approaches: 
      1. **Asynchronous programming** based on event-loops; 
      2. **Virtual Threads**.
    
    In both cases, the library should be accompained by a simple main program, exemplifying its usage. 

    **Important remark**: each version should be designed focussing exclusively on the programming discipline that characterises each approach. That is: don't generalise or reuse code when this would negatively impact on the design and programming discipline promoted by each individual approach.

2) Think about an *interactive* extension of the library described in previous point, which should provide the possibility to dynamically get updates about the inventory. The library should be accompained by a minimal GUI, useful to show the features of the extension.

    This point must be designed and developed using **reactive programming**, in particulare the ReactiveX framework (e.g. RxJava).

    *Optional* (mandatory for 30 cum laude): include the possibility to stop the process.

3) Implement a *Tic-Tac-Toe tournament*, in two versions:
    - based on **actors** (using e.g. Apache Pekko)
    - based on **synchronous message passing** (using e.g. Go). 
  
    The tournament is played by `N` bot players - where `N` is equal to 2<sup>`m`</sup>, so that the tournament is organized in `m` rounds. At each round, games run concurrently and the winners goes to the next round, until the final round. 
      - For instance: with `m = 3`, we have 8 players, at the first round playing 4 games concurently; the 4 winners go on playing the next round, playing 2 games concurrently (i.e. the semi-finals); finally, the 2 winners play the final game and we have a winner.
  
     Further spec:
     - About the strategy to be used by the players. Each player at the beginning of each game decides (randomly) about the modality to be adopted for playing that game: either random modality (so the player selects the moves randomly), or smart modality (so the player selecty the best move, given the state of the game).
    - If there is a tie in playing a game, a game is repeated.
    - At each round, results should be shown in some way (either terminal or GUI), until showing the final winner.


  

### The deliverable

The deliverable must be a zipped folder `Assignment-03`, to be submitted on the course web site, including:  
- `src` directory with sources
- `doc` directory with a short report in PDF (`report.pdf`). The report should include:
	- A brief analsysis of the problem, focusing in particular aspects that are relevant from a  concurrent point of view.
	- A brief description of the strategy adopted

