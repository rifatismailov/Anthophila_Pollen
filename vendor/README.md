# Лише правила джерел (`vendor`)

Тільки вендорні правила виявлення з відкритих джерел (signature-base, YARA-Forge тощо) з рішеннями організації: без policy DocScan (docscan-policy.yar); точка входу — file-index.yar (docscan-index.yar лише підключає його).

**Склад:** правила виявлення джерел.

| | |
|---|---|
| Версія правил | **v1.0.23** (2027-01-01) |
| Файлів у пакеті | 1668 |
| sha256 пакета | `6ec6d4bc0e5497ff862199221780643a833bf2cf23d44bd2e418fbf575f671bf` |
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
  "rules": { "mirror": { "url": "https://raw.githubusercontent.com/rifatismailov/Anthophila_Pollen/main/vendor" } }
}
```

Вручну на одному ПК: `docscan-updater.exe -InstallRules DocScan-rules-bundle.zip`.

[← усі редакції](../README.md)
