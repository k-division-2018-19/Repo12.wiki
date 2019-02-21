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

![img_20190221_192359](https://user-images.githubusercontent.com/47099519/53174433-cdff9800-360f-11e9-882a-653864786033.jpg)

![img_20190221_192324](https://user-images.githubusercontent.com/47099519/53174819-b1b02b00-3610-11e9-9cb8-cf6a1c33002a.jpg)

![img_20190221_192507](https://user-images.githubusercontent.com/47099519/53174847-becd1a00-3610-11e9-801b-8d7100d4fcee.jpg)

![img_20190221_192252](https://user-images.githubusercontent.com/47099519/53174884-cc829f80-3610-11e9-804d-79a3a36a6f64.jpg)