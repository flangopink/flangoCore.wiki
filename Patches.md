# ××Patches added by flangoCore××
***
## Patch_CompFlickable_DoFlick

Swaps on/off textures of a thing when `CompFlickable` and `ModExt_FlickableTexture` are present in the ThingDef.
***
## Patch_Pawn_ApparelTracker_NotifyApparelAdded

Adds an ability upon equipping apparel that has a `ModExt_AbilityGiver` and adds this apparel to sources tracking list.
If a pawn already has the same ability, it adds apparel to the sources tracking list without giving the ability again.
***
## Patch_Pawn_EquipmentTracker_Notify_EquipmentAdded

Same as before, but for weapons.
***
## Patch_Verb_get_EquipmentSource

Gets the first item in the ability source tracking list.
***
## Patch_Verb_get_HediffSource

Gets the first hediff in the ability source tracking list.
***
## Patch_Projectile_get_ExactRotation

Rotates projectiles if `CompProjectileVFX` is present.
***
## Patch_Thing_TakeDamage_CustomizableProjectiles

Multiplies damage to a pawn of defined race in `ModExt_ExtraDamageToRace`.
***
## Patch_Projectile_ImpactSomething_Deflect

Deflects projectiles if a drafted pawn's equipped weapon has `ModExt_DeflectProjectiles`.
***
## Patch_Thing_TakeDamage_Immunities

Skip damage if `CompDamageImmunities` is present.
***
## Patch_Projectile_ImpactSomething_Dodge

Removes the projectile if a pawn's dodge stat gets rolled successfully.
***
## Patch_VerbProperties_AdjustedCooldown

Multiplies verb cooldown with Verb Cooldown Factor stat. Replaces `RangedCooldownFactor` from Biotech.
***
## Patch_Building_ItemProcessor_CheckTheHoppers

Same as VEF's patch but checks for things in `ModExt_AcceptedHoppers`.