# Без критичних правил, з чорним списком (`nocrit-black`)

Правила виявлення ШПЗ (джерела і власні) і чорний список; без пошуку критичної інформації в документах.

**Склад:** policy DocScan, правила виявлення джерел, власні правила, чорний список.

| | |
|---|---|
| Версія правил | **v1.0.9** (2026-11-30) |
| Файлів у пакеті | 1667 |
| sha256 пакета | `023aeca8a70c52b41b0931561901a13e76912125564a4f2a2a6e5139e12be49e` |
| Ключ підпису правил | `ed25519:2vfxMxxGiMm8CVAnXqC173tSP3FKFOS2tMIn8YBTM5k=` |
| Чорний список | serial 20261130140344, записів: 68943 |
| Ключ підпису списків | `ed25519:38vUbyKunP0WdBwik2KP2RYJxI+mur24avZLWK2VX+o=` |

## Файли

| Файл | Що це |
|---|---|
| `rules-manifest.json` | маніфест: версія, sha256 пакета і кожного файлу |
| `rules-manifest.sig` | підпис маніфесту (ed25519) |
| `DocScan-rules.zip` | пакет правил |
| `DocScan-rules-bundle.zip` | ці три файли в одному — для ручного встановлення |
| `blacklist.json` / `.sig` | чорний список і його підпис |

## Підключити ПК

```json
{
  "mode": "mirror",
  "mirror": { "url": "<дзеркало програми DocScan, як і зараз>" },
  "rules": { "mirror": { "url": "https://raw.githubusercontent.com/rifatismailov/Anthophila_Pollen/main/nocrit-black" } },
  "extra_public_keys": [ "ed25519:2vfxMxxGiMm8CVAnXqC173tSP3FKFOS2tMIn8YBTM5k=" ],
  "lists": { "url": "https://raw.githubusercontent.com/rifatismailov/Anthophila_Pollen/main/nocrit-black", "public_keys": [ "ed25519:38vUbyKunP0WdBwik2KP2RYJxI+mur24avZLWK2VX+o=" ] }
}
```

Вручну на одному ПК: `docscan-updater.exe -InstallRules DocScan-rules-bundle.zip`.

[← усі редакції](../README.md)
