# Display unit   

![Screenshot (53)](https://user-images.githubusercontent.com/47078151/54863875-3c9d5600-4d74-11e9-9f4f-cb65e3350ac8.png)

To display the messages like start the game and displaying the score of the game.  

# Fabrication plan  
The display is an LCD screen which is bolted on the foam sheet and is fixed with screws. The LCD screen is connected to Arduino. The connections are made on the LCD by soldering the jumper wire pins. 

# Interaction aspect details
The LCD screen interacts with processing and calculating sub systems of the gaming machine. At the beginning, screen displays message 'welcome', 'start the game', and when hammer hits the mole score displays as '1' and increments as user gets the successes. The number of times hits failed is also counted.


# Program 

![Screenshot (75)](https://user-images.githubusercontent.com/47078151/57302768-8d38fa80-70f9-11e9-9c43-2bb7a611178b.png)


# Built sub-system photo 


![Capture](https://user-images.githubusercontent.com/47187002/57284164-4255bd80-70ce-11e9-88ed-4cb70cb96eef.PNG)

# Testing phase
'Welcome' is displayed on the LCD screen and the message, 'start the game' is displayed. When the game is initialized by the start button, every successful hit is counted and the appropriate score is displayed. Each time a successful hit is missed, number of misses increments. After the game ends, the message 'game over' is displayed.
