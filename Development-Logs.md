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

### 5/31/24
Found issue with Card component, was not properly passing the type of the card for the handleCardClick functionality. Resolved blocker where damage was not showing properly in the interface after selecting a card. selectedCard model updated so that when clicking on the card it will properly respond with the selectedCard being highlighted and then allowed you to select an enemy to use 'Damage' type cards. This works when selecting a card via clicking on it or using the modal to select the card.

Fixed issue with onClick not properly working on the selection of the enemy. There is still an issue where selecting the card is not possible on Chrome browsers and Edge browsers.

Added maximumHealth to the enemy so there the user can see how much health they are taking away from the enemy through the visual of the health bar. Considering whether or not to display the maximum health in the component as there may be cards that are going to do damage dependent on the enemies starting health.

Currently trying to resolve handleCardUse and other card types that are not damage based. Considering making a separate file for the functionality of the cards.

### 6/19/24
Issue with handleCardUse was brought to a utility folder to handle both healing cards and handle self-damage cards. There might be a different type that allows for multiple different effects so it is left open to card.type declaration. Both utility functions set the selectedCard to null that way it will not show a selectedCard for one that has already been used. 

There is an issue with the selection of one section. When the player is at maximumHealth and selects the healing card it uses it up. The intended response is that the card will be selected but cannot be used. This will need to be fixed, but the functionality works as if the player is at a deficit health that is less than the maximumHealth then the player will be brought back to maximumHealth and not past it. 

handleSelfDamage is done and the health is properly being displayed in the interface both when selecting the card from the menu or when you are clicking on it. In all cases when self-damage or heal is selected in the menu the card disappears and is put in the usedCards state. They can still be seen in the drawer, which is still not formatted so it looks odd. Currently the changes have not affected the other cards selection and doing damage to enemies. All cards continue to use the mana (even in the case of the unintended healing card, it is shown to be used in both card and mana).

Further fixes will include fixing the health intended response when player is at maximum health and leaving it a selected card. It should not be able to be used when selecting an enemy afterwards. A map will need to be created for the new game function and currently looking into how to save the progress of a player for the map.

### 6/21/24
Adjusted the path for the start game button. Applied a catch all route for the starting menu. When pressing the start game button on the starting menu it brings the user to the create route, which is the NewGame component. Grid has a gap of 3px to show that it's not uniform. startGame directory where this information and map will be stored as well as the styling.

Currently the NewGame component includes the Map component which for now is a grid of squares. I was debating on how to develop a linear path with multiple different choices. This is supposed to be a map where the user will be highlighted on the grid. Also considering whether to use click or keyboard actions, there needs to be a denial to allow skipping tiles. Unsure about how to bring up GameInterface with different information (enemy, deck, cards, health). Currently working on the functionality of the map before implementing the connectivity and information. 

***