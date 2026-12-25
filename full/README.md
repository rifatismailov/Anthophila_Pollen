# Повна (`full`)

Policy DocScan, правила виявлення джерел, власні правила організації (виявлення, політики) і критичні правила. Основа правил DocScan за замовчуванням.

**Склад:** policy DocScan, правила виявлення джерел, власні правила організації, критичні правила.

| | |
|---|---|
| Версія правил | **v1.0.15** (2026-12-25) |
| Файлів у пакеті | 1668 (критичних: 1) |
| sha256 пакета | `aa25863ce8b7c7dcc3ac509934ee88a0d5b4c9799e290abe4b2f6907cb314c72` |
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
