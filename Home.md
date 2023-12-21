# Using the system
This page attempts to describe how to use the Paranoia system for FoundryVTT.

## Making skill checks
To roll a skill check, open the character sheet and click on the name of a skill. Injuries automatically modify the NODE value. You may manually adjust the NODE value or change the stat/skill combo to be anything desired. Clicking the re-roll button will automatically spend 1 moxie to re-roll with the same NODE.

![NVIDIA_Share_2023-09-15_16-56-26](https://github.com/wrycu/paranoia/assets/4709746/4c9f5382-fc2e-4e10-8e45-02829d3dd72e)

## Playing cards
To play a card, right click it and select "play card." This sends a message with the card details and performs game state housekeeping. Note that you can also send a card to the bottom of its deck with this right click menu.

![NVIDIA_Share_2023-09-15_16-58-58](https://github.com/wrycu/paranoia/assets/4709746/d04e6edd-ed1e-4356-8db3-a17ec7fbe65e)

## Using mutant powers
To use a mutant power, right click it and select "activate." This will send a whisper and audio cue to the GM stating that you have begun to activate a power. You then have a chance to specify the number of moxie points you want to spend and describe what you want to do with it. The moxie points will be automatically spent and both fields will be whispered to the GM.

![NVIDIA_Share_2023-09-15_17-03-28](https://github.com/wrycu/paranoia/assets/4709746/33ee61c8-b3b3-4ded-bde8-d0df8999e771)

## Combat
The standard Initiative rules are assumed to be in use for this system. This means that players will have a chance to bluff for their activation. 

### Starting combat

Select any number of tokens, add them to the combat, and start it. This should open the initiative tracker.

![NVIDIA_Share_2023-09-15_17-25-29](https://github.com/wrycu/paranoia/assets/4709746/769bcdbd-0b06-4afe-8e84-0c70864cb3a8)

**NOTE**: Players must be configured as the owner of their token for it to show up.


### Selecting a card
Players will be presented with a summary view of all of their cards and prompted to select a card. Players can see if each other have selected a card or not, while the GM can see every selected card.

![NVIDIA_Share_2023-09-15_17-30-32](https://github.com/wrycu/paranoia/assets/4709746/bb05cf31-6f78-40a4-b699-8f7a58f6efe3)

### Fight!
Once ready, the GM may select "Next Combat Phase" to move to the initiative phase. The GM counts down from 10, clicking "next slot" each time to advance the slot selection. Players have a button to claim the slot as theirs. They may also challenge another player's claim. Challenges are automatically resolved. Once all slots have been passed, the "next Combat Phase" button becomes active for the GM to return to card selection.

![firefox_2023-09-15_17-31-21](https://github.com/wrycu/paranoia/assets/4709746/7a3ba49a-d357-400f-907a-897eeb98b1d2)

![NVIDIA_Share_2023-09-15_17-32-56](https://github.com/wrycu/paranoia/assets/4709746/d2881ab4-bd87-4b9a-bf42-35b66b4d61fe)


## Custom Skills
These are not supported at the moment.

# Important Notes
Paranoia is intended to be played with a deck of cards. Foundry's implementation does not work super well with this - at least not without a lot of hacking I didn't want to do. As such, every item in the game has a card created for it and placed into a deck for that type of cards, but these are distinct entities. 

Key notes about this:
* Because of how cards are used in this system, cards should be created as items, not as Cards. This means you should manage your cards in the `items` tab, not the `card stacks` tab
* You should not need to know about this, but the state can get a bit funky
* Players or GMs may draw/deal from a "deck of cards" whose state is automatically maintained
* There are three decks for every type of card
    * `Action Card Deck` contains a list of every card
    * `Action Card Held` contains a list of every card in any Troubleshooter inventory
    * `Action Card Discard` contains a list of cards played or discarded by Troubleshooters. These are shuffled back into the main deck if the main deck is emptied (as you'd do with a physical copy of the cards)
* Card state is automatically maintained and is re-checked on GM load. If thinks get out of sync, reloading should fix it
* Players cannot see the decks - the tab is hidden for them
* Players are configured as owners of decks so that they can update the state when they e.g. draw/play cards
* Renaming items will break the card state, as the two are not hard linked. If this occurs, having everyone reload should fix it (though players cannot edit the names to limit the likelihood of it happening)
* As the GM, you can see a special field on all items called `exclude from decks`. Checking this will prevent a card from being created for that item, meaning it will not be made eligible to be drawn by/dealt to players. This allows you to create one-off items without worrying about them being drawn by someone down the line
