# 098 CLIENT — Smooth Edition (Minecraft 26.2)

Client-side Fabric starter for Minecraft 26.2.

## Default keybinds
- `C` — Attack Aura module toggle
- `B` — Elytra Target module toggle
- `G` — Super Firework module toggle
- Aim Assist — unbound by default (assign it in Minecraft Controls)
- `Right Shift` — show module status in chat

Keybinds are registered with Fabric's key-mapping API and can be changed in the
Minecraft Controls screen. Module states are toggled independently.

## Build
Requires JDK 25 and Gradle 9.5.1 or newer compatible with Fabric Loom 1.17.

```bash
gradle build
```

The GitHub Actions workflow builds the JAR and uploads it as an artifact.

## Scope
This archive includes the module/keybind framework and status reporting. The four
named gameplay modules are registered and toggleable; their automated combat,
tracking, and movement behaviors are not implemented yet. No anti-cheat bypass,
stealth packets, packet spoofing, or detection evasion is included.
