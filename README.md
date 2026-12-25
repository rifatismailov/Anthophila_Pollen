# Anthophila_Pollen

Правила для **DocScan**, які публікує [Anthophila_Hive](https://github.com/rifatismailov/Anthophila_Hive)
(простір `anthophila`). Поточна версія правил: **v1.0.15** (2026-12-25).

Кожна тека — окрема **редакція**: свій склад і свій підписаний пакет. ПК читають лише теку своєї редакції.

| Редакція | Склад | Тека |
|---|---|---|
| [Повна](full/) | policy DocScan, правила виявлення джерел, власні правила організації, критичні правила | `full/` |
| [Без критичних правил](nocrit/) | policy DocScan, правила виявлення джерел, власні правила організації | `nocrit/` |
| [Лише правила джерел](vendor/) | правила виявлення джерел | `vendor/` |
| [Винятки](lists/) | винятки | `lists/` |

## Як підключити ПК (DocScanUpdater, `updater.json`)

Адреса редакції для ПК: `https://raw.githubusercontent.com/rifatismailov/Anthophila_Pollen/main/<редакція>`.
Приклад — редакція `full`:

```json
{
  "mode": "github",
  "rules": { "mirror": { "url": "https://raw.githubusercontent.com/rifatismailov/Anthophila_Pollen/main/full" } }
}
```

* Правила з `rules.mirror.url` DocScan бере в будь-якому режимі; `"mode": "github"` — сама програма з
  [релізів DocScan](https://github.com/rifatismailov/yara-docscan/releases).
* ПК ставлять лише підписане: пакет правил — ключем `ed25519:2vfxMxxGiMm8CVAnXqC173tSP3FKFOS2tMIn8YBTM5k=` (вбудований у DocScan
  для правил). Підпис і sha256 кожного файлу перевіряються до
  встановлення; старішої версії за встановлену ПК не ставлять.
* Свої винятки (необов'язково, лише sha256) — окремим каналом з редакції `lists`:
  `"lists": { "url": "https://raw.githubusercontent.com/rifatismailov/Anthophila_Pollen/main/lists", "public_keys": [ "ed25519:38vUbyKunP0WdBwik2KP2RYJxI+mur24avZLWK2VX+o=" ] }`.
* Встановити вручну: `docscan-updater.exe -InstallRules DocScan-rules-bundle.zip` (файл з теки редакції).

Тут завжди лише остання версія кожної редакції; історія релізів — в Anthophila_Hive.
Не змінюйте файли вручну — ПК їх відкинуть; наступна публікація все одно перезапише теку.

<sub>Згенеровано Anthophila_Hive 0.3.0.</sub>
