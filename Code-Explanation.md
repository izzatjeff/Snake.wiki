# Line 85-108

In this part, while the conditions are true, the loop reads what direction of arrow key is inputted by user. Console.ReadKey is used to read the key pressed by user. If the user uses left key, the head of the snake will go left.
# Line 150 - 177

[[images/line150-177.PNG]]
In this part of the code, when the snake is fed, a new randomize location of the food and also a new randomized location of an obstacle will be declared. In the line of codes where the new location of the obstacle is declared, it can be seen that there is a line where the program would not allow the location of the next obstacle to spawn at the position as to where the food is spawned.

# Line 179 - 185

[[images/line179-185.PNG]]
As for this line of codes, this will make the snake as if it is moving. Also, this code will substitute the body parts of the snake which is "asterisk" into a blank space ' '. This line of code will also prevent the snake body to go all over the program as it will substitute the "asterisk" with a blank space.

# Line 187 - 202

[[images/line187-202.PNG]]
For this part, this line of codes will work as a timer for the food to disappear after a certain amount of time. After a certain amount of time, it will spawn at another randomized location.
