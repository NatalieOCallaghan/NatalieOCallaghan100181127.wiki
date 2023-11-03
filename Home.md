## Contents
This Wiki contains:
* [List of features](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki#features)
* [Design work/considerations](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Design)
* [Testing evidence of features being executed](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing)
* [Short Evaluation](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Evaluation)
***
## Features
### Main Features

* [Add a song to the songlist](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki#add-a-song-to-the-songlist)
* [Remove a song from the songlist](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki#remove-a-song-from-the-songlist)
* [Print the current songlist](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki#print-the-current-songlist)
* [Filter songs that have over an amount of playcounts](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki#filter-songs-that-have-over-an-amount-of-playcounts)

### Extra Features

* [Length of Songlist](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki#length-of-songlist)
* [Simple themes](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki#simple-themes)

***

## Add a song to the songlist

The user can add a song to the current songlist through selecting this option and inputting values that make up a song instance (the name, artist, playcount and length of the song); the program takes these values, creates a new song instance and passes it through to the addSongToSongList method which adds the song into the songlist.

![AddSong](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/c0d23384-87b8-435d-9398-a138f0d5d32a)
![AddSong2](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/7d058c60-6e1c-4d42-90ec-02d221f41614)

***
## Remove a song from the songlist

The user can remove a song from the current songlist through selecting this option and inputting the name and artist of the song they wish to remove. Both the name and artist is required as to ensure that the correct song is removed if there are songs with the same name but different artists.

![RemoveSongFromSonglist](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/b16faaed-891e-4acb-9c6c-d5f0a7f3a2f0)

***
## Print the current songlist

The user can print out the whole of the current songlist by selecting the option. Once this option has been selected, the program will run the printSonglist method which runs a for loop going over each element in the list and displaying the name, artist and playcount; this ensures that all of the song information is accurately output to the user. 

![PrintSonglist](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/961faf46-48ae-4054-b85d-69850d6e1af3)

***
## Filter songs that have over an amount of playcounts

The program can output songs that have over a user-given amount of playcounts. This is done through the user selecting the option from the menu and entering the playcount they wish to filter the songlist by; the program then runs the songsOverGivenPlaycount method which runs through all of the songs in the list, compares them to the given value and decides if it should output the song.

![PlaycountSort](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/dd96295a-3e06-4a1f-b25c-cae33254f8e5)
![PlaycountSort2](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/3b5ca760-9d46-41f1-a0b9-6683fde12eea)

***
## Length of Songlist

The program can output the length of the songlist by iterating through the arrayList of songs and adding up their songLength value (stored as a time in seconds) and, depending upon how many seconds the total length is, divide it by 60 or 3600 in order to get the value in minutes or hours.

![SonglistLength](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/2ed6f53b-b7be-41d2-87e2-cd6755024938)
![SonglistLength2](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/d1fd7baf-3c4b-42d4-bda0-2ae914d83601)

***
## Simple Themes

The user can decide what "theme" the program uses by selecting the option in the menu and then typing one of the valid options (Black, White, Red, Green, Yellow, Blue, Purple or Cyan). The program then uses this "theme" to colour the console output until the program is restarted or the theme is changed.

![ThemeBlue](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/f17cf08d-b1ce-4dee-b063-d66adf2bcbec)
![ThemeCyan](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/edd4098f-af60-45e6-a01b-3788b9e8d291)
![ThemeGreen](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/981b9052-51ba-4d48-b7e0-332e75e7fd1c)
![ThemePurple](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/1c5ffd44-70ed-43c8-82a4-424492f2efb5)
![ThemeRed](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/e8050b13-fc11-4f7a-b035-7fdd8b4e420c)
![ThemeYellow](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/12411649-7857-478f-8dbc-6343adf0f047)