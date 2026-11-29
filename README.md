# VillJob

VillJob is a closed-source native C++ mod for Minecraft Bedrock Dedicated Server (BDS) running LeviLamina. This public repository contains project documentation only; it does not contain or license the mod's source code.

## Compatibility

| Component | Version |
| --- | --- |
| Platform | Windows x64 |
| Bedrock Dedicated Server | `1.26.60.6` |
| LeviLamina | `26.60.x` |
| Bedrock symbol data | `v26.60.6-server.8` |

The mod is built against version-specific Bedrock headers. Rebuild and revalidate before using it with another BDS or LeviLamina version.

## What the mod does today

Server operators can inspect a villager's Bed, MeetingArea, and Jobsite bindings and the associated village bounds. A read-only diagnostic checks the Jobsite reference against the loaded block, ownership information, and the villager's profession. The current build does not assign or modify jobsites.

## Planned engine integration

The proposed write path is limited to a loaded villager and a valid Jobsite block in its village. It should use the engine's assignment and persistence logic so ownership and profession stay consistent. Bed and MeetingArea are intentionally read-only. The mod does not edit the world database offline.
# CloudLandVillJob
Documentation for VillJob, a closed-source LeviLamina mod that inspects villager jobsite bindings on Minecraft Bedrock Dedicated Server.
