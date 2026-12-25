# Лише правила джерел (`vendor`)

Тільки вендорні правила виявлення з відкритих джерел (signature-base, YARA-Forge тощо) з рішеннями організації: без policy DocScan (docscan-policy.yar); точка входу — file-index.yar (docscan-index.yar лише підключає його).

**Склад:** правила виявлення джерел.

| | |
|---|---|
| Версія правил | **v1.0.15** (2026-12-25) |
| Файлів у пакеті | 1666 |
| sha256 пакета | `255e96e28e841a5da59d828f9438c44013282fe6acf6039b6df76ba6b0fcecbc` |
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
