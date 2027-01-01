# Repository migration to NilanHub

NilanHub (`https://github.com/master3395/nilanhub`) is the standalone Home Assistant repository for this integration. It is not a GitHub fork.

## URLs

| Role | URL |
|---|---|
| New repository | https://github.com/master3395/nilanhub |
| Previous repository | https://github.com/master3395/veista-nilan |
| HACS / Marketplace custom repository | `https://github.com/master3395/nilanhub` |
| Marketplace custom repository id | **1520903351** |
| Marketplace deep link path | `/marketplace/repository/1520903351` |

The previous custom repository id **1323343841** belonged to `master3395/veista-nilan`. That id does not apply to NilanHub.

## Existing Home Assistant installs

If Home Assistant already uses the previous custom repository:

1. Open **Marketplace** (HA 2026.11+) or **HACS** (older Core).
2. Three-dot menu → **Custom repositories**.
3. Remove `https://github.com/master3395/veista-nilan`.
4. Add `https://github.com/master3395/nilanhub` with category **Integration**.
5. Download or update **Nilan**, then restart Home Assistant.
6. Keep existing `nilan` config entries unless you need a clean reinstall.

Do not keep both custom repository URLs. The previous repository now points here.

## New installs

Follow [installation.md](installation.md). Add `https://github.com/master3395/nilanhub` as a custom repository. NilanHub is not the default Marketplace / HACS store package.

## Credit

LICENSE stays Apache License 2.0. Original Nilan integration authors remain credited in [LICENSE](../LICENSE) and [CONTRIBUTORS.md](../CONTRIBUTORS.md). Upstream project: [veista/nilan](https://github.com/veista/nilan).
