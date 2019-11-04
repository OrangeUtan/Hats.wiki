### Requirements:
Entity has to be able to wear a hat (e.g. ArmorStand, Zombie, Husk, Skeleton, ...)

### Equip hat on head
Command: `/loot replace entity <entity> armor.head loot hats:hat_on_head/<desired_hat>`<br>
Where `<entity>` can be an entity selector (i.e. `@e[...]`) or an entity id (e.g. `f41f7731-7aa9-4319-8a1f-1b683f87c51f`).<br>
Because of how Hats works, you HAVE TO USE the loot table subfolder "hat_on_hat" if you want to equip a hat.

### Give hat
Similar to equiping, only small change to the `/loot` command.<br>
Command: `/loot give <entity> loot hats:hat_on_head/<desired_hat>`