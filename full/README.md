# Повна (`full`)

Policy DocScan, правила виявлення джерел, власні правила організації (виявлення, політики) і критичні правила. Основа правил DocScan за замовчуванням.

**Склад:** policy DocScan, правила виявлення джерел, власні правила організації, критичні правила.

| | |
|---|---|
| Версія правил | **v1.0.23** (2027-01-01) |
| Файлів у пакеті | 1674 (критичних: 1) |
| sha256 пакета | `ad956ba7666e3ea5750c549bbb6a1c80e76eb9a653169146edb975c2a212582e` |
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
  "rules": { "mirror": { "url": "https://raw.githubusercontent.com/rifatismailov/Anthophila_Pollen/main/full" } }
}
```

Вручну на одному ПК: `docscan-updater.exe -InstallRules DocScan-rules-bundle.zip`.

[← усі редакції](../README.md)
