# Blackjack card game

Demo the game!

https://christina-graham.com/projects/blackjack/

Tech used: JavaScript, CSS, HTML

Beginner project from the Frontend developer career path course on Scrimba.

The purpose of the original project is to learn the foundations of JavaScript. 

My purpose with this project is to practice, build muscle memory, and have fun by creating and implementing new features.

## Original Project:
It just shows numbers and a sum.
The completed course project:

![image](https://user-images.githubusercontent.com/18030411/216393859-f10abfd3-b7f7-41a0-a9ea-c50c3f62b0fc.png)

My initial version:

![image](https://user-images.githubusercontent.com/18030411/216395184-63299d26-da2c-402e-a6e7-c57f8438a4af.png)


***

### Creating cards to replace the numerical representation.

I found a few free-to-use images in Canva.

![image](https://user-images.githubusercontent.com/18030411/216396973-454c86e1-6dd6-421e-9c08-955a4e1bba35.png)

Created cards using Figma.

![image](https://user-images.githubusercontent.com/18030411/216415756-bcca9950-0a06-44a6-bb73-9bbcac580fd8.png)


***
### Refactored the getRandomCard() function.

 This function now returns both a random number like before and then uses that number to create a card name based
on the value of that number. 

Then I put that generated image name into the variable cardImage.

The renderGame() function is then used to display that card on the screen for the user.

![image](https://user-images.githubusercontent.com/18030411/216709373-53a6ab3b-a6bf-47f7-8e7f-f4cd101c9b88.png)


***
### Game Play

![image](https://user-images.githubusercontent.com/18030411/216711268-b982599e-0b0d-402e-ad78-fc45cd7ec77d.png)


### Clicking Start Game
![image](https://user-images.githubusercontent.com/18030411/216711381-bc582e1c-8997-4c9e-9729-42a6e37e25bf.png)

### Click New Card

![image](https://user-images.githubusercontent.com/18030411/216711596-95669183-2955-4c64-8dfd-a5a156424cb2.png)

### Start the Game again for another round

It clears the score and clears the table of cards for a fresh round.

![image](https://user-images.githubusercontent.com/18030411/216711972-96bbd5c4-eebd-4c29-9c58-25534b294caa.png)

### Added decorative border

![image](https://user-images.githubusercontent.com/18030411/217292249-5a76a8c7-9990-4923-bff3-d3fc5679bdc2.png)

### Refactored card display

I wanted the cards to look more organic and natural rather than the fixed perfect position.

![image](https://user-images.githubusercontent.com/18030411/217427370-c42b90a2-130c-47da-a14f-abd44801d7ba.png)

### Added dealer and player ability to hold

I added the Dealer. The dealer is dealt a card, then the player is dealt cards until the player wins, busts, or holds.

If the player holds, then clicking the new card button gives dealer cards instead of the player. 

I added the player-hold ability and button. 

Next goal: 
* Have the dealer deal cards upon player hold and not tied to the new card button.
* add a score for the dealer

![image](https://user-images.githubusercontent.com/18030411/217557136-e8695aa4-deca-494d-bb12-16c89f1780b2.png)

### Dealer automatically deals cards

The dealer now automatically deals additional cards to itself if the player holds.

I suspect the dealer is not being completely honest about their win.

![image](https://user-images.githubusercontent.com/18030411/217614482-4cb65409-d651-4d75-8ff5-e834d9d42dfb.png)

### Dealer rehabilitated and the game finished

All goals have been completed and features implemented.

![image](https://user-images.githubusercontent.com/18030411/217654827-10926a6f-ffd6-4621-9520-9c1789f3dce1.png)


