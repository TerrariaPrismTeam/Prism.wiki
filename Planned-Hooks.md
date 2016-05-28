# Planned Hooks
I wanted to open discussion about all the functionality we want to expose to the user in Prism. Let's make our wishlist. I'm just starting off with some basics.

## ModDef
* void **OnLoad**()
* void **OnUnload**()
* void **OnAllModsLoaded**()
* void **Update**(_GameTime_ gt)
* KeyboardState **UpdateKeyboardState**(_KeyboardState_ input)

    `Main.keyState = Keyboard.GetState(); `

    `//Main.keyState = UpdateKeyboardState(Main.keyState);`

* MouseState **UpdateMouseState**(_MouseState_ input)

    `Main.mouseState = Mouse.GetState();    `

    `//Main.mouseState = UpdateMouseState(Main.mouseState);`

* void **LateUpdate**(_GameTime_ gt)
* void **PreDrawMain**()
 * void **PreDrawWorldBG**() //Sky/Background
 * void **PostDrawWorldBG**()
 * void **PreDrawWorldFG**() //Walls/Tiles
 * void **PostDrawWorldFG**()
 * void **PreDrawEntities**() //NPCs, players, etc; they're all kinda scattered everywhere so bleh
 * void **PostDrawEntities**()
 * void **PreDrawInterface**()
 * void **PostDrawInterface**()
 * void **PreDrawMapWindow**()
 * void **PostDrawMapWindow**()
 * void **PreDrawMapFullscreen**()
 * void **PostDrawMapFullscreen**()

* void **PostDrawMain**()    
      -> Put these (Pre- & PostDraw_) in a separate hook container?

## ItemBehaviour
* void **Draw**(_Player_ p)
* void **PreUpdate**(_Player_ p)
 * bool **PreUpdateControls**(_Player_ p) //**True**: update controls, **False**: don't update them
 * void **PostUpdateControls**(_Player_ p)
 * void **PreChatNPC**(_Player_ p)
* void **PostUpdate**(_Player_ p)
* bool? **OnEquip**(_Player_ p, _Item_ equip) //**True**: equip, **False**: don't equip, **null**: let vanilla handle
* bool? **OnUnequip**(_Player_ p, _Item_ equip) //**True**: unequip, **False**: leave thing equipped, **null**: let vanilla handle
* bool? **OnPickup**(_Player_ p, _Item_ stack) //**True**: Item goes into inv, **False**: it doesn't, **null**: vanilla
* bool? **OnUse**(_Player_ p, _Item_ item) //Same thing lmao
* bool? **PreShoot**(_Player_ p, _Item_ item, _ProjectileRef_ proj, _Vector2_ pos, _Vector2_ vel, _int_ dmg, _float_ kb, _int_ crit) // I think those were the correct params
* bool? **OnBuy**(_Player_ p, _NpcDef_ npc, int npcShop, Item item)
* bool? **OnCraft**(_Player_ p, _Recipe_ r) //To get the item, _r.createItem_
* bool? **PreReforge**(_Player_ p, _Item_ item)
* void **PostRefoge**(_Player_ p, _Item_ item)
* bool? **OnHitPlayer**(_Player_ plr, _Player_ target, **out** _int_ dmg, **out** _float_ knockback)
* bool? **OnHitNPC**(_Player_ plr, _NPC_ target, **out** _int_ dmg, **out** _float_ knockback)