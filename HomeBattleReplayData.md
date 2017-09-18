# HomeBattleReplayData 24114
20 ticks is 1 second. There is exactly 20 ticks between when card is used.

## battle

1. **tournament** Tournament card levels enforced
2. **avatar0**
3. **avatar1**
4. **deck0**
5. **deck1**
6. **location** location hosting the battle
7. **arena** prize chest from this arena

## avatar1
Describes player 1

1. **accountID.lo** accountId low bits
2. **accountID.hi** accountId high bits
3. **expPoints** Experience points on current level
4. **expLevel** Experience level

## deck1
Player 1 cards.

1. **t** unknown
2. **c** number of cards player has
3. **d** card type
4. **newu** unknown
5. **rcnt** unknown

## cmd
Battlefield events.

1. **idx** card index (0 based) played from player's deck. Valid values are 0 through 7.
2. **t** Time of event
3. **idLo** accountId low bits
4. **gid** card type
5. **idHi** accountId high bits
6. **py** y position deployed
7. **px** x position deployed
8. **t2** Time of card reveal

## evt
User events on the dashboard. Buttons pressed on the 4 slots or emote will generate a evt block.

1. **id_hi** accountId high bits
2. **id_lo** accountId low bits
3. **params**
    - **1** card type: slot 1 pressed
    - **2** card type: slot 2 pressed
    - **3** card type: slot 3 pressed
    - **4** card type: slot 4 pressed
    - **0** emote type: good luck
    - **1** emote type: "well played"
    - **2** emote type: "wow"
    - **3** emote type: "thanks"
    - **4** emote type: "good game"
    - **5** emote type: "oops"
    - **17** emote type: thumbs up
    - **18** emote type: mad face
    - **19** emote type: sad face
    - **20** emote type: happy face
4. **type** Type of dashboard button pressed
    - **1** card select
    - **3** emote select
5. **ticks** Time of event