# Bluetooth on the Realtek RTL8852AE (macOS Tahoe)

**English** | [Español](README.es.md)

> Unofficial fork that only adds this guide. The source on this branch is unmodified v1.0.2.
> All credit goes to [Nguyen12345tt](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware) and the contributors listed in the [original README](../README.md).

## Short answer

**It works** on the Bluetooth half of the RTL8852AE, USB ID `0BDA:385A`, with **RealtekBluetoothFirmware 1.0.2** plus **BlueToolFixup 2.7.2**.

- RealtekBluetoothFirmware: [copy in this fork](https://github.com/tonyreeldev/RealtekBluetoothFirmware/releases/tag/1.0.2-rtl8852ae) or the [official 1.0.2 release](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware/releases/tag/1.0.2). Both are the same file.
- BlueToolFixup: in `BrcmPatchRAM-2.7.2-RELEASE.zip`, from the [official BrcmPatchRAM release](https://github.com/acidanthera/BrcmPatchRAM/releases/tag/2.7.2).

## Tested hardware

| | |
|---|---|
| Laptop | HP 15-ef2xxx, Ryzen 7 5700U |
| Card | Realtek RTL8852AE, Bluetooth USB ID `0BDA:385A` |
| macOS | Tahoe 26.7.5 (25G450) |
| OpenCore | 1.0.9, SMBIOS MacBookPro16,2 |
| Kexts | Lilu 1.7.3, RealtekBluetoothFirmware 1.0.2, BlueToolFixup 2.7.2 |

| Feature | Result on 25 December 2026 |
|---|---|
| Firmware upload at boot (`rtl8852au_fw.bin`) | Works |
| Bluetooth on, pairing and audio playback | Works |
| Wi-Fi with AirPort_RTW89 0.8.0 | Still connects |
| Sleep and wake, long-term stability | Not tested yet |
| AirDrop | Does not work on this card |

## Compatible IDs

The Linux driver lists these USB IDs as RTL8852AE, and this kext includes all of them:

| USB ID | Status |
|---|---|
| `0BDA:385A` | **Tested** |
| `0BDA:2852`, `0BDA:4852`, `0BDA:C852` | Included, not tested here |
| `04C5:165C`, `04CA:4006`, `0CB8:C549` | Included, not tested here |

The kext also supports other Realtek families (RTL8821CE, RTL8822CE, RTL8851BE, RTL8852BE, RTL8852CE and more). See the [original README](../README.md). This guide only covers the RTL8852AE.

To find your ID in macOS, look for the Realtek Bluetooth device in System Information > USB. In Windows, use Device Manager > Bluetooth > Properties > Details > Hardware Ids (`VID_0BDA&PID_385A`).

## Install

Back up your EFI and **try it from a USB drive first**: a faulty kext can stop macOS from booting. These steps are for macOS 12 or later.

1. Download the zip and check it with `shasum -a 256 RealtekBluetoothFirmware-1.0.2-RELEASE.zip`. Expected:
   `c738f1772eacf5c8bd0053f6065fdeab939c14820944e591063e95d017c870b3`
2. Copy `RealtekBluetoothFirmware.kext` and `BlueToolFixup.kext` to `EFI/OC/Kexts`.
3. In `config.plist`, under `Kernel > Add`, add both after `Lilu.kext`, in this order, enabled and with `MinKernel` `21.0.0`:
   1. `RealtekBluetoothFirmware.kext`
   2. `BlueToolFixup.kext`
4. Under `NVRAM > Add > 7C436110-AB2A-4BBB-A880-FE41995C9F82`, add these two as `Data`:
   - `bluetoothExternalDongleFailed` = `00`
   - `bluetoothInternalControllerInfo` = `0000000000000000000000000000`
5. Add both names under `NVRAM > Delete` with the same GUID, so old values are replaced.
6. In your USB map, the Bluetooth port must be present and set to internal (`255`).
7. Shut down completely, then turn the computer on again.

Do **not** add `RealtekBluetoothInjector.kext` on macOS 12 or later. `RealtekBTPatcher.kext` is optional and was not used in this test.

## Check that it loaded

```bash
ioreg -r -c IOUSBHostDevice -l | grep -E "RealtekFirmwareLoaded|fw_name"
```

It should show `"RealtekFirmwareLoaded" = Yes` and `rtl8852au_fw.bin`.

## Undo

Disable both kexts in `config.plist`, or restore your EFI backup.

## License

GPL-3.0 ([LICENSE](../LICENSE)). The bundled firmware belongs to Realtek and has its own license ([LICENCE.rtlwifi_firmware.txt](../LICENCE.rtlwifi_firmware.txt)).
