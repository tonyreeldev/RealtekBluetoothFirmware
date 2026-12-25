# Bluetooth en la Realtek RTL8852AE (macOS Tahoe)

[English](README.md) | **Español**

> Fork no oficial que solo agrega esta guía. El código de esta rama es el de la versión 1.0.2, sin cambios.
> Todo el mérito es de [Nguyen12345tt](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware) y de los colaboradores que aparecen en el [README original](../README.md).

## Respuesta corta

**Funciona** en la parte Bluetooth de la RTL8852AE, ID USB `0BDA:385A`, con **RealtekBluetoothFirmware 1.0.2** y **BlueToolFixup 2.7.2**.

- RealtekBluetoothFirmware: [copia en este fork](https://github.com/tonyreeldev/RealtekBluetoothFirmware/releases/tag/1.0.2-rtl8852ae) o la [versión oficial 1.0.2](https://github.com/Nguyen12345tt/RealtekBluetoothFirmware/releases/tag/1.0.2). Son el mismo archivo.
- BlueToolFixup: está en `BrcmPatchRAM-2.7.2-RELEASE.zip`, en la [versión oficial de BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM/releases/tag/2.7.2).

## Equipo probado

| | |
|---|---|
| Portátil | HP 15-ef2xxx, Ryzen 7 5700U |
| Tarjeta | Realtek RTL8852AE, ID USB del Bluetooth `0BDA:385A` |
| macOS | Tahoe 26.7.5 (25G450) |
| OpenCore | 1.0.9, SMBIOS MacBookPro16,2 |
| Kexts | Lilu 1.7.3, RealtekBluetoothFirmware 1.0.2, BlueToolFixup 2.7.2 |

| Función | Resultado al 25 de diciembre de 2026 |
|---|---|
| Carga del firmware al arrancar (`rtl8852au_fw.bin`) | Funciona |
| Encender el Bluetooth, emparejar y reproducir audio | Funciona |
| WiFi con AirPort_RTW89 0.8.0 | Sigue conectando |
| Reposo y estabilidad a largo plazo | Sin probar todavía |
| AirDrop | No funciona en esta tarjeta |

## Identificadores compatibles

El driver de Linux asigna estos ID USB a la RTL8852AE, y este kext los incluye todos:

| ID USB | Estado |
|---|---|
| `0BDA:385A` | **Probado** |
| `0BDA:2852`, `0BDA:4852`, `0BDA:C852` | Incluidos, sin probar aquí |
| `04C5:165C`, `04CA:4006`, `0CB8:C549` | Incluidos, sin probar aquí |

El kext también admite otras familias de Realtek (RTL8821CE, RTL8822CE, RTL8851BE, RTL8852BE, RTL8852CE y más). Están en el [README original](../README.md). Esta guía solo cubre la RTL8852AE.

Para ver tu ID en macOS, busca el dispositivo Bluetooth de Realtek en Información del Sistema > USB. En Windows, Administrador de dispositivos > Bluetooth > Propiedades > Detalles > Id. de hardware (`VID_0BDA&PID_385A`).

## Instalación

Haz una copia de tu EFI y **pruébalo primero desde un USB**: un kext con fallos puede impedir que macOS arranque. Estos pasos son para macOS 12 o posterior.

1. Descarga el zip y compruébalo con `shasum -a 256 RealtekBluetoothFirmware-1.0.2-RELEASE.zip`. Debe dar:
   `c738f1772eacf5c8bd0053f6065fdeab939c14820944e591063e95d017c870b3`
2. Copia `RealtekBluetoothFirmware.kext` y `BlueToolFixup.kext` en `EFI/OC/Kexts`.
3. En `config.plist`, en `Kernel > Add`, agrega los dos después de `Lilu.kext`, en este orden, activados y con `MinKernel` `21.0.0`:
   1. `RealtekBluetoothFirmware.kext`
   2. `BlueToolFixup.kext`
4. En `NVRAM > Add > 7C436110-AB2A-4BBB-A880-FE41995C9F82`, agrega estas dos variables de tipo `Data`:
   - `bluetoothExternalDongleFailed` = `00`
   - `bluetoothInternalControllerInfo` = `0000000000000000000000000000`
5. Agrega los dos nombres en `NVRAM > Delete`, con el mismo GUID, para que se reemplacen los valores anteriores.
6. En tu mapa USB, el puerto del Bluetooth debe estar incluido y marcado como interno (`255`).
7. Apaga el equipo por completo y vuelve a encenderlo.

**No** agregues `RealtekBluetoothInjector.kext` en macOS 12 o posterior. `RealtekBTPatcher.kext` es opcional y no se usó en esta prueba.

## Comprobar que cargó

```bash
ioreg -r -c IOUSBHostDevice -l | grep -E "RealtekFirmwareLoaded|fw_name"
```

Debe mostrar `"RealtekFirmwareLoaded" = Yes` y `rtl8852au_fw.bin`.

## Deshacer

Desactiva los dos kexts en `config.plist` o restaura la copia de tu EFI.

## Licencia

GPL-3.0 ([LICENSE](../LICENSE)). El firmware incluido es de Realtek y tiene su propia licencia ([LICENCE.rtlwifi_firmware.txt](../LICENCE.rtlwifi_firmware.txt)).
