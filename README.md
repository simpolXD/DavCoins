# DavCoins

<img src="assets/dav-coins-icon.webp" width="96" height="96" alt="DavCoins icon">

**Source preview. No stable binary is published.** Reward validation is still in progress; use a staging economy rather than a production economy.

Configurable coin payouts from eligible mob kills and ore mining, with optional PvP rewards.

| Build detail | Value |
| --- | --- |
| Source version | `2.1.0` |
| Compile target | Paper / Minecraft Java 26.2 (Paper API build 135), Java 25 |
| Bukkit plugin ID | `abyssaldominioncoins` |

**DavCoins** is the public display name. The Bukkit plugin ID, data directory, commands, and permission nodes keep their existing names. The compile target is not a claim of runtime coverage on other Paper versions or Folia.

## Install or upgrade

1. Use the JAR from the GitHub Releases page when available, or build this source with Maven on JDK 25: `mvn clean verify`. The source build outputs `target/abyssaldominioncoins-2.1.0.jar`.
2. Stop the server, back up the previous JAR and `plugins/abyssaldominioncoins/`, and replace the old JAR in `plugins/`. Leave the data directory in place; do not leave two copies of the plugin JAR installed.
3. Start Paper, check that the plugin enables, and edit the generated files in `plugins/abyssaldominioncoins/`. Test in staging before replacing a production copy.

## Set up payouts

1. Configure `general` in `config.yml`: enable the event types you want and limit eligible worlds using the whitelist and blacklist.
2. Set chances and amounts under `vanilla-mobs`, `ore-mining`, and `ecomobs`. Keep PvP drops disabled unless wanted; review `general.anti-exploit` before enabling them. If using EcoMobs, place custom mob mappings in `ecomobs.yml`; use the bundled examples as a schema reference.
3. For economy balance payouts, use Vault with a registered economy provider (for example, EssentialsX with Vault). LuckPerms, EcoMobs, and PlaceholderAPI are optional integrations. Before opening rewards to players, test one eligible kill and one mining payout with a normal account.
4. Use `rank-multipliers` for LuckPerms groups, `coin-material` and `pickup` for item rewards and presentation, and `lang.yml` for messages.

| Command | Permission | Purpose |
| --- | --- | --- |
| `/adc version` | `abyssaldominioncoins.version` | Show version. |
| `/adc balance` | `abyssaldominioncoins.balance` | Show the caller’s economy balance in game. |
| `/adc payout` | `abyssaldominioncoins.payout` | Inspect payout configuration; this does not issue coins. |
| `/adc reload` | `abyssaldominioncoins.reload` | Reload the configuration, language, and EcoMobs settings. |

The command root also checks `abyssaldominioncoins.command`. Back up your economy provider separately when testing payouts: replacing the plugin does not reverse payments already made.

## Roll back

Stop Paper and restore the previous JAR and matching data-folder backup, then restart and check the console. Keep separate world and economy backups if your test changes those systems.

See [CHANGELOG.md](CHANGELOG.md) for the source-version notes.
