Here you can find a description of supported commands, how to use them, and expected responses.

# Slash commands
## /add-cards
This command lets you add cards to the list of cards you want other people to trade to you (so cards you need). Responses are ephemeral (only visible to the user who called the command) so they don't spam channels they're called in.

#### Constraints
You can add up to 10 cards at a time, and must add a minimum of one (1) card each time you use this command.

#### Autocomplete
For each card "input" option, you can start typing the name of the card you want (like "sha" for "Shaymin") and a list of matching cards will appear. You should select one of these options rather than typing your own, or the command will not add the card.

#### Multiple copies of a card
If you want to add multiple copies of the same card, you must add them separately, i.e. first-card would be "Burmy from TL ♦️" and second-card would be "Burmy from TL ♦️" to add two copies of this card to your list.

#### Error states
If you attempt to add a card to your list that doesn't exist or was mistyped, the command will let you know in the response.

## /remove-cards
This command lets you remove cards from the list of cards you want other people to trade to you (so cards you no longer need). Responses are ephemeral (only visible to the user who called the command) so they don't spam channels they're called in.

#### Constraints
You can remove up to 10 cards at a time, and must remove a minimum of one (1) card each time you use this command.

#### Autocomplete
For each card "input" option, you can start typing the name of the card you want (like "sha" for "Shaymin") and a list of matching cards will appear. You should select one of these options rather than typing your own, or the command will not remove the card.

#### Multiple copies of a card
If you want to remove multiple copies of the same card, you must remove them separately, i.e. first-card would be "Burmy from TL ♦️" and second-card would be "Burmy from TL ♦️" to remove two copies of this card from your list.

#### Error states
If you attempt to remove a card from your list that was never in your list or remove more copies of a card than were in your list, the command will let you know in the response.

## /get-cards
This command returns the list of cards you want other users to trade to you. Each card has a link to an image of the card. Response is visible to anyone in the channel where the command was called.

#### Filtering
You can optionally filter the list based on rarity (1-5, 1 being ♦️, 2 being ♦️♦️, etc., and 5 being ⭐) or on card set (i.e. Triumphant Light). You can only pick one rarity and/or one set, so you can show all ⭐ cards you want from Genetic Apex, but not all ♦️ and ♦️♦️ cards. The default filtering is all rarities and all card sets if you do not choose an option for either.

#### Target
You can request to see another user's list of desired trade cards by typing their handle (using "@") in the "target" option.