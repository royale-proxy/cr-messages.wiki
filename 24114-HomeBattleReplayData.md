## avatar1
Describes player 1

1. accountID.lo accountId low bits
2. accountID.hi accountId high bits
3. expPoints Experience points on current level
4. expLevel Experience level

## deck1
Player 1 cards.

1. **t** unknown
2. **c** number of cards player has
3. **d** card type
4. **newu** unknown
5. **rcnt** unknown

## evt
User events on the dashboard. Buttons pressed on the 4 slots or emote will generate a evt block.

1. **id_hi** accountId high bits
2. **id_lo** accountId low bits
3. **params**
    - **1** slot 1 pressed
    - **2** slot 2 pressed
    - **3** slot 3 pressed
    - **4** slot 4 pressed
    - **17** thumbs up
    - **18** mad face
    - **19** sad face
4. **type** Type of dashboard button pressed
    - **1** card select
    - **3** emote select
