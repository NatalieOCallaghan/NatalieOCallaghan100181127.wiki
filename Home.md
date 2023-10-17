Welcome to the NatalieOCallaghan100181127 wiki!

***
//
This Wiki needs to contain:
* List of features
* Design work/considerations (things like UML Diagrams (class diagrams, use case diagrams, flowchart, activity diagram, sequence diagram etc..)
* Testing evidence of features being executed (can be evidenced through exported console logs, screenshots of the output or a completed Blackbox testing table)
* Short Evaluation
//
***
## Features:

* Add a song to the songlist
* Remove a song from the songlist
* Print the current songlist
* Filter songs that have over an amount of playcounts

## Potential features to implement: 

* Adding the song length to the song class, taking these values and adding them up to get the length of the songlist
* Simple themes (Changing text colours)

***
(explain features more in depth here + screenshots?)

### Add a song to the songlist

The user can add a song to the current songlist through selecting this option and inputting values that make up a song instance (the name, artist and playcount of the song); the program takes these values, creates a new song instance and passes it through to the addSongToSongList method which adds the song into the songlist.

### Remove a song from the songlist

The user can remove a song from the current songlist through selecting this option and inputting the name and artist of the song they wish to remove.

### Print the current songlist

The user can print out the whole of the current songlist by selecting the option. Once this option has been selected, the program will run the printSonglist method which runs a for loop going over each element in the list and displaying the name, artist and playcount; this ensures that all of the song information is accurately output to the user. 

### Filter songs that have over an amount of playcounts

The program can output songs that have over a user-given amount of playcounts. This is done through the user selecting the option from the menu and entering the playcount they wish to filter the songlist by; the program then runs the songsOverGivenPlaycount method which runs through all of the songs in the list, compares them to the given value and decides if it should output the song.

### Song Length and Length of Songlist


### Simple Themes

