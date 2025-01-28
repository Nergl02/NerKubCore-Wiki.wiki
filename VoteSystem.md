### Rewards
***

In this rewards.yml file, you can easily edit the rewards. You can also create new categories with their own permissions! Simply copy the VIP category and customize it to your needs.

You can also add more items; just copy the part of the code related to items, and then you can start adding their own names using name: "". You can also add enchantments and specify their levels using level:.

You can do the same with commands; simply add a new one. The placeholder %player% returns the nickname of the player who voted.

```
rewards:
  default:
    permission: "" # Leave empty, as this is the default category
    coins: 500
    xp: 3 # in Levels
    items:
      - material: DIAMOND
        amount: 1
      - material: IRON_SWORD
        name: "&6Vote sword"
        amount: 1
      - material: IRON_INGOT
        amount: 3
    commands:
      - "gmc %player%"
    player-message: "&dThank you for voting! You received 1 Diamond, 500$, and 3 XP levels!"
    broadcast-message: "&aPlayer &e%player% &ahas voted for our server! Do not forget to vote for us - use &e/vote&a."

  vip:
    permission: "nkc.vote.vip"
    coins: 1000
    xp: 5
    items:
      - material: DIAMOND
        amount: 3
      - material: IRON_SWORD
        name: "&6Vote VIP Sword"
        enchantments:
          - type: SHARPNESS
            level: 3
          - type: UNBREAKING
            level: 3
        amount: 1
    commands:
      - "give %player% coal 5"
    player-message: "&dThank you for voting! You received 3 Diamonds, 1000$, and 5 XP levels!"
    broadcast-message: "&aPlayer &e%player% &ahas voted for our server! Do not forget to vote for us - use &e/vote&a."
```

### Cumulative Rewards
***

### VoteParty
***
