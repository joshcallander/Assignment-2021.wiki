# Trialling Different Methods

During the process of making the game, I made some significant changes to the layout and core functionality of the game. Some of the significant changes made include:

For project management, I decided to use a kanban. This allowed me to divide the project into smaller and more manageable tasks. I could then group these tasks into the stages of development, To Do, In Progress, Testing Required and Completed. Through this system, I could see what needs doing and manage the timeline of the project. Without this, I would not know what features I have finished working on and what is not done, which especially with a game such as Monopoly where there are many different rules and features, if I forget one, it can be left out.

I have re-invented the method of instructions. Rather than just having a a message box with instructions which I have done in previous years, I decided to add a help form with a picture box that changes images showing all the features of the game and instructions on how to play. Not only does this help visual learners, but it improves the overall user experience of the game. Personally, I know that I try and 'wing' it while not reading the instructions because it is a long paragraph. This helps solve this and creates a new way of the game instructions. This method is possible because of the different forms to segment different parts of the game. This means that I can have dedicated forms, for the user interface such as high scores, welcome screen, instructions, number of player selection, username and icon selection, etc. Previously, I would have had to of combined all of these elements onto the same form, which would not only clutter the user interface of an already complex game, but it would also overcomplicate the code and provide a inefficiently written outcome as I would have to modify the Visible property of each element when switching between forms.

After gaging user feedback on this option, they like the alternative and think that it is a good edition to the game.

I trialled different methods of the username input error prevention and detection. Previously, I just had validation when the user pushed the start button. After receiving some user feedback on this method, I needed a way to make it more clear that they had made a mistake, potentially as they are typing or as they are focusing off the textbox. I used the colour red, which is the colour most commonly associated with an error, to comply with usability heuristics and consistency and standards. I also added an on key up event for the textbox where users enter their username, so that users are able to immediately identify their mistake and fix it while typing before creating their desired username, and then finding out they are unable to use it because it contains an invalid character such as a number.


* **Added an opening screen.** I felt that the message box going straight to the game was too much for the end-user, and especially when they have to select the difficulty then the game will get a bit jumbled and confusing. This is why I decided to have an opening screen showing game instructions, username entry and difficulty selection, instead of trying to squish it all onto a small screen, which would negatively affect the end-user. See the before and after screenshots below.

* **Added a progress bar to show the player how far through the level they are on.** Before, the user would have to look at text showing them a score, which can be impractical if the user is playing the game and does not want to lose a life. This progress bar is a good representation of how far the player is through the current level for more visual players or if they want to quickly know how much longer it is until the next level.

* **Added the surfer to be able to move up and down, not just left and right as shown in the tutorial.** One of the changes I made from the tutorial is allowing the player to move the surfer up and down, not just right and left. This is because it helps the player dodge the sharks for first-time players and will encourage them to play the game more in the future because they can get a higher score than if they were to not be able to move the surfer up and down. This is a good feature for the game and should help the players and make the game more achievable to gain a higher score.

* **Added splash text to show the status of the game.** I also added splash text, which is to show the user the status of the game and what is happening. For example, the splash text will appear for a few seconds telling the user that they have lost a life. This is a better alternative to the user having to look over at the side of the game to realise that they only have one life left. This splash text will make the player play differently as they will realise things like their life count, level count, etc is changing and help make the game for 'fun' for the end-user.

* **Changed the direction that the sharks come onto the panel from.** I originally was going to have the sharks come down from the top of the panel, however, to comply with the assessment criteria and make the game more user-friendly, I have decided to make the sharks appear from the left side of the panel and travel to the right.

* **Edited the background of the panel.** I had originally decided that I would make the panel have an ocean background image, however good quality, copyright images were hard to find and when I did find a good image, the blue sharks did not contrast well with the blue waves, therefore I decided to make the panel background colour white, so that the sharks, bottle and surfer all contrast well, to make the game more functional so the user can see the incoming sharks, despite the game not being as realistic for the end-user. See the before and after screenshots of the game below.

* **Added a game countdown to show when it starts.** Originally, when a difficulty button was pressed, the game would instantly start, however, I believed that it would lead to a diminished user experience, therefore I decided to add a 3-second countdown to give the player warning to get ready because the game is about to start. This change will lead to an increased user experience as they don't lose a life because they were not ready for the game to start. 

[Video of the finished game](https://drive.google.com/file/d/1fxTGD7Q77euMuhicuRb6ILEDV-jBWCNt/view?usp=sharing)

**Opening screen before image:**
![](https://github.com/josh025/Computer-Science-Programming-Internal/blob/master/photos/beforeinstructions.PNG?raw=true)

**Opening screen after image:**
![](https://github.com/josh025/Computer-Science-Programming-Internal/blob/master/photos/afterinstructions.PNG?raw=true)

**Background of the panel before image:**
![](https://github.com/josh025/Computer-Science-Programming-Internal/blob/master/photos/beforebackground.PNG?raw=true)

**Background of the panel after image:**
![](https://github.com/josh025/Computer-Science-Programming-Internal/blob/master/photos/afterbackground.PNG?raw=true)