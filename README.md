# Halo updates

Finished versions of the Halo app for Android, with the router firmware it brings along. The app looks here for updates:
`latest.json` says which version is the newest, what changed, and the checksum of its file.

- **For one router only:** TP-Link TL-WR840N(EU) version 5. The firmware would ruin any other model or version.
- **To install by hand:** download the `.apk` file above and open it on an Android phone, version 8 or newer.
- Halo is a private project. TP-Link and OpenWrt have nothing to do with it, and it comes without any warranty.

What changed in each version is in [CHANGES.md](CHANGES.md).

## Built with

- [OpenWrt 19.07.10](https://downloads.openwrt.org/releases/19.07.10/) and its packages, mostly under the GPL version 2
  ([source](https://github.com/openwrt/openwrt/tree/v19.07.10)). The Linux kernel in it is OpenWrt's own, unchanged.
- The radio driver [mt76](https://github.com/openwrt/mt76), with later fixes from the same project.
- The public IEEE list of device makers, as packed in [oui-data](https://www.npmjs.com/package/oui-data).

Ask in the Issues here for the source of any free software in the firmware.
