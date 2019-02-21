# Problem Definition
To design a portable game machine which offers challenging gameplay. It should be compact and cost less as compared to the cost of other game machines in the market. It should be good enough to attract more and more people in that game zone. It should not cost more than 4000 rupees. The dimensions of the machine should be less than 100 * 100 * 100 cm and it should weigh less than around 4-5 kg. The game machine should support single player game. The game machine offers multiple rounds in a single game. The game machine displays appropriate messages and indicates when the game is over by means of buzzer. Also it should play background music during the game. If a player wins the game he/she would be able to play the next game for free (at max 5 consecutive times).When the game ends, it should make some sort of sound to prompt the user that the game has ended.

# Black Box Representation

![black box representation](https://user-images.githubusercontent.com/47099519/53000556-b0370500-344e-11e9-904f-a606bd272e18.png)

# List of Functions

Popping up of moles

Counting the number of Hits  

Displaying score

Indicating start and end of game

End of game after 5 misses


 





# User Interaction - System behavior

User  Interactions|System Actions
-|-
Take user input through buttons to start game|The game should start when the command is given
Hitting the mole|Calculate the score and display
Missing the mole|Calculate the number of tries left
Hitting the moles multiple times|Continue the game until misses exceed given limit

# Functional Tree

![screenshot 47](https://user-images.githubusercontent.com/47078151/53118550-5bd97580-3573-11e9-9b2d-0fca1278124b.png)

# Glass Box Representation


![screenshot 48](https://user-images.githubusercontent.com/47078151/53120743-8aa61a80-3578-11e9-8d1b-219f631deec4.png)

# Morphological Chart

Function|Mean 1|Mean 2|Mean 3
-|-|-|-
POPPING UP OF MOLES|Using linkages|Motors|Springs
USER INPUT|Touch Screen|Push Buttons|Styllus
SENSING|Pressure sensors|IR sensors|Push Buttons
DISPLAY|TFT Display|LED's|Touchscreen panel


# Concepts 
**Concept Design 1**
![img_20190221_192359](https://user-images.githubusercontent.com/47099519/53175246-8f6add00-3611-11e9-915d-16faf4f18d2e.jpg)
**Concept Design 2**
![img_20190221_192324](https://user-images.githubusercontent.com/47099519/53175258-972a8180-3611-11e9-8960-f59411bf2679.jpg)
**Concept Design 3**
![img_20190221_192507](https://user-images.githubusercontent.com/47099519/53175277-9f82bc80-3611-11e9-8193-9356b87414b3.jpg)
**Concept Design 4**
![img_20190221_192252](https://user-images.githubusercontent.com/47099519/53175288-a6a9ca80-3611-11e9-91ee-7f6f3ed7adf8.jpg)
