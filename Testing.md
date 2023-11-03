## Blackbox Testing Table

<table>
<thead>
<tr>
<th>Test Case</th>
<th>What's being tested</th>
<th>Expected Result</th>
<th>Actual Result</th>
</tr>
</thead>
<tbody>
<tr>
<td>1. Test that the user can select a valid option in the menu</td>
<td>Entering a number that is on the menu options (any number between 1 and 7)</td>
<td>The program carries out the correct option</td>
<td>
The program carried out the correct option

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#1)
</td>
</tr>
<tr>
<td>2. Test how the program handles the input of an invalid option in the menu</td>
<td>Entering a number that isn't on the menu options (-1 and 8)</td>
<td>The program should produce an error and prompt the user to try again</td>
<td>
The program prompted the user to input a valid option

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#2)
</td>
</tr>
<tr>
<td>3. Test how the program handles the input of a datatype that isn't an integer in the menu</td>
<td>Entering a character or symbol into the menu choice input</td>
<td>The program should produce an error and prompt the user to try again</td>
<td>
The program prompted the user to input a valid option

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#3)
</td>
</tr>
<tr>
<td>4. Test to see if the user can add a song to the songlist</td>
<td>Using appropriate datatypes in the fields to add a song to the songlist</td>
<td>The program should add the song to the songlist</td>
<td>
The program added the song to the songlist

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#4)
</td>
</tr>
<tr>
<td>5. Test to see how the program handles the input of inappropriate datatypes in fields when adding a song to the songlist</td>
<td>Using inappropriate datatypes in fields to add a song to the songlist (using string for playcount and songlength)</td>
<td>The program should produce an error and prompt the user to try again</td>
<td>
The program prompted the user to input valid data

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#5)
</td>
</tr>
<tr>
<td>6. Test to see if the user can remove a song from the songlist</td>
<td>Using appropriate datatypes and accurate inputs to remove a song from the songlist</td>
<td>The program should remove the song from the songlist</td>
<td>
The song was removed from the songlist

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#6)
</td>
</tr>
<tr>
<td>7. Test to see if the user can remove a song from the songlist</td>
<td>Inputting data slightly less accurately such as not using capital letters for the song and artist names</td>
<td>The program should remove the song from the songlist</td>
<td>
The song was removed from the songlist

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#7)
</td>
</tr>
<tr>
<td>8. Test to see how the program handles the input of inaccurate information when removing a song from the songlist</td>
<td>Inputting song and artist names that aren't accurate at all</td>
<td>The program should output that the song cannot be found and send them back to the menu</td>
<td>
The program output that the song couldn't be found and output the menu again
<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#8)
</td>
</tr>
<tr>
<td>9. Test to see if the program can output the entire songlist </td>
<td>Entering the menu choice that runs the method to output the songlist</td>
<td>The program should output the songlist accurately</td>
<td>
The songlist was accurately output

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#9)
</td>
</tr>
<tr>
<td>10. Test to see if the program can filter the songlist by playcount </td>
<td>Entering an expected value for the playcount filter</td>
<td>The program should output all songs in the playlist that have playcounts above the filter value</td>
<td>
The song output the correct songs that had over the filter value

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#10)
</td>
</tr>
<tr>
<td>11. Test to see how the program handles the input of an inappropriate datatype for the filter value </td>
<td>Entering an unexpected value for the playcount filter</td>
<td>The program should produce an error and prompt the user to try again</td>
<td>
The program prompted the user to input valid data

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#11)
</td>
</tr>
<tr>
<td>12. Test to see how the program handles the input of an inappropriate datatype when attempting to change theme</td>
<td>Entering an invalid theme choice</td>
<td>The program should tell the user that the theme is invalid and prompt them to try again</td>
<td>
The program prompted the user to input a valid theme 

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#12)
</td>
</tr>
<tr>
<td>13. Test to see if the user can change the theme of the program </td>
<td>Entering a valid theme choice</td>
<td>The program should update and accurately display the theme</td>
<td>
The program updated the theme and displayed it successfully 

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#13)
</td>
</tr>
<tr>
<td>14. Test to see if the program can output the songlist length </td>
<td>Entering the menu choice that runs the method to output the length of the songlist</td>
<td>The program should output the length of the songlist</td>
<td>
The program output the length of the songlist

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#14)
</td>
</tr>
<tr>
<td>15. Test to see if the program can output the songlist length (seconds) </td>
<td>Entering the menu choice that runs the method to output the length of the songlist</td>
<td>The program should output the length of the songlist in seconds</td>
<td>
The program output the length of the songlist in seconds

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#15)
</td>
</tr>
<tr>
<td>16. Test to see if the program can output the songlist length (minutes) </td>
<td>Entering the menu choice that runs the method to output the length of the songlist</td>
<td>The program should output the length of the songlist in minutes</td>
<td>
The program output the length of the songlist in minutes
<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#16)
</td>
</tr>
<tr>
<td>17. Test to see if the program can output the songlist length (hours) </td>
<td>Entering the menu choice that runs the method to output the length of the songlist</td>
<td>The program should output the length of the songlist in hours </td>
<td>
The program output the length of the songlist in hours

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#17)
</td>
</tr>
<tr>
<td>18. Test to see if the user can exit the program </td>
<td>Entering the option to exit the program (7)</td>
<td>The program should stop </td>
<td>
The program stopped

<br>
<br>

[See evidence table](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/wiki/Testing#18)
</td>
</tr>
</tbody>
</table>

## Evidence Table
<table>
<thead>
<tr>
<th>Test Case Number</th>
<th>Evidence (Screenshots)</th>
</tr>
</thead>
<tbody>
<tr>
<td>

### 1

</td>
<td>

![TC 1](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/4ab982ba-3c18-4a24-8542-d0e81427d4ad)

</td>
</tr>
<tr>
<td>

### 2

</td>
<td>

![TC 2](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/a372e3a5-696f-4a7a-9f1d-9f7874852a16)

</td>
</tr>
<tr>
<td>

### 3

</td>
<td>

![TC 3](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/3051d2f5-a916-45a8-9317-1b6973743464)

</td>
</tr>
<tr>
<td>

### 4

</td>
<td>

![TC 4](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/e579a417-eeea-4fe7-86cb-74d42c09d0f5)

</td>
</tr>
<tr>
<td>

### 5

</td>
<td>

![TC 5](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/b01496e1-eb9a-41b2-977c-94ae6701aaeb)

</td>
</tr>
<tr>
<td>

### 6

</td>
<td>

![TC 6](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/0bddca30-7f02-4e1c-b1e6-7e60e5ee1005)

</td>
</tr>
<tr>
<td>

### 7

</td>
<td>

![TC 7](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/2d7829b1-1c2c-4fa3-9fab-5013a8c27de2)

</td>
</tr>
<tr>
<td>

### 8

</td>
<td>

![TC 8](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/4001610d-38f4-4f2f-834c-173f29e4a64a)

</td>
</tr>
<tr>
<td>

### 9

</td>
<td>

![TC 9](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/25270ffa-f5a7-47b5-86ac-b95f0c4954c1)

</td>
</tr>
<tr>
<td>

### 10

</td>
<td>

![TC 10](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/3b323de1-2721-4bb5-919b-3601d56f1d06)

</td>
</tr>

<tr>
<td>

### 11

</td>
<td>

![image](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/0d3f9ec7-b9fe-46f0-8cda-928d0684cfe1)

</td>
</tr>

<tr>
<td>

### 12

</td>
<td>

![TC 11](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/73ff0132-d2f9-44f0-8c1c-f064d20ff53a)

</td>
</tr>

<tr>
<td>

### 13

</td>
<td>

![image](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/a6b4819e-0fbf-4b55-b6bb-bde3a3202ccb)

</td>
</tr>

<tr>
<td>

### 14

</td>
<td>

![TC 12](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/11ad07cc-e8e7-4f7e-97e3-b36ff54bf20a)

</td>
</tr>
<tr>
<td>

### 15

</td>
<td>

![TC 13](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/964c5e90-4041-41c8-a7e1-b41dccfc3f08)

</td>
</tr>
<tr>
<td>

### 16

</td>
<td>

![TC 14](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/fb3c6a0b-7000-42d2-97af-ac9cde871a54)

</td>
</tr>
<tr>
<td>

### 17

</td>
<td>

![TC 15](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/2b56d086-1bae-4027-9ed2-3ff35b8a538c)

</td>
</tr>
<tr>
<td>

### 18

</td>
<td>

![TC 16](https://github.com/NatalieOCallaghan/NatalieOCallaghan100181127/assets/145754977/7878f1f8-9b94-4236-a3d3-70d1c6239b45)

</td>
</tr>
</tbody>
</table>