# Installation

## Supported Home Assistant stack

Validated on **Home Assistant OS** with:

| Component | Version |
|---|---|
| Installation | Home Assistant OS |
| Core | 2026.11.0 |
| Supervisor | 2026.11.0 |
| Operating System | 18.5.rc1 |
| Frontend | 20261028.4 |

`hacs.json` `homeassistant` minimum stays lower so older Core installs can still install the package. Prefer Core **2025.9.1+**; use the table above as the current CTS700 Nordic dual-path reference.

### Marketplace vs HACS (UI name)

Home Assistant **2026.11+** shows the former HACS store UI as **Marketplace** (sidebar / deep links under `/marketplace/...`). The package metadata still lives in [`hacs.json`](../hacs.json); older Core builds still label the same flow **HACS**. Steps below use **Marketplace** first, with HACS notes for pre-2026.11.

CTS700 Compact P Nordic: pause overlapping YAML Modbus for the same unit, then use the Nilan hub. Bypass is status-only over Ethernet; see [cts700/ethernet-limits.md](cts700/ethernet-limits.md). Full dual-path steps: [dual-path-migration.md](dual-path-migration.md). Repository move notes: [repository-migration.md](repository-migration.md).

## Marketplace / HACS (default store)

The default Marketplace / HACS store still lists the upstream Nilan package. NilanHub is a separate custom repository. Use the custom repository steps below for this project.

## Important: do not fight for the bus

- Pause YAML Modbus for the same unit before adding Nilan (one Modbus client at a time on many Compact P boards).
- Do not name a YAML Modbus hub `nilan` (use `nilan_compactpc` or similar). That name blanks some setup menu labels.
- You can keep YAML for a *different* unit with a different hub name while Nilan manages another.

## Marketplace / HACS (NilanHub custom repository)

**HA 2026.11+ (Marketplace):**

1. Marketplace → three-dot menu → **Custom repositories** (or open the repo page at `/marketplace/repository/1520903351` on your HA host)
2. Repository: `https://github.com/master3395/nilanhub` (custom repository id **1520903351**)
3. Category: **Integration**
4. Find **Nilan** → Download → restart Home Assistant
5. Add the integration as below
6. If an older veista/nilan or previous `veista-nilan` custom repository install exists, switch to this repository URL. Remove the old config entry only if you need a clean reinstall (same `nilan` domain)

**Pre-2026.11 (HACS):**

1. HACS → three-dot menu → **Custom repositories**
2. Repository: `https://github.com/master3395/nilanhub`
3. Category: **Integration**
4. Find **Nilan** → Download → restart Home Assistant
5. Add the integration as below
6. If an older veista/nilan or previous `veista-nilan` custom repository install exists, switch to this repository URL. Remove the old config entry only if you need a clean reinstall (same `nilan` domain)

Example deep link shape (replace host with your HA): `http://192.168.1.50/marketplace/repository/1520903351`

Existing installs that used `https://github.com/master3395/veista-nilan` must change the custom repository URL. See [repository-migration.md](repository-migration.md).

## Add the integration

1. Settings → Devices & services → Add integration → **Nilan**.
2. Choose **TCP** or **Serial**.
3. Choose **Auto-detect**, or board type **CTS602** / **CTS700 (2018+)** / **CTS700 Compact P Nordic XL** / **CTS700 (2015 legacy)** manually.
4. Enter host, port, and unit id (see device docs). For auto-detect you may leave unit id empty (tries **1** then **30**).

## Manual

1. Copy `custom_components/nilan` into your Home Assistant `custom_components` folder.
2. Restart Home Assistant.
3. Add the integration as above.

## Defaults

| Board | Port | Unit id |
|---|---|---|
| CTS602 | 502 (TCP) | 30 |
| CTS700 Compact P | 502 | 1 |

## Dashboards

Optional Nilan-only Lovelace examples: [dashboards.md](dashboards.md).

See [hardware.md](hardware.md) and the guide for your model under [README.md](../README.md).
