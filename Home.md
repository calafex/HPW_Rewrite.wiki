# Spells and skins API
You can find spell examples [here](https://github.com/Ayditor/HPW_Rewrite/tree/master/lua/hpwrewrite/spells)<br>
And skin examples [here](https://github.com/Ayditor/HPW_Rewrite/tree/master/lua/hpwrewrite/skins)

If you want to make wand based skin, try to use [these animation files ](https://github.com/ProfessorBear/Wand/tree/master/wandfiles) _(broken link)_

In functions you're able to use _self_<br>
Be careful, saved data in _self_ on clientside can be lost easily!

I hope this helps<br>
[Short version](https://github.com/Ayditor/HPW_Rewrite/blob/master/spellapi.txt)

## Functions
Reference
* All functions except marked as _clientside_ or _shared_ are serverside!
* _self_ - in your spell table you can use this. Except everything below it contains _self.Owner_ if exists and _Name_
* _wand_ - player's wand weapon entity, it must be always valid
* _spell_ - spell entity
* _ply_ - player

***
_Misc_<br>

**NodeDraw(nodeReference, x, y, radius)** _clientside_<br>
When the node is drawing in the spelltree, return true to override default drawing

**NodeDrawOpti(nodeReference, x, y, radius)** _clientside_<br>
Optimized version (will stop drawing when not seeing), return true to override default drawing

**NodeEdgeDraw(parentNodeReference, parentX, parentY, childNodeReference, childX, childY, radius)** _clientside_<br>
This function calls for every child of the node, return true to override default drawing

**NodeEdgeToParentDraw(childNodeReference, childX, childY, parentNodeReference, parentX, parentY, radius)** _clientside_<br>
From the child to the parent edge

**FightingEffect(numPoints, points)** _clientside_<br>
This draw function is being called when you're fighting. Requires _Fightable = true_

***
_Main stuff_<br>

**DrawMagicSprite(wand, vm, spriteBone)** _clientside_<br>
When that sprite on the end of the wand is being drawn

**PostDrawViewModel(wand, vm)** _clientside_<br>
When view model is being drawn

**DrawWorldModel(wand)** _clientside_<br>
When world model is being drawn

**GetAnimations(wand)**<br>
Return animation enum to override fire animation event

**Think(wand)** _shared_<br>
This function is being called when wand's current spell is this spell

**OnHolster(wand)**<br>
When player changes current spell / skin from your spell / skin

**OnSelect(wand) return true or false**<br>
False will block spell selection

**PreFire(wand) return true or false**<br>
Being called before you cast a spell, returning false will block spell casting

**OnFire(wand) return true or false**<br>
True will spawn a spell entity - entity_hpwand_flyingspell. Skin can have OnFire function too, but skin doesn't spawn spells. This function can be in _shared_ realm if you set _UseClientsideOnFire_ to true

**OnWandHolster(wand)**<br>
When player is changing his current weapon

***
_Learning stuff_<br>

**OnStartLearn(ply) return true or false** _shared_<br>
Being called before player starts learning your spell. False will block it

**OnPreLearn(ply) return true or false**<br>
Being called before learning process being finished. False will block it and player won't learn the spell

**OnPostLearn(ply)** _shared_<br>
After learning

**OnStopLearn(ply)** _shared_<br>
If player has stopped learning spell

***
_Receiving, losing stuff_<br>

**OnSpellGiven(ply) return true or false** _shared_<br>
When [PlayerGiveSpell](https://github.com/ProfessorBear/Wand/search?utf8=%E2%9C%93&q=PlayerGiveSpell&type=Code) called. Return true to allow player get this spell

**OnSpellRemoved(ply)** _shared_<br>
When [PlayerRemoveSpell](https://github.com/ProfessorBear/Wand/search?utf8=%E2%9C%93&q=PlayerRemoveSpell&type=Code) called

***
_Some entity stuff_<br>
_Be careful when you're trying to do something with spell.Owner_<br>

**OnSpellSpawned(wand, spell)**<br>
After spell entity spawned

**PhysicsThink(spell)**<br>
Physics of flying spell; return angForce Vector, force Vector, shouldOverride bool

**OnCollide(spell, data, physobj)**<br>
When spell entity collides with something, return true to override default collision function<br>
_Please don't use more than data.HitEntity, data.HitPos, data.Speed, data.HitNormal in the data table_<br>

**OnDataReceived(spell)** _clientside_<br>
Being called when all networked stuff has initialized on clientside

**Draw(spell)** _clientside_<br>
Spell entity draw function

**SpellThink(spell)** _shared_<br>
Think of spell entity

**OnRemove(spell)** _shared_<br>
When spell entity is about to remove

***
_Here are functions that only exist in skin table_<br>

**GetCastSound(wand) return soundPath, shouldOverride**<br>
Overrides spellcast sound

**PreSkinSelect(wand) return true or false**<br>
Return false to block skin choosing

**OnSkinSelect(wand)**<br>
When skin has been chosen

**OnSkinHolster(wand)**<br>
When skin has been changed from this skin

**GetSpellPosition(wand, oldpos)**<br>
Return Vector to override spell entity position

***
## Variables
**Base**<br>
Put a name of a spell / skin that you want your spell / skin to be copied from

**BaseClass**<br>
Exists when you have Base spell

**PhysObjRadius**<br>
Overrides spell's physics sphere radius

**AnimSpeedCoef**<br>
Overrides animation speed by multiplying it's default playtime by this value

**WhatToSay**<br>
Override spell casting chat expression

**UseClientsideOnFire**<br>
Changing it to true will enable OnFire function existance on clientside

**ClientsideOnFireShouldBroadcast**<br>
Should clientside OnFire function be sended to everyone? UseClientsideOnFire required

**FlyEffect**<br>
PCF effect name, don't fill if you don't use pcf effects

**ImpactEffect**<br>
PCF effect name, impact effect

**CanSelfCast**<br>
Can your spell be casted on yourself? True by default

**ShouldReverseSelfCast**<br>
If it's true, it will enable reversed self-cast key: when you're not holding self-cast key you will cast spell on yourself

**DoSelfCastAnim**<br>
Do self cast animation on self cast event

**LearnTime**<br>
Learning time in seconds

**ForceAnim**<br>
Array of ACT_VM enums

**ApplyDelay**<br>
How many time we have to wait before casting spell? Calculates like AnimationDelay * ApplyDelay, so 1 means full animation event

**AccuracyDecreaseVal**<br>
How many accuracy points your spell should take? (Value between 0 and 1)

**DoSparks**<br>
Makes sparks at the end of the wand with SpriteColor color

**SparksLifeTime**<br>
Life time of the sparks (optional)

**ShouldSay**<br>
Bool value. If true, player will say spell name in chat

**ShowInSpawnmenu**<br>
Should spell be shown in spawnmenu?

**CreateEntity**<br>
Should we create spell book entity?

**InstantLearn**<br>
If you want to make your spell instant learnable leave true here

**ShouldCount**<br>
If false, it won't count it in (HpwRewrite.NumOfSpells or HpwRewrite.NumOfSkins) and PLAYER.HpwRewrite.NumOfSpells

**SecretSpell**<br>
If true, player won't be able to get this spell by learning, spell will be hidden

**AbsoluteSecret**<br>
Will be available only if you somehow got this spell

**DoCongrats**<br>
Should we congratulate player if he just got secret spell? Works only if SecretSpell is true

**Description**<br>
Description for your spell. Use [[]] instead of ""

**LeaveParticles**<br>
Should it leave your pcf FlyEffect or remove it in the moment when spell hit something? Use only to set it to true

**Models**<br>
Array of models for spell book

**NodeDependOn**<br>
Name of the spell that you want your spell node be depended on, makes your NodeOffset be local position of that spell. Useful when you're making a big pack of spells

**CalculateNodeOffset**<br>
Bool value. Will calculate offset depending on amount of nodes, will not work if there's a parent node. I recommend you to put this if you're making big pack of spells

**CalculationCoef**<br>
Number value. Multiplying calculated offset. Works only if CalculateNodeOffset is true

**NodeIntersectDist**<br>
Radius of the node

**NodeOffset**<br>
Vector value. It's quite necessary to put this

**OnlyWithSkin**<br>
Array of models. Make spell available only with these skins

**OnlyIfLearned**<br>
Array of spell names. Creates nodes relationship. Will block learning if these spells are not learned

**Fightable**<br>
Should we fight with someone? Fighting will start only if both collided spells has this flag. To make fighting effect use FightingEffect function

**SpriteColor**<br>
Color(r, g, b, a) If you set this, wand will make sprite when you attack

**SpriteTime**<br>
Number value. As more this is as faster sprite disappears. By default its 400

**ForceDelay**<br>
Delay between attacks in seconds

**PlayAnimation**<br>
Should we play animations when cast the spell? True by default

***
_Here are variables that only exist in skin table_<br>

**SpellFilter**<br>
Array of spell names. Will block these spells with your skin

**OnlyTheseSpells**<br>
Array of spell names. Only these spells will be able to use with your skin

**AutoFire**<br>
Enables SWEP.Primary.Automatic to your spell, use only to set it to true

**ShouldLearn**<br>
Should we add skin to learnables or give it instantly? Something similar to InstantLearn, default is false

# HpwRewrite API

You can use _hpwrewrite_loaded_ hook to do some code after addon's loading

## Main functions

**WandEntity:HPWGetAimEntity(distance, mins, maxs)**<br>
Returns _Entity_ and _TraceStructure_, _mins_ and _maxs_ are optional

**WandEntity:RequestSprite(name, col, time, size, forcedata)**<br>
Sends net message to everyone to produce a magic sprite at the end of the wand

**WandEntity:UpdateClientsideSkin(player)**<br>
Updates View and World models of skin for _player_ or everyone if _player_ is nil

**WandEntity:HPWSetWandSkin(skinName)**<br>
Changes current skin of the wand

**WandEntity:HPWSetCurrentSpell(spellName)**<br>
Changes current spell of the wand

**WandEntity:HPWRemoveCurSpell()**<br>
Wipes CurrentSpell variable

**WandEntity:HPWDecreaseAccuracy(amount)**<br>
Decreases accuracy by _amount_. Amount must be decimal between 0 and 1

**WandEntity:HPWSpawnSpell(spellTable)**<br>
Spawns a new entity spell basing on _spellTable_ spell table. **Don't use this function at all**

**WandEntity:HPWDoSprite(spellTable)**<br>
Calls WandEntity:RequestSprite() function basing on _spellTable_ spell table

**WandEntity:HPWDoSpell(spellTable)**<br>
Calls WandEntity:HPWSpawnSpell() and WandEntity:HPWDoSprite() basing on _spellTable_ spell table. **You shouldn't use this function**

**WandEntity:AnimationSpeedTimer(speedValue, howMuchSeconds)**<br>
Adjusts speed of animations on _howMuchSeconds_ time

**WandEntity:AttackSpell(spellTable)**<br>
Performs a full cycle of making spell basing on _spellTable_ spell table. **You should never use this function**

**WandEntity:PlayCastSound()**<br>
Plays the cast sound. Useful in _OnSpellSpawned_ function

**WandEntity:GetSpellSpawnPosition()**<br>
Returns the actual position where spells should come from

**WandEntity:HPWSendAnimation(ACT_VM_)**<br>
Plays animation. See actual ACT_VM_ values down here

**WandEntity:EmptySpellAttack()**<br>
Emulates _None_ spell's attack effect. **You shouldn't use this function**

**WandEntity:MakeSparks(color, effectLifeTime)**<br>
Produces magic sparks effect



**HpwRewrite.MakeEffect(effectName, pos, ang, entity, attachment)** _shared_<br>
Equivalent to _ParticleEffect_ and _ParticleEffectAttach_

**HpwRewrite.IsValidWand(wandEntity)** _shared_<br>
Checks if _wandEntity_ is valid wand entity

**HpwRewrite.CheckAdmin(player)** _shared_<br>
Checks if _player_ is admin

**HpwRewrite:LogDebug(text)** _shared_<br>
Saves _text_ into the debug history and prints it to console. Useless when _hpwrewrite_sv_debugmode_ is 0

**HpwRewrite:IncludeFolder(path, recursive, str, fileFilter)** _shared_<br>
Includes lua files from some folder

**HpwRewrite:LoadFile(path)** _shared_<br>
Includes some lua file

**HpwRewrite:GetWand(player)** _shared_<br>
Returns wandEntity if has and NULL if not

**HpwRewrite:HasWand(player)** _shared_<br>
Checks if _player_ has wand

**HpwRewrite:IsHoldingSelfCast(player)** _shared_<br>
Is _player_ holding selfcast key?

**HpwRewrite:DoNotify(...)**<br>
Serverside, sends notify to some player, arguments are:<br>
1 - Player to send the message to<br>
2 - Message itself, string value<br>
3 - NOTIFY_, type of message<br>
4 - How much time should the message be on the player's screen in seconds<br>

Clientside, produces message instantly, arguments are:<br>
1 - Message itself<br>
2 - NOTIFY_<br>
3 - How much time<br>


You should use ThrowEntity instead of ThrowPlayer and ThrowNPC
**HpwRewrite:ThrowPlayer(entity, direction, forceAmount, spawnDelayAmount, damagerAttacker, spawnCallback)**<br>
**HpwRewrite:ThrowNPC(entity, direction, forceAmount, spawnDelayAmount, damagerAttacker, spawnCallback)**<br>
**HpwRewrite:ThrowEntity(entity, direction, forceAmount, spawnDelayAmount, damagerAttacker, spawnCallback)**<br>
Functions to turn someone into ragdoll, very useful, used in huge amount of the basic spells

## Spell manager

### Functions

**HpwRewrite:RequestSpell(spellName)**<br>
**HpwRewrite:DrawSpellRect(spellName, bindKey, x, y, w, h)**<br>
**HpwRewrite:AddSpell(spellName, table)**<br>
**HpwRewrite:GetSpells()**<br>
**HpwRewrite:GetSpell(spellName)**<br>
**HpwRewrite:GetSpellIcon(spellName)**<br>
**HpwRewrite:GetLearnedSpells(player)**<br>
**HpwRewrite:GetLearnableSpells(player)**<br>
**HpwRewrite:GetPlayerSpell(player, spellName)**<br>
**HpwRewrite:GetPlayerLearnableSpell(player, spellName)**<br>
**HpwRewrite:PlayerHasSpell(player, spellName)**<br>
**HpwRewrite:PlayerHasLearnableSpell(player, spellName)**<br>
**HpwRewrite:PlayerNumSpells(player)**<br>
**HpwRewrite:SkillLevel(player)**<br>
**HpwRewrite:IsSpellInAdminOnly(spellName)**<br>
**HpwRewrite:IsSpellInBlacklist(spellName)**<br>
**HpwRewrite:CanLearn(ply, spellName)**<br>
**HpwRewrite:CanUseSpell(ply, spellName)**<br>


_Serverside only functions_<br>

**HpwRewrite:CleanEverything()**<br>
**HpwRewrite:SaveToCache(player, spellTable)**<br>
**HpwRewrite:RemoveFromCache(player, spellName)**<br>
**HpwRewrite:LoadFromCache(player, spellName)**<br>
**HpwRewrite:SetDefaultSkin(skinName)**<br>
**HpwRewrite:CheckSpellUseable(player, spellName)**<br>
**HpwRewrite:SpellToBlacklist(spellName)**<br>
**HpwRewrite:SpellToAdminOnly(spellName)**<br>
**HpwRewrite:WriteSpell(player, spellName)**<br>
**HpwRewrite:EraseSpell(player, spellName)**<br>
**HpwRewrite:WriteLearnableSpell(player, spellName)**<br>
**HpwRewrite:EraseLearnableSpell(player, spellName)**<br>
**HpwRewrite:EraseDataFile(player)**<br>
**HpwRewrite:PlayerGiveLearnableSpell(player, spellName, skipskin)**<br>
**HpwRewrite:PlayerRemoveLearnableSpell(player, spellName)**<br>
**HpwRewrite:PlayerGiveSpell(player, spellName, spellTableCopy, forceAdd)**<br>
**HpwRewrite:PlayerRemoveSpell(player, spellName)**<br>
**HpwRewrite:PlayerUnlearnSpell(player, spellName)**<br>
**HpwRewrite:PlayerDeleteSpell(player, spellName)**<br>
**HpwRewrite:DeletePlayerSpells(player)**<br>
**HpwRewrite:SaveAndGiveSpell(player, spellName, skipTree)**<br>
**HpwRewrite:PlayerStartLearning(player, spellName)**<br>
**HpwRewrite:PlayerStopLearning(player)**<br>
**HpwRewrite:EmptyTables(player)**<br>
**HpwRewrite:SendConfig(player)**<br>
**HpwRewrite:LoadSpells(player)**<br>
**HpwRewrite:UpdatePlayerInfo(player)**<br>

## Data manager

Everything related to data manager contains in _HpwRewrite.DM_<br>

I use JSON to store data

### Functions

**HpwRewrite.DM:ReadBinds()**<br>
**HpwRewrite.DM:ReadFavourites()**<br>
**HpwRewrite.DM:AddToFavourites()**<br>
**HpwRewrite.DM:RemoveFromFavourites()**<br>
**HpwRewrite.DM:ReadConfig()**<br>
**HpwRewrite.DM:GetFilenameID(player)**<br>
**HpwRewrite.DM:LoadDataFile(player)**<br>

## Fighting manager

Everything related to fighting manager contains in _HpwRewrite.FM_<br>

### Functions

**HpwRewrite.FM:GetValue(player)**<br>
**HpwRewrite.FM:SetValue(player, boolVal)**<br>
**HpwRewrite.FM:SetupPlayer(player)**<br>
**HpwRewrite.FM:DestroyPlayer(player)**<br>
**HpwRewrite.FM:CheckFighting(player1, player2)**<br>
**HpwRewrite.FM:StartFighting(player1, player2, spellTable1, spellTable2, oldSpellPos)**<br>
**HpwRewrite.FM:EndFighting(fightingID, winner)**<br>



## ACT_VM values

%N shows how much the animation is used in fight spells<br>

ACT_VM_PRIMARYATTACK - default animation %1<br>

ACT_VM_PRIMARYATTACK_1 - avada kedavra fight animation %5<br>
ACT_VM_PRIMARYATTACK_2 - avada kedavra fight animation %5<br>
ACT_VM_PRIMARYATTACK_3 - expelliarmus wave animation %3<br>
ACT_VM_PRIMARYATTACK_4 - protego sharp wave animation %2<br>
ACT_VM_PRIMARYATTACK_5 - crucio accurate swing %5<br>
ACT_VM_PRIMARYATTACK_6 - dremboom long wave animation %4<br>
ACT_VM_PRIMARYATTACK_7 - hail of bullet swing %3<br>
ACT_VM_PRIMARYATTACK_8 - aguamenti twice swings %2<br>