<p align="center">
  <img src="assets/readme/banner.svg" alt="Jenkins Configs" width="100%" />
</p>

## Jenkins Configs — Project Elixir Android 17 シ

Central Jenkins build parameter repository read by **Elixir Robot** to clone Android 17 (`cb`) device trees, configure build variants (`user` / `userdebug`), and publish official builds automatically.

### Highlights

- **Declarative Device Configs** — One `<codename>.json` per official device specifying `REPO`, `DIR`, `BUILD_TYPE`, `UPLOAD_RECOVERY`, `IS_PIXEL` & `SHOW_STATUS`
- **Instant Bot Triggering** — Maintainers submit a PR to onboard or update their Android 17 device tree parameters with zero manual Jenkins edits
- **Live CI Telemetry** — Optional `SHOW_STATUS` streams build progress and completion alerts directly to the Jenkins CI Telegram channel

### Maintainer JSON Template (`<codename>.json`)

```json
{
    "DEVICE": "codename",
    "REPO": "https://github.com/ProjectElixir-Devices/android_device_<vendor>_<codename>",
    "DIR": "device/<vendor>/<codename>",
    "BUILD_TYPE": "userdebug",
    "UPLOAD_RECOVERY": true,
    "IS_PIXEL": false,
    "SHOW_STATUS": true
}
```

### Project Links

<p>
  <a href="https://projectelixiros.com"><img src="assets/readme/btn_website.svg" alt="Official Website" height="40" /></a>&nbsp;
  <a href="https://projectelixiros.com/team"><img src="assets/readme/btn_team.svg" alt="Meet the Team" height="40" /></a>&nbsp;
  <a href="https://projectelixiros.com/download"><img src="assets/readme/btn_download.svg" alt="Download Builds" height="40" /></a><br/>
  <a href="https://projectelixiros.com/changelog"><img src="assets/readme/btn_changelog.svg" alt="Changelog" height="40" /></a>&nbsp;
  <a href="https://t.me/Elixir_Updates"><img src="assets/readme/btn_updates.svg" alt="Telegram Updates" height="40" /></a>&nbsp;
  <a href="https://t.me/Elixir_Discussion"><img src="assets/readme/btn_support.svg" alt="Support Group" height="40" /></a>
</p>

### Support Project Elixir

Project Elixir is independently maintained and community-driven. Support ongoing development and server infrastructure:

<p>
  <a href="https://www.patreon.com/ProjectElixir"><img src="assets/readme/btn_patreon.svg" alt="Patreon Early Access" height="40" /></a>&nbsp;
  <a href="https://projectelixiros.com/donate"><img src="assets/readme/btn_bmc.svg" alt="Buy Me a Coffee" height="40" /></a>&nbsp;
  <a href="https://projectelixiros.com/donate"><img src="assets/readme/btn_paypal.svg" alt="PayPal" height="40" /></a>
</p>

UPI ID *(click the copy button on the right to copy directly to clipboard)*

```text
dwarmachine24@oksbi
```

---

<p align="center">
  <img src="assets/readme/footer.svg" alt="Project Elixir Android 17 Cinnamon Bun" width="100%" />
</p>
