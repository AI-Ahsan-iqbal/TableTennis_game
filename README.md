# Neon Table Tennis

Ek chhota sa 1-player table tennis game. Aap left side ke cyan bat se khelte hain aur samne green robot hai. Game ek hi HTML file mein hai, koi install ya build nahi chahiye.

Theme: Cyan + Black + Green neon.

## Features

- 1 player vs robot
- 3 difficulty levels: Easy, Normal, Hard
- Play/Pause button scoreboard ke center mein
- Space dabane par game start hota hai aur mouse cursor game ke andar lock ho jata hai
- Esc dabane par game pause hota hai aur cursor free ho jata hai
- Background music (synthwave style loop) aur goal sound effects, sab kuch code se banta hai, koi audio file nahi
- Sound On/Off button
- Neon grid wali table, asli jaisa net, bat jaisa paddle aur chamakdar ball
- Phone par bhi chalta hai (finger drag se paddle move hota hai)

## Kaise chalayein

1. `neon-table-tennis.html` file ko kisi bhi browser mein kholein (Chrome sab se achha hai).
2. Space dabayein ya Play button par click karein.

Pehli baar internet chahiye hoga, kyunki font (Chakra Petch aur Inter) Google Fonts se aata hai. Internet na ho to game chalega, bas font normal sa dikhega.

## Controls

| Kaam | Key / Action |
| --- | --- |
| Paddle upar-neeche | Mouse, finger drag, Up/Down arrow, ya W/S |
| Game start / Serve | Space, click ya tap |
| Pause | Esc ya Pause button |
| Resume | Space ya Play button |
| Difficulty badalna | 1 = Easy, 2 = Normal, 3 = Hard (naya match shuru ho jata hai) |
| Naya match | New game button |
| Music/sound band karna | Sound button |

Tab badalne par game khud pause ho jata hai.

## Rules

- Jo pehle 11 points banaye aur 2 points se aage ho, wo jeet jata hai.
- Pehli serve aapki hoti hai. Har 2 points ke baad serve badalti hai. 10-10 ke baad har point par badalti hai.
- Ball ko apne paddle ke beech mein maarenge to seedha jayegi, kinare se maarenge to tirchi.
- Har hit par ball thodi tez hoti jati hai, ek had tak.

## Difficulty

| Level | Robot ki speed | Ball ki shuruaati speed | Robot ka tareeqa |
| --- | --- | --- | --- |
| Easy | 3.3 | 5.0 | Aadhi table ke baad ball ko dekhta hai, kaafi galtiyan karta hai |
| Normal | 5.2 | 6.0 | Ball ke peeche chalta hai, kabhi kabhi galti karta hai |
| Hard | 7.6 | 7.0 | Ball ka raasta pehle se andaza lagata hai, bahut kam galti karta hai |

## Code mein badlav

Saara code `neon-table-tennis.html` ke andar `<script>` mein hai. Kuch aasaan jagahen:

- `LV` : teeno difficulty ki settings (robot speed, galti ka andaza, ball speed)
- `PH`, `PW`, `R` : paddle ki lambai, chaudai aur ball ka size
- `MAXS` : ball ki sab se zyada speed
- `CYAN`, `GREEN` : game ke do mukhya rang
- `drawTable()`, `paddle()`, `drawBall()` : table, bat aur ball ki drawing
- `schedule()` : background music ka pattern

## Technical baatein

- Sab kuch ek HTML file mein hai: HTML, CSS aur JavaScript.
- Game Canvas par bana hai.
- Music aur sounds Web Audio API se banti hain.
- Cursor lock ke liye Pointer Lock API use hui hai. Agar browser use block kare to game normal mouse se chalta rahega.
- Koi library ya framework use nahi hua.

## Maloom masle

- Phone par cursor lock nahi hota, wahan finger drag se khelein.
- Browser Esc dabane par pointer lock khud chhod deta hai, isi liye Esc se pause hota hai.
- Music pehli Space ya click ke baad hi shuru hoti hai, kyunki browser pehle se awaz chalne nahi deta.
