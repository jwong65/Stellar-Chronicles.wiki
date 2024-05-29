### 5/26/24 
First page written. Currently the application has a start page with two buttons. One button does not do anything, second button brings the user to the tutorial section. As of this page current functionality are as follows: 

1. Deck with the number of cards being counted. 
2. Player's hand that is populated with placeholder cards, cards are added via the deck. 
3. The cards all have the same animation on it with varying effects such as doing damage, healing or taking damage (these are used to test the health functions). 
4. Game board is filled with two possible enemies that are used for testing, no functionality yet. Directed from the back-end with an animation that can be utilized for multiple different sprites counts.  
5. Player's health is shown near the health. Previous build allowed for testing where the player's health can be reduced or restored.
6. A drawer is also developed that will show the player cards that they have already used, this is not styled and am considering making it a separate component to prevent the Game Interface file from getting too large.
7. Hovering over the cards will show relevant information from the card, currently not styled but it's functional.

Current blocker and issue to work on : Selected Card is highlighted blue on click but does not work across browsers. Card functionality is currently disabled but needs to be developed where you can select card and then the enemy.
    

### 5/29/24 
Application has been updated to have a modal that will appear when the user presses the select a card button. This is to circumvent the issue with the onClick function of clicking the card elements. Modal will display the current hand and when selecting a card it will highlight the card in a blue outline.

If the user presses the button again, the modal will open and it will also tell you the current selected card. Current task is to have the selected enemy and then work reapplying the functionality of the cards function.
***