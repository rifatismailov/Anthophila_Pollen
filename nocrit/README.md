# Без критичних правил (`nocrit`)

Те саме, що full, без пошуку критичної інформації в документах (critical/).

**Склад:** policy DocScan, правила виявлення джерел, власні правила організації.

| | |
|---|---|
| Версія правил | **v1.0.15** (2026-12-25) |
| Файлів у пакеті | 1667 |
| sha256 пакета | `795e0dda52b7536be02cf25c00cd3560dbefde7b8958121e1e863090b1b10259` |
| Ключ підпису правил | `ed25519:2vfxMxxGiMm8CVAnXqC173tSP3FKFOS2tMIn8YBTM5k=` |

## Файли

| Файл | Що це |
|---|---|
| `rules-manifest.json` | маніфест: версія, sha256 пакета і кожного файлу |
| `rules-manifest.sig` | підпис маніфесту (ed25519) |
| `DocScan-rules.zip` | пакет правил |
| `DocScan-rules-bundle.zip` | ці три файли в одному — для ручного встановлення |

## Підключити ПК

```json
{
  "mode": "github",
  "rules": { "mirror": { "url": "https://raw.githubusercontent.com/rifatismailov/Anthophila_Pollen/main/nocrit" } }
}
```

Вручну на одному ПК: `docscan-updater.exe -InstallRules DocScan-rules-bundle.zip`.

[← усі редакції](../README.md)
