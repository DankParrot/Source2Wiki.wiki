![hlvricon](https://i.imgur.com/Q7ZNTXv.png)

### Half-Life: Alyx - After Announcement
```
AE_NPC_START_POWERED_RAGDOLL
AE_NPC_BECOME_TEMPORARY_RAGDOLL
AE_BLIND_ZOMBIE_SNIFF 
AE_ZOMBIE_POPHEADCRAB
AE_ZOMBIE_TOGGLE_HEAD
AE_VORTIGAUNT_START_HEAL_GLOW
AE_VORTIGAUNT_START_HURT_GLOW
AE_VORTIGAUNT_ZAP_POWERUP
AE_VORTIGAUNT_ZAP_SHOOT
AE_HIDE_WEAPON
```

```
explosion_behavior
explosion_buildup
explosion_delay
explosion_type
explosive_damage
explosive_radius
```

```
SHARD_DEBRIS
SHARD_SOLID
SHATTERDAMAGE_BULLET
SHATTERDAMAGE_EXPLOSIVE
SHATTERDAMAGE_MELEE
SHATTERDAMAGE_SCRIPT
SHATTERDAMAGE_THROWN
SHATTERDRYWALL_CHUNKS
SHATTERGLASS_BALLISTIC
SHATTERGLASS_BLUNT
SHATTERGLASS_EXPLOSIVE
SHATTERGLASS_PULSE
SHATTER_DRYWALL
SHATTER_GLASS
ShatterDamageCause
ShatterGlassStressType
```

```
props_break_max_pieces
shatterglass_mass_scale
break_uniform_burst
breakable_count
breakable_model
breakable_skin
```

```
cl_demo_steadycam_blendframes
cl_demo_steadycam_deflection
cl_demo_steadycam_enable
cl_demo_steadycam_radius
cl_demo_view_offset_left
```

```java
hmd_brightness_level(choices) : "HMD Brightness Level" : "0" : "For VR HMD's with backlight brightness control, specifies the brightness level to use." =
[
    "-2" : "Dimmest"
    "-1" : "Dimmer"
    "0" : "Nominal"
    "1" : "Bright"
]
```
![haptic_relay icon](https://i.imgur.com/4CeoHJE.png)
```java
@PointClass base(Targetname) iconsprite("editor/haptic_relay.vmat") = haptic_relay :
"Takes Eventoutput and translates them to a Haptic Event (VR / Controller Target)"
[
    Frequency(float) : "Frequency" : "50" : "Frequency of the Haptic pulse (0 - 100)"
    Amplitude(float) : "Amplitude" : "0.5" : "Amplitude of haptic pulse (0.0 - 1.0)"
    Duration(float) : "Duration" : "0.1" : "Duration of the haptic pulse in seconds"
    // Inputs
    input OnHandEvent(void) : "Trigger the relay with an input that has the player as activator and HandID as value"]
]
```

### **hlvr_weapon_crowbar**
item_hlvr_crafting_currency_small


### 6 Mar 19 (Dota 2)

INTERACTION_CLIP_TO_SHOTGUN_PROTOTYPE


INTERACTION_MULTICLIP_TO_SHOTGUN_PROTOTYPE


PRECIPITATION_TYPE_PARTICLEFLYINGEMBER

hlvr_weapon_shotgun_prototype

SPORE damage type

### 8 Dec 18 (Dota 2 Major Engine Update)
r_hlvr_old_tonemapping_curve


item_hlvr_grenade_stun_rapidfire


item_hlvr_grenade_xen


INTERACTION_XENGRENADE_TO_SHOTGUN


INTERACTION_CHARGEDCLIP_TO_SHOTGUN


Missile.ShotDown


particles/rain_fx/directable_snow.vpcf (?)


`input StopTemporaryRagdollAndSetEnemy(string) : "Rise from your grave to attack an enemy. Animgraph NPCs will turn to face the enemy during their unragdoll. Parameter is the enemy, usually the !activator on the trigger that's firing this input."`


### 11 Nov 18 (Artifact)

ACT_VR_SHOTGUN_GRENADE_TWIST

ACT_RANGE_ATTACK_AR2


AE_NPC_GIB

### 14 Aug 18

* shatterglass_hit_tolerance

### 1 Aug 18

Since reviver has been explicitly referenced I will track the mechanics related to it. 

`	spawnasragdoll(choices) [ group="NPC Properties" ] : "Spawn as Temp Ragdoll" : 0 : "Specifies if the NPC will spawn as a temporary ragdoll and the behavior after becoming a ragdoll." =`
	`[`
		`0 : "Disabled"`
		`1 : "Ragdoll and get up when settled"`
		`2 : "Ragdoll and remain ragdoll"`
	`]`


ACT_VR_PISTOL_BURST_ATTACK

particles/rain_fx/dust_motes_precipitation.vpcf


### 27 Jul 18

Unknown creature "zombie reviver". matches with the previous findings. a creature that un-ragdolls creatures and sends them off to fight 

Zombie_Revived.ElectricalBuzzLoop

particles/creatures/reviver/reviver_nz_elec_dangerzone.vpcf



### 12 Jul 18

https://raw.githubusercontent.com/SteamDatabase/GameTracking-Dota2/8e92ed4112b29398c03d77e6ca04d98e6ee23c51/game/core/tools/images/common/imported_asset.png
+		9 : "Particle Snow"
+		10 : "Particle Xen Particulate"
+		11 : "Particle Dust Motes"
+PRECIPITATION_TYPE_PARTICLEXENSPORES
+PRECIPITATION_TYPE_DUSTMOTES
+particles/rain_fx/xen_spore_precipitation.vpcf
+particles/rain_fx/xen_spore_precipitation_outer.vpcf
+particles/rain_fx/dust_motes_precipitation.vpcf
+particles/rain_fx/dust_motes_precipitation_outer.vpcf
CMarkupVolumeTagged_AI_HLVR
CMarkupVolumeTagged_AI_HLVR::CEntityInstanceEntityClass
Interactive debris
ai_markup_hlvr

### 13 Jun 18
* AE_PASSENGER_PHYSICS_PUSH
* AE_VORTIGAUNT_START_HURT_GLOW
* AE_VORTIGAUNT_ZAP_POWERUP
* AE_VORTIGAUNT_ZAP_SHOOT
* AE_VORTIGAUNT_START_HEAL_GLOW
* AE_ZOMBIE_TOGGLE_HEAD
* AE_ZOMBIE_POPHEADCRAB
* AE_BLIND_ZOMBIE_SNIFF
* AE_MELEE_DAMAGE
* uniform_burst
* Volumetric Fog Support
* ACT_VR_PISTOL_LONG_CLIP_IN_CHAMBERED
* ACT_VR_PISTOL_LONG_CLIP_IN_SLIDE_BACK
* ACT_VR_PISTOL_LOW_KICK
* ACT_VR_PISTOL_BURST_TOGGLE
* CLASS_XEN_FOLIAGE
* break_uniform_burst
* particles/weapon_fx/muzzleflash_smgs.vpcf
* prop_hlvr_weapon_energygun_clip_large
* vr_interact_mag
* physgun_interactions



### Entities
* [point_player_speak](https://github.com/DankParrot/Source2Wiki/wiki/point_player_speak)
* Func_combine_barrier
* Item_hlvr_prop_battery
* Item_hlvr_weapon_crowbar
* Item_hlvr_weapon_energygun
* Item_hlvr_weapon_pistol
* hlvr_weapon_rapidfire
* hlvr_weapon_shotgun
* Item_hlvr_grenade_frag
* Item_hlvr_prop_battery
* Func_hlvr_nav_markup
* prop_hlvr_weapon_energygun_clip
* prop_hlvr_weapon_rapidfire_clip
* prop_hlvr_weapon_shotgun_clip
* prop_hlvr_weapon_shotgun_shellgroup
* prop_hlvr_weapon_shotgun_speedloader
* func_hlvr_nav_markup
* 64 : "Enable motion on Physcannon grab (This also applies to the HLVR hand interaction)" : 0
* (Under prop_physics_override) 16777216: "Important Grabbity Glove target." : 0  **Added May 9**


### Recent Strings

```
CFuncCombineBarrier
CFuncCombineBarrier::CEntityInstanceEntityClass
Item_hlvr_prop_battery
Func_combine_barrier
particles/combine_tech/combine_barrier.vpcf
particles/combine_tech/combine_barrier_interact.vpcf
INTERACTION_ENERGYGUN_TO_BATTERY
```

### Strings

```
CHLVRPropGlove
CHLPropVRHand
CHLVR_Weapon_Base
CHLVR_WeaponSwitch_Controller
CHLVR_TeleportController
CHLVRPlayerEntityHandle
CHLVRPropFlashlight
CHLVRPropFlashlight

C_HLVR_TeleportController
C_HLVRPropTripmine
C_HL_VR_Player
m_bHasGrabbityGloves
m_bGrabbityGlovesEnabled
models/weapons/vr_flashlight/vr_flashlight.vmdl
models/hands/vr_glove_right.vmdl
models/hands/vr_glove_left.vmdl

func_hlvr_nav_markup
hlvr_prop_renderable_glove
hl_prop_vr_hand
hl_vr_teleport_controller
hlvr_weaponswitch_controller
prop_tripmine
item_hlvr_prop_flashlight

item_hlvr_weapon_crowbar
item_hlvr_weapon_energygun
prop_hlvr_weapon_energygun_clip
hlvr_weapon_pistol
prop_hlvr_weapon_pistol_clip
hlvr_weaponmodule_
item_hlvr_grenade_
item_hlvr_grenade_frag **Added May 9**
vr_controller_grabbity_gun_forward_pull
vr_teleport_recharge_speed
vr_teleport_fixed_cost
vr_teleport_energy_cost_multiplier  2 
vr_teleport_cheap_teleport_modifier
vr_teleport_cheap_teleport_distance 64
vr_teleport_nearby_enemy_modifier
vr_teleport_nearby_enemy_distance 128
vr_stealth_decay
vr_stealth_idle_decay
vr_stealth_idle_spot_time_max
vr_stealth_idle_spot_time_min
vr_stealth_spot_dist_max
vr_stealth_spot_dist_min
vr_stealth_spot_time_max
vr_stealth_spot_time_min
vr_stealth_teleport_forcepeek_time
```

### Weapon Interaction System
```
vr_interact_clip
prevent_interaction_t
CInteractionManager
vr_interaction_debug
vr_interaction_dist_search
vr_interaction_dist_start
vr_interact_clip
attach
hlvr_weaponmodule_
vr_interaction_dist_break
vr_interaction_anglediff
vr_interaction_deltaspeed
m_bSelfInteractionRequirementMet
m_bInteractionsDisabled
m_bAllInteractionsDisabled
m_vecPreventionEntities
module_attach
INTERACTION_ENERGYGUN_TO_WEAPONMODULE
INTERACTION_ENERGYGUN_TO_GRENADE
INTERACTION_GRENADE_TO_SHOTGUN
INTERACTION_CLIP_TO_ENERGYGUN
INTERACTION_CLIP_TO_RAPIDFIRE
INTERACTION_CLIP_TO_SHOTGUN
INTERACTION_MULTICLIP_TO_SHOTGUN
INTERACTION_LARGE_CLIP_TO_ENERGYGUN
INTERACTION_SPEEDLOADER_TO_SHOTGUN
```

### AI Related Changes
```
INLOWCOVER
IN_WALL_COVER
FindExplicitCoverNode: %s has no nearest node! Origin(%f %f %f)
FindExplicitCoverNode: Found more than %d cover nodes in radius %f, stopping short.
Tactical: Wall Cover Both
Tactical: Wall Cover Right
Tactical: Wall Cover Left
```

### References to Unused Animations
```
AE_BLIND_ZOMBIE_SNIFF
ACT_ANTLION_SCUTTLE_BACK
ACT_ANTLION_SCUTTLE_FORWARD
ACT_ANTLION_SCUTTLE_LEFT
ACT_ANTLION_SCUTTLE_RIGHT
ACT_VR_PISTOL_LAST_SHOT
ACT_VR_PISTOL_SLIDE_RELEASE
ACT_GRABBITYGLOVES_ACTIVE_IDLE
ACT_GRABBITYGLOVES_DEACTIVATE
ACT_GRABBITYGLOVES_GRAB_IDLE
ACT_GRABBITYGLOVES_ACTIVE
ACT_GRABBITYGLOVES_GRAB
ACT_GRABBITYGLOVES_RELEASE
ACT_RAGDOLL_RECOVERY_LEFT
ACT_RAGDOLL_RECOVERY_RIGHT
ACT_RAGDOLL_RECOVERY_FRONT
ACT_RAGDOLL_RECOVERY_BACK
ACT_VR_PISTOL_IDLE_SLIDE_BACK
ACT_VR_PISTOL_IDLE_SLIDE_BACK_CLIP_READY
ACT_VR_PISTOL_CLIP_IN_CHAMBERED
ACT_VR_PISTOL_CLIP_IN_SLIDE_BACK
ACT_VR_PISTOL_CLIP_OUT_CHAMBERED
ACT_VR_PISTOL_CLIP_OUT_SLIDE_BACK
ACT_HEADCRAB_SPIT
ACT_GRABBITYGLOVES_PULL
ACT_HEADCRAB_SMOKE_BOMB
ACT_ZOMBIE_LUNGE
ACT_ZOMBIE_TRIP
ACT_VR_PISTOL_LONG_CLIP_IN_CHAMBERED
ACT_VR_PISTOL_LONG_CLIP_IN_SLIDE_BACK
ACT_VR_SHOTGUN_SLIDE_BACK
ACT_VR_SHOTGUN_SLIDE_FORWARD
ACT_VR_SHOTGUN_TRIGGER_SQUEEZE
```


### Convars Related to HLVR

| Command Name        | Value |
|---------------------|-------|
| hlvr_pickup_maxmass | 35    |
| hlvr_use_pucks      | 0     |

See this [list of strings](https://docs.google.com/document/d/1u0kjwvtrAXTK5IFrJUDqv15z9KWUDvIMKVeaU_aQkwk/edit) as well.

### Sources:
* [Analysis of Leaks](https://docs.google.com/document/d/1NBFrn0ClFbtljjquOGxEc6FqPlUGxOpbqsSr5G0rtPs/edit)
* [Deleted Strings](https://pastebin.com/u38Thd1Z) (Feb 18 2017)
* [HLVR Strings](https://docs.google.com/document/d/1u0kjwvtrAXTK5IFrJUDqv15z9KWUDvIMKVeaU_aQkwk/edit)