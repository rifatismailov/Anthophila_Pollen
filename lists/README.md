# Винятки (`lists`)

Винятки організації (whitelist.json, лише sha256) — для lists.url на ПК.

**Склад:** винятки.

| | |
|---|---|
| Винятки | serial 20261225134708, записів: 0 |
| Ключ підпису списків | `ed25519:38vUbyKunP0WdBwik2KP2RYJxI+mur24avZLWK2VX+o=` |

## Файли

| Файл | Що це |
|---|---|
| `whitelist.json` / `.sig` | винятки (що ПК не перевіряють) і їх підпис |

## Підключити ПК

```json
{
  "lists": { "url": "https://raw.githubusercontent.com/rifatismailov/Anthophila_Pollen/main/lists", "public_keys": [ "ed25519:38vUbyKunP0WdBwik2KP2RYJxI+mur24avZLWK2VX+o=" ] }
}
```

У цій редакції немає правил: лише винятки організації (`lists.url` працює в будь-якому режимі, окремо від правил).

[← усі редакції](../README.md)
