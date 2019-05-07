# Calculation Unit

![Screenshot (63)](https://user-images.githubusercontent.com/47078151/54880319-8f0c6e80-4e69-11e9-9c1e-4799e2bb3ddf.png)
Calculating number of hits to count the score and number of misses.
![Screenshot (64)](https://user-images.githubusercontent.com/47078151/54880437-908a6680-4e6a-11e9-8757-eb591d91db5e.png)


This unit is used to keep track of the game time and the score of the player.

# Fabrication plan 
All four push buttons that are placed on the mole and are connected to the Arduino. Each time the mole is successfully hit, score is counted and the time remaining is tracked. Calculating unit is a part of processing unit.

# Interaction aspect details
The calculation unit interacts with the momentary push buttons (input unit). Whenever a push button is hit with the hammer the score is displayed on the screen. When a mole goes down without being hit, number of misses is tracked and displayed.

# Program 

![Screenshot (80)](https://user-images.githubusercontent.com/47078151/57306372-50bccd00-7100-11e9-8b93-ff1cd929903d.png)


![Screenshot (81)](https://user-images.githubusercontent.com/47078151/57306519-99748600-7100-11e9-898f-f18c33e20ef5.png)


# Testing Phase
When a mole is hit by the hammer, push button on top of the mole is pressed and in turn, the score increases. When there is increase in score, total score is calculated and displayed. Similarly, each time a successful hit is missed, number of misses increments, total number of misses is calculated and displayed. If the total number of misses exceeds 5, the game ends. 
