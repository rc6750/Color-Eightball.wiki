# Color-Eightball Projectile Test Bindings

Code includes global projectile test modes for fast gameplay testing. These bindings force **every Color Eightball Launcher in the current match**—including bot launchers—to fire the selected projectile type.

Press the same key a second time to restore normal random projectile selection. Pressing a different test key immediately switches the whole match to that projectile type.

## User.ini bindings

Add these lines under `[Engine.Input]` in `UnrealTournament\System\User.ini`:

```ini
Home=mutate RainbowBlue
Insert=mutate RainbowGreen
PageUp=mutate RainbowGold
ScrollLock=mutate RainbowGrey
Comma=mutate RainbowPurple
F8=mutate RainbowLava
F7=mutate RainbowTeleport
Period=mutate RainbowBlackHole
E=mutate RainbowRedeemer