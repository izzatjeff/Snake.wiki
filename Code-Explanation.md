# Line 85-108
[[images/line85.png]]

In this part, while the conditions are true, the loop reads what direction of arrow key is inputted by user. Console.ReadKey is used to read the key pressed by user. If the user uses left key, the head of the snake will go left.
# Line 110 - 114 
[[images/line110.png]]

In this part, the code ensures that the head of the snake v will spawn/be created at one point of the body of “*”. The next line initializes the direction that is inputted. The following line moves the head of the snake in the direction inputted by the user.
# Line 122-133
[[images/line122.png]]

In this part, the game ends when the snake hits its body or obstacles. The line “Game over!” is then written and displays the score. If the userPoints are less than 0, userPoints = 0. 
# Line 140-147
[[images/line140.png]]

In this part, the snake body is defined and created by using “*” and in a dark grey colour. The next part creates the movement of the head of the snake according to the direction inputted. For example, if the direction is right, then “>” will be written at the point of the head of the snake.

# Line 150 - 177

[[images/line150-177.PNG]]
In this part of the code, when the snake is fed, a new randomize location of the food and also a new randomized location of an obstacle will be declared. In the line of codes where the new location of the obstacle is declared, it can be seen that there is a line where the program would not allow the location of the next obstacle to spawn at the position as to where the food is spawned.

# Line 179 - 185

[[images/line179-185.PNG]]
As for this line of codes, this will make the snake as if it is moving. Also, this code will substitute the body parts of the snake which is "asterisk" into a blank space ' '. This line of code will also prevent the snake body to go all over the program as it will substitute the "asterisk" with a blank space.

# Line 187 - 202

[[images/line187-202.PNG]]
For this part, this line of codes will work as a timer for the food to disappear after a certain amount of time. After a certain amount of time, it will spawn at another randomized location.
