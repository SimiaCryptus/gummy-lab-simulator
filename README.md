# Gummy Lab Simulator

A 3D Roblox confectionery factory simulator built in strict vanilla Luau (`--!strict`). Mix unlockable flavors and molds, nail a live pouring minigame to boost batch quality, fulfill customer orders, and complete your Gummy Codex.

- **Player Guide:** [`COGNOTIK.md`](./COGNOTIK.md)
- **Repo & Toolchain Guide:** [`TOOLCHAIN.md`](./TOOLCHAIN.md) *(setup, `rojo serve`, Lune tests, `.rbxl` builds, and releasing)*
- **Latest `.rbxl` Release:** [GitHub Releases](https://github.com/SimiaCryptus/gummy-lab-simulator/releases)

## Highlights

- **3D Factory Floor (`src/server/FactoryBuilder.luau`, `GummyVisuals.luau`):** Interactive stations for selecting flavors, choosing molds, and showcasing crafted gummies.
- **Timing Minigame & HUD (`src/client/GummyMinigame.luau`, `GummyHUD.luau`):** Responsive pouring meter that rewards skillful timing with higher payouts, buffs, and rarity rolls.
- **Flavor Buffs & Gummy Codex (`src/shared/GummyCatalog.luau`, `GummyCrafting.luau`):** Unlockable flavors (`Speed`, `Jump`, `Luck`, `Value`, `Rainbow`) and molds tracked in a persistent discovery codex.
- **Customer Order System & Persistence (`src/shared/OrderSystem.luau`, `src/server/DataPersistence.luau`):** Rotating orders for bonus rewards with server-authoritative player profiles.
- **Headless Lune Test Suite (`tests/run.luau`):** Fast, deterministic unit tests covering catalog, crafting, orders, and player state.

## Quick Start

```bash
# Install pinned Rokit tools (rojo, luau-lsp, selene, stylua, lune)
rokit install

# Validate formatting, lint, tests, and build
./validate.sh

# Live-sync with Roblox Studio
rojo serve
```

See [`TOOLCHAIN.md`](./TOOLCHAIN.md) for full Windows/Linux/macOS instructions, CI details, and Open Cloud publishing.
