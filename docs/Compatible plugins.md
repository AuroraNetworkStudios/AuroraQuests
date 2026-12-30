---
order: 13
---

# Compatible plugins

List of plugins that are compatible in any way

### [**AuroraLevels**](https://auroramc.gg/downloads/auroralevels)

- For task types: `GAIN_AURORA_LEVEL` and `GAIN_AURORA_XP`
- For `levels_xp` rewards to work

### [**LuckPerms**](https://luckperms.net/)

- For Permission rewards to work
- You can also define LuckPerms registered contexts for the reward permissions

### [**PlaceholderAPI**](https://www.spigotmc.org/resources/placeholderapi.6245/)

- You can use some PAPI placeholders that the plugin provides. See here: [Placeholders](Placeholders.md)
- There is also a PLACEHOLDER objective you can use.

### [**WorldGuard**](https://dev.bukkit.org/projects/worldguard)

- You can allow/deny quest progression for players with the `aurora-quests-progress` flag. By default, it is allowed. WorldGuard is also supported in the ENTER_REGION objective.

### [**AuraSkills**](https://aurelium.dev/auraskills)

- For task types: `GAIN_AURASKILLS_XP`
- For `auraskills_stat` and `auraskills_xp` rewards to work
- Give AuraSkills stats as rewards and use stat symbols and names as placeholders directly from AuraSkills as you configured
- If you want to balance the reward stats later on, the plugin will automatically correct bonus player stats for you after you change the config.

### [**MythicLib/MMOItems (MMOLib)**](https://www.spigotmc.org/resources/mmolib-mythiclib.90306/)

- For `mmo_stat` reward to work
- Give MythicLib stats as rewards
- If you want to balance the reward stats later on, the plugin will automatically correct bonus player stats for you after you change the config.
- Everywhere you need to define an item, you can use the item id from this plugin like `mmoitems:type:id`

### [**Mythic(Mobs)**](https://mythiccraft.io/)

- For task types: `KILL_MOB`
- For `mythic_stat` reward to work
- Give Mythic stats as rewards and use stat names and tooltips as placeholders directly from MythicMobs as you configured
- If you want to balance the reward stats later on, the plugin will automatically correct bonus player stats for you after you change the config.
- Everywhere you need to define an item, you can use the item id from this plugin like `mythicmobs:item_id`

### **[Citizens](https://www.spigotmc.org/resources/citizens.13811/)/[FancyNPCs](https://modrinth.com/plugin/fancynpcs)/[Adyeshach](https://github.com/TabooLib/adyeshach)/[ZNPCsPlus](https://www.spigotmc.org/resources/znpcsplus.109380/)/ZNPCs (ServersNPC)**

- For task types: `INTERACT_NPC`
- ZNPCsPlus and FancyNPCs are only properly supported in 2.0+
- Each NPC plugin has its own id format: `citizens:id`, `fancynpcs:name`, `adyeshach:id`, `znpcsplus:name`, `znpcs:name`

### [**CustomFishing**](https://polymart.org/resource/customfishing.2723)

- For the `FISH` task type (match CustomFishing fish via `customfishing:fish_id`)
- Everywhere you need to define an item, you can use the item id from this plugin like `customfishing:item_id`

### [**EconomyShopGUI (or premium)**](https://www.spigotmc.org/resources/economyshopgui.69927/)

- For task types: `SELL_WORTH` , `BUY_WORTH` , `BUY` , `SELL`

### [**ShopGUI+**](https://www.spigotmc.org/resources/shopgui-1-8-1-21.6515/)

- For task types: `SELL_WORTH` , `BUY_WORTH` , `BUY` , `SELL`

### [**ExcellentShop**](https://www.spigotmc.org/resources/excellentshop-%E2%AD%90-4-in-1-multi-currency-shop-chest-shop-overhaul.50696/)

- For task types: `SELL_WORTH` , `BUY_WORTH`

### [**Shopkeepers**](https://www.spigotmc.org/resources/shopkeepers.80756/)

- For task types: `INTERACT_SHOPKEEPER` and `TRADE_SHOPKEEPER`

### [**SuperiorSkyblock2**](https://www.spigotmc.org/resources/superiorskyblock2.73258/)

- For task types: `JOIN_ISLAND`, `REACH_ISLAND_LEVEL`, `REACH_ISLAND_WORTH` and `UPGRADE_ISLAND`
- These island tasks are team based — progression is shared across every member of the island.

### [**MythicDungeons**](https://mythiccraft.io/index.php?resources/mythicdungeons.2/)

- For the `COMPLETE_DUNGEON` task type (supports filtering by dungeon id and difficulty)

### **[Nexo](https://polymart.org/product/6901/nexo) (2.0+)**

- Integrates into `BLOCK_BREAK, BLOCK_PLACE, BLOCK_LOOT` task with namespace `nexo` . Works with Nexo string/chorus/note blocks.

### **[EcoItems](https://www.spigotmc.org/resources/ecoitems-%E2%AD%95-create-custom-items-%E2%9C%85-weapons-armors-tools-charms-%E2%9C%A8-item-levels-rarities.94601/), [EcoArmor](https://www.spigotmc.org/resources/ecoarmor-%E2%AD%95-create-custom-armor-%E2%9C%85-premade-sets-%E2%9C%A8-upgrades-crafting-custom-textures.88246/), [Talismans](https://www.spigotmc.org/resources/talismans-%E2%AD%95-create-custom-talismans-%E2%9C%85-powerful-passive-effects-%E2%9C%A8-talisman-bag-levels.87377/), [EcoScrolls](https://www.spigotmc.org/resources/ecoscrolls-%E2%AD%95-create-item-modifiers-%E2%9C%85-gui-prices-drag-and-drop-%E2%9C%A8-custom-item-support.118132/) etc.**

- Everywhere you need to define an item, you can use the item ids from these plugins like `eco:ecoitems:grappling_hook` for example.