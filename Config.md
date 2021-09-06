Below you will find example config(s).

### Config

<details>
  <summary>Default config text with explanatory comments</summary>

```yaml

database: # The SQL database information
    pool-name: ReforgedBingo
    ip: localhost
    port: 3306
    username: admin
    password: password
    database: servername
maximum-evolution: 1 # Maximum evolutions allowed per species (0 for only that type)
blacklisted-spawns: ["Chatot"] # Blocked pokemon from being added to bingocards
slot-complete-rewards: ["give %player% diamond 1"] # Rewards for catching a single pokemon
line-complete-rewards: ["give %player% diamond 2"] # Rewards for completing an entire line
card-complete-rewards: ["give %player% diamond 3"] # Rewards for completing the whole card

```

</details>

<details>
  <summary>Default config text</summary>

```yaml
database:
    pool-name: ReforgedBingo
    ip: localhost
    port: 3306
    username: admin
    password: password
    database: servername
maximum-evolution: 1
blacklisted-spawns: ["Chatot"]
slot-complete-rewards: ["give %player% diamond 1"]
line-complete-rewards: ["give %player% diamond 2"]
card-complete-rewards: ["give %player% diamond 3"]


```

</details>

### Locale

<details>
  <summary>Default locale text with explanatory comments</summary>

```yaml
# Message to send when the card is reset
card-reset: |-
    &e&l(!) &eYour bingo card was just reset!
    &7You have 24 hours to complete it. Good luck!
# Message to send when a slot is completed
slot-complete-message: '&e&l(!) &eWell done, you just completed a slot on your bingo
    card!'
# Message to send when a line is completed
line-complete-message: '&e&l(!) &eWell done, you just completed a line on your bingo
    card!'
# Message to send when the card is completed
card-complete-message: '&e&l(!) &eWell done, your entire bingo card!'
help-info: # GUI text
- ''
- '&eWhat is bingo?'
- '&7Each day you will get a new set of 27 pokemon'
- '&7on your bingo card that you must find and catch'
- '&7in order to receive the bingo card''s rewards.'
- ''
- '&eWhat are the rewards?'
- '&7For each pokemon you complete on the bingo card'
- '&7you will receive a random reward. Then for each'
- '&7line of the bingo card you complete you''ll get'
- '&7another random reward. Finally, if you complete'
- '&7the entire bingo card you will receive yet another'
- '&7random, but better, reward.'
- ''
- '&eWhat if I have two of the same pokemon?'
- '&7You simply just have to find and catch that pokemon twice.'

```

</details>

<details>
  <summary>Default locale text</summary>

```yaml
card-reset: |-
    &e&l(!) &eYour bingo card was just reset!
    &7You have 24 hours to complete it. Good luck!
slot-complete-message: '&e&l(!) &eWell done, you just completed a slot on your bingo
    card!'
line-complete-message: '&e&l(!) &eWell done, you just completed a line on your bingo
    card!'
card-complete-message: '&e&l(!) &eWell done, your entire bingo card!'
help-info:
- ''
- '&eWhat is bingo?'
- '&7Each day you will get a new set of 27 pokemon'
- '&7on your bingo card that you must find and catch'
- '&7in order to receive the bingo card''s rewards.'
- ''
- '&eWhat are the rewards?'
- '&7For each pokemon you complete on the bingo card'
- '&7you will receive a random reward. Then for each'
- '&7line of the bingo card you complete you''ll get'
- '&7another random reward. Finally, if you complete'
- '&7the entire bingo card you will receive yet another'
- '&7random, but better, reward.'
- ''
- '&eWhat if I have two of the same pokemon?'
- '&7You simply just have to find and catch that pokemon twice.'


```

</details>