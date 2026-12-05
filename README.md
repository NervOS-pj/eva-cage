# NervOS Android 14 — Redmi 9A (blossom) CI

Staged, resumable GitHub Actions build of NervOS for the Redmi 9A (`blossom`).

| Part | Value |
|---|---|
| ROM manifest | `NervOS-pj/magi` branch `lilith` (Lineage 21.0 based, `vendor/nerv`) |
| Lunch / target | `nerv_blossom-ap2a-userdebug` / `bacon` (see `buildflags.txt`) |
| Device sources | `manifests/14.0/device.xml`: device tree `lilith`, vendor `Udon_v2`, hardware `fourteen`, sepolicy `fourteen`, kernel headers `stock` |
| Signing | `kitsunee02/android_vendor_lineage-priv_keys` -> `vendor/lineage-priv/keys` (`gen_keys.py`) |

ROM identity is in the **EDIT FOR YOUR ROM** block of `scripts/env.sh`. Workflows: `build.yml` (staged build + release), `stage.yml` (one stage), `check.yml` (`m nothing`), `diag.yml`.

Fixes live in `patches/14.0/fixes/*.sh` (`# scope:` all/nogms; skip with `SKIP_FIXES="60"`). Signing, resume (`resume_run_id`, `keys_release_tag`) and Telegram delivery work as in miku-blossom.

## Repository secrets to set

`KEYS_PASSPHRASE`, `TELEGRAM_BOT_TOKEN`, `BOT_REPO_READ_TOKEN` and the other Telegram secrets listed in `stage.yml` (the bot binary still comes from the private `kitsunee02/kitsuneee02_bot` repo).

## Known to-do

Not yet test-built. Lineage `lineage-21.0` tips can drift from the frozen AOSP base; if compile errors appear, pin projects like miku-blossom `pixel-14` did (`manifests/14.0/pins.xml`).
