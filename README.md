# Hackintosh: macOS 26.7.1 Tahoe на Gigabyte Z890 AORUS ELITE WIFI7

Рабочий EFI для хакентоша на **Gigabyte Z890 AORUS ELITE WIFI7** (LGA1851, Intel Arrow Lake-S) с SMBIOS **MacPro7,1**.
Все серийные номера, MLB, UUID и ROM в `EFI/OC/config.plist` **заменены на заглушки** — перед использованием замени их своими и сгенерируй новый UUID.

## Железо

| Компонент | Модель | Статус |
|---|---|---|
| Материнская плата | **Gigabyte Z890 AORUS ELITE WIFI7** (Z890, LGA1851, `subsystem 1458:a0c3`) | ✅ USB-мап через `USBToolBox` + `UTBMap` |
| CPU | Intel Core Ultra 7 265K (20 ядер, 2.38 ГГц) | ✅ Определяется через `CpuTopologyRebuild` |
| GPU | AMD Radeon RX 6650 XT 8 ГБ (Navi 23, `1002:73ef`) | ✅ Metal 3, `NootRX`, PCIe x16 Gen4 |
| iGPU | Intel `8086:7d67` | ⚠️ Определяется, но не ускорена (отключена в конфиге) |
| RAM | 64 ГБ G.Skill DDR5 | ✅ |
| Ethernet | Realtek RTL8125 (`LucyRTL8125Ethernet`) | ✅ 1 Гбит/с, DHCP |
| Wi-Fi | MediaTek MT7925 (`14c3:7925`) | ✅ через `WTLWireless` + нативный пункт меню |
| Bluetooth | MT7925 USB (`0489:e124`) | ✅ через `WTLWirelessBt` + `BlueToolFixup` + `LegionBtFix` |
| Звук | Realtek ALC1220 (`10ec:1220`) | ✅ `AppleALC` layout-id 11 + `SimpleHDA` |
| HDMI-аудио | AMD Navi HDMI | ✅ `AppleGFXHDA` |

## ПО

- **macOS** 26.7.1 Tahoe (25G241)
- **OpenCore** 1.x, SMBIOS `MacPro7,1`
- **SIP** включён (`csr-active-config = 00 00 00 00`)
- Автовход: включён (имя пользователя укажи своё при установке)

### Boot-args

```
debug=0x100 keepsyms=1 -v agdpmod=pikera darkwake=0 -lilubetaall -ibtcompatbeta plaintext alcid=11 shda-lang=en mtkfe=native mtknativeif=1
```

### Kext'ы (`EFI/OC/Kexts`)

| Kext | Версия | Назначение |
|---|---|---|
| Lilu | 1.7.2 | Патч-платформа |
| VirtualSMC + SMCProcessor + SMCSuperIO | 1.3.7 | SMC, датчики |
| AppleMCEReporterDisabler | 1.2 | Отключение MCE для MacPro7,1 |
| RestrictEvents | 1.1.6 | Различные cosmetic-патчи |
| CpuTopologyRebuild | 2.0.2 | Корректное число ядер Arrow Lake |
| NootRX | 1.0.0 | Ускорение RDNA2 (RX 6650 XT) |
| LucyRTL8125Ethernet | 1.2.3 | Realtek RTL8125 |
| USBToolBox + UTBMap | 1.2.0 / 1.1 | USB-мап портов |
| AppleALC | 1.9.8 | Аналоговый звук Realtek |
| SimpleHDA | 1.0.2 | Возвращает AppleHDA, удалённый в Tahoe (обязательно для AppleALC!) |
| BlueToolFixup | 2.7.2 | Bluetooth-патчи |
| WTLWireless (+ Native, + Bt) | 0.15.5 | Wi-Fi и Bluetooth для MT7925 |
| LegionBtFix | 0.3.0 | Фикс `bluetoothd` на Tahoe для MediaTek BT |

Отключённые (`Enabled = false`), но оставленные в конфиге: `DebugEnhancer`, `NVMeFix`, `AMFIPass`, `AirportBrcmFixup`, `IOSkywalkFamily`, `IO80211FamilyLegacy`, `VoodooHDA`.

## Что пришлось починить (важные нюансы Tahoe)

1. **AppleHDA удалён Apple в macOS 26.** Один AppleALC не даёт аналогового звука — обязательно нужен `SimpleHDA.kext` после AppleALC и `DisableLinkeditJettison = true`. Кодек ALC1220 работает на `layout-id = 11` (`alcid=11`).
2. **Bluetooth MT7925.** Драйвер `WTLWirelessBt` грузит прошивку; нужны NVRAM-ключи:
   - `bluetoothExternalDongleFailed = 00`
   - `bluetoothInternalControllerInfo` = ровно 14 нулевых байт
   - оба ключа также в `NVRAM → Delete`
3. **Wi-Fi MT7925.** Нужны `mtkfe=native mtknativeif=1` и чтобы `boot-args` был в `NVRAM → Delete` (иначе OpenCore не применит изменения).
4. **Автовход:** `sudo sysadminctl -autologin set -userName <user> -password <pass>` (запускать из графической сессии через `sudo`, иначе `SACSetAutoLoginPassword error:22`).

## Как использовать этот EFI

1. Скопируй `EFI/` на FAT32-раздел EFI своего диска (**не затирай** чужие EFI-каталоги — положи рядом).
2. Обязательно замени в `config.plist`:
   - `PlatformInfo → Generic → SystemSerialNumber`
   - `MLB`
   - `SystemUUID` (сгенерируй новый, например `$uuidgen`)
   - при необходимости `ROM`
3. Проверь `USBToolBox/UTBMap` — мап заточен под **эту** материнскую плату. На другой плате нужно сделать свой мап.
4. Сбрось NVRAM через OpenCore Boot Picker → `Reset NVRAM`.
5. Первый запуск: `-v` уже включён, смотри лог загрузки.

## Источники / благодарности

- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)
- [Lilu](https://github.com/acidanthera/Lilu), [VirtualSMC](https://github.com/acidanthera/VirtualSMC), [AppleALC](https://github.com/acidanthera/AppleALC), [RestrictEvents](https://github.com/acidanthera/RestrictEvents), [BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM)
- [SimpleHDA](https://github.com/laobamac/SimpleHDA) — спасение аналогового звука на Tahoe
- [NootRX](https://github.com/ChefKissInc/NootRX), [CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild)
- [WTLWireless](https://github.com/watchthelight-labs/WTLWireless), [LegionBtFix](https://github.com/watchthelight-labs/WTLLegionBtFix)
- [LucyRTL8125Ethernet](https://github.com/insanelymac-insanelymac/LucyRTL8125Ethernet), [USBToolBox](https://github.com/USBToolBox/kext)

> ⚠️ EFI и kext'ы предоставляются «как есть». Используй на свой страх и риск. Все идентификаторы в конфиге — заглушки.
