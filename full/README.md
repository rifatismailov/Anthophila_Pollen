# Повна (`full`)

Усе: правила виявлення джерел і власні, правила критичної інформації, білий і чорний списки. Для ПК організації.

**Склад:** policy DocScan, правила виявлення джерел, власні правила, критичні правила, білий список, чорний список.

| | |
|---|---|
| Версія правил | **v1.0.9** (2026-11-30) |
| Файлів у пакеті | 1668 (критичних: 1) |
| sha256 пакета | `8475b68bf6542d7810d3ae04ba369c3fe3444f952b21e173590adfe42f206099` |
| Ключ підпису правил | `ed25519:2vfxMxxGiMm8CVAnXqC173tSP3FKFOS2tMIn8YBTM5k=` |
| Білий список | serial 20261130140344, записів: 2 |
| Чорний список | serial 20261130140344, записів: 68943 |
| Ключ підпису списків | `ed25519:38vUbyKunP0WdBwik2KP2RYJxI+mur24avZLWK2VX+o=` |

## Файли

| Файл | Що це |
|---|---|
| `rules-manifest.json` | маніфест: версія, sha256 пакета і кожного файлу |
| `rules-manifest.sig` | підпис маніфесту (ed25519) |
| `DocScan-rules.zip` | пакет правил |
| `DocScan-rules-bundle.zip` | ці три файли в одному — для ручного встановлення |
| `whitelist.json` / `.sig` | білий список і його підпис |
| `blacklist.json` / `.sig` | чорний список і його підпис |

## Підключити ПК

```json
{
  "mode": "mirror",
  "mirror": { "url": "<дзеркало програми DocScan, як і зараз>" },
  "rules": { "mirror": { "url": "https://raw.githubusercontent.com/rifatismailov/Anthophila_Pollen/main/full" } },
  "extra_public_keys": [ "ed25519:2vfxMxxGiMm8CVAnXqC173tSP3FKFOS2tMIn8YBTM5k=" ],
  "lists": { "url": "https://raw.githubusercontent.com/rifatismailov/Anthophila_Pollen/main/full", "public_keys": [ "ed25519:38vUbyKunP0WdBwik2KP2RYJxI+mur24avZLWK2VX+o=" ] }
}
```

Вручну на одному ПК: `docscan-updater.exe -InstallRules DocScan-rules-bundle.zip`.

[← усі редакції](../README.md)
