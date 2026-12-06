# Motorbike Mod — Minecraft Bedrock Add-on

The Motorbike Mod is a Minecraft Bedrock Edition add-on (behavior pack + resource pack) that adds a rideable motorbike vehicle to your worlds. It ships the `enderdev:motorbike` entity with a single player seat, ground driving controls, a jump, 30 HP, full knockback resistance, water avoidance and name tag support, plus a dedicated Motorbike Spawn Egg item (`enderdev:motorbike_spawn_egg`) for the creative inventory and spawn rules, so you can summon, mount and drive a motorbike across the terrain like a boat on land.

## Install

1. Build the project — the build produces a `Motorbike.mcaddon` containing both packs: `Motorbike_BP` (behavior) and `Motorbike_RP` (resources).
2. Make sure the manifest files (`Motorbike_BP/manifest.json` and `Motorbike_RP/manifest.json`) contain unique UUIDs in place of the `uuid-placeholder` values.
3. Open the `.mcaddon` file on a device running Minecraft Bedrock Edition 1.26.40 or newer — Minecraft imports both packs automatically.
4. Edit or create a world: activate `Motorbike Add-on BP` under Behavior Packs and `Motorbike Add-on RP` under Resource Packs, then start the world.
5. If the spawn egg does not appear in the creative inventory, enable the Holiday Creator Features experiment in the world settings and reload.

## Use

1. Get a motorbike:
   - Creative: find the `Motorbike Spawn Egg` in the Items category of the creative inventory and place it on the ground.
   - Commands: run `/summon enderdev:motorbike` to spawn a bike directly, or `/give @s enderdev:motorbike_spawn_egg` to get the egg.
2. Ride: right-click the bike on desktop, or long-press / use Interact on mobile and console. Only players can ride, and there is one seat above the bike's center.
3. Drive: use the normal movement controls (W / forward on the d-pad). The bike drives on the ground using its base power of 1.5 with a movement speed of 0.22.
4. Jump: press Jump to make the bike hop over small obstacles.
5. Maintain: the bike has 30 HP, takes damage from all sources, resists all knockback, can be named with a name tag, avoids walking into water, and despawns automatically when all players move far away.

## Note

- The resource pack references a custom model (`geometry.motorbike`) and a texture (`textures/entity/motorbike.png`) that are not included — add your own geometry JSON and PNG at those paths. Until then the bike may render invisible or untextured.
- The manifests ship with `uuid-placeholder` values; replace them with unique UUIDs before building or distributing the packs.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/272d4edd-61ed-4f49-b775-ca7ecb883b11?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=272d4edd-61ed-4f49-b775-ca7ecb883b11
