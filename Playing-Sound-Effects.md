This page presents some technical details about playing sound effects on the [[stage scene|stage]].

## General information
During the [[stage|stage]], playing sound required unconventional approach because some of them have to be temporarily or permamently muted under specific conditions.

First of all, the manager controlling sound effects generates several sound "channels" (empty game objects with the "Audio Source" component attached). The first one is specifically made for **sounds about the player standing still** (idle) **and moving**. Cases of handling two players on the map at once are handled in separate controller. Next sound channels serve as "slots" for playing the rest of sounds such as robot explosion or destroying tiles.

If specific sound is given to the manager to play, the manager selects the first free sound channel which is not playing any sound at the moment. Then, the same sound is played from this channel. If there is no any free channel to select, then playing sound is cancelled.

When the [[stage|stage]] begins, all the sounds are muted until **the music stops playing**.

## Specific conditions of playing the player robot movement sound effects
The following table presents specific conditions for the sound effects about the player robots movement:
<table border="1" cellspacing="0" cellpadding="5">
  <tr>
    <th>Sound effect</th>
    <th>Conditions</th>
    <th>When is temporarily/permanently muted?</th>
  </tr>
  <tr>
    <td style="text-align:center;">Player robot idle</td>
    <td>When all the players are standing still, the game is running and at least one enemy has to be destroyed (on the map or waiting to spawn in queue).</td>
    <td rowspan="2" style="text-align:center;">When collected a bonus (temporarily), gained new life (temporarily) or the game is over (permanently).</td>
  </tr>
  <tr>
    <td style="text-align:center;">Player robot movement</td>
    <td>When any of the players is moving and the game is running.</td>
  </tr>
</table>