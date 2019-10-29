Because of how Hats works, each hat item is defined in 2 loot tables:
* The normal hat item when its not on anyones head: `hats:hat/<the_hat>`
* The special hat item when its on someones head: `hats:hat_on_head/<the_hat>`

To obtain them you have to use the `/loot` command.<br>
Here are the basic usages and some examples:

### Give hat to an entity
Command: `/loot give @s loot hats:/hat/<desired_hat>`

### Equip Entity with a hat
Command: `/loot replace entity @s armor.head loot hats:hat_on_head/<desired_hat>`<br>
Because of how Hats works, you HAVE TO USE the second loot table variant (hat_on_hat) if you want to equip a hat

### Spawn hat item
Command: `/loot spawn <position> loot hats:hat/<desired_hat>`

### Insert hat into Container
Command: `/loot insert <container_pos> loot hats:hat/<desired_hat>`

### Examples:
* **Equip Zombie with hat**:<br>
Command: `/loot replace entity @e[type=minecraft:zombie,sort=nearest,limit=1] armor.head loot hats:hat_on_head/accessories/alex_mask`<br>
As already mentioned you HAVE TO USE the second loot table variant (hat_on_head) when equipping a hat
* **Insert hat item into chest you're standing on**:<br>
Command: `/loot insert ~ ~ ~ loot hats:hat/accessories/alex_mask`