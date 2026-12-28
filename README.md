# sixm-bridge-ps5-build

Builds `sixm-bridge-ps5.elf` and `LeonidaLoader.elf` from [MP-Framework/Multiplayer-Framework](https://github.com/MP-Framework/Multiplayer-Framework) (`apps/ps5-bridge/`) with the PS5 firmware **14.23** CRT fix.

## Why This Repo Exists

`ps5-payload-sdk v0.50` only includes offsets up to firmware `14.22`. Payloads built with it return `-78` (`ENOSYS`) in `crt/__kernel_init` and abort with `SIGILL` (`ud2`) before `main()` on `14.23`.

The GitHub Actions workflow [`.github/workflows/build.yml`](.github/workflows/build.yml) (`workflow_dispatch`) patches `mp/apps/ps5-bridge/ps5/ci-build.sh` to rebuild `crt` from `ps5-payload-dev/sdk` commit **`6dfb63e`** (`case 0x14230000:` in `crt/kernel.c`) before running the build.

## Built Artifacts (`dist-sixm/`, gitignored)

- `dist-sixm/sixm-bridge-ps5.elf`
- `dist-sixm/LeonidaLoader.elf` (also embedded in `sixm-bridge-ps5.elf`)
- `dist-sixm/sixm-bridge-ps5.elf.sha256`

## PS5 Deployment Notes

- **Open ports:** `2121` (`ftpsrv`), `9021` (`elfldr`), `3232` (`klog`), `9090`
- **Firmware:** `14.23` (`0x14230000`)
- **Config:** `/data/sixm-bridge/args.txt` (one item per line — `--fp` and fingerprint on separate lines):

```text
<SERVER_HOST:PORT>
--fp
<SERVER_FINGERPRINT>
```

## Current Status

- `sixm-bridge-ps5.elf` runs cleanly on `14.23` and connects to the configured server (`/data/sixm-bridge/bridge.log`).
- `ps5debug-NG` attaches cleanly.
- **Blocked:** `/data/leonida_loader.log` refuses to inject on `PPSA38500` **`01.002.002`**, because `LeonidaLoader` + `LeonidaMenu` hardcode **`01.002.001`** offsets (`GAME_PAD_CALLBACK_SLOT=0xa7ea780`, `GAME_ONACQUIRE_SLOT=0xa6caff0`, `GAME_ONACQUIRE_ORIG=0x1b53b30`, `GAME_PLAYER_PED_ID=0x707c1d0`, `GAME_NATIVE_LOCK=0x401050`, `GAME_HUD_LIST=0xeb6f4d0`).

## Rebuild

Trigger the workflow manually via GitHub Actions or CLI:

```powershell
gh workflow run build.yml --repo BlackBeardd67/sixm-bridge-ps5-build
```
