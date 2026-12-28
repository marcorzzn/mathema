# mathema

Voci di matematica scritte in tre forme parallele: linguaggio naturale, notazione simbolica e Lean 4. Le voci sono ordinate secondo la [Mathematics Subject Classification 2020](https://msc2020.org/) (MSC) e collegate dalle loro dipendenze logiche.

*Mathematical entries in natural language, symbolic notation and Lean 4, organised by MSC 2020. Content is mainly in Italian and English.*

**Sito:** https://marcorzzn.github.io/mathema/

## Stato

Versione attuale: 0.2.0, in sviluppo sul ramo `main`.

| | |
|---|---|
| Voci | 11, sui numeri primi (`11A41`), la fattorizzazione unica (`11A51`) e l'irrazionalità (`11J72`) |
| Classificazione | 63 aree MSC; sottoaree e voci presenti solo in parte |
| Lingue dei testi | italiano, inglese, spagnolo, arabo |
| Lingue dell'interfaccia | 10 |
| Formalizzazione | Lean 4 (v4.15.0) con Mathlib |

Ogni blocco Lean riporta il proprio stato:

- `compiled`: il file Lean associato compila su GitHub Actions senza `sorry`. Non tutti i blocchi mostrati nel sito sono già contenuti in quel file.
- `unverified`: codice in attesa di compilazione.
- `has_sorry`: dimostrazione incompleta.
- `statement_only`: solo l'enunciato o un rimando a Mathlib.
- `none`: nessuna formalizzazione.

I codici con il punto, come `11J72.1`, sono un'estensione di mathema e non fanno parte della MSC.

## Uso locale

Serve Node.js 22.

```bash
npm install --legacy-peer-deps
npm run dev        # http://localhost:3000
npm run validate   # controlla i contenuti
npm run build      # genera il sito in dist/
```

Il pannello di IA è facoltativo e funziona solo in locale, con una chiave Gemini in `.env`. I suoi risultati non entrano nelle voci.

## Struttura

| Percorso | Contenuto |
|---|---|
| `content/` | voci, classificazione MSC, traduzioni dell'interfaccia |
| `lean/` | formalizzazioni |
| `schema/` | formato delle voci |
| `scripts/` | controlli e generazione dei dati |
| `src/` | sito |
| `docs/` | guide: [aggiungere una voce](docs/adding-a-node.md), [aggiungere una lingua](docs/adding-a-language.md), [regole del progetto](docs/invariants.md) |
| `public/assets/aistudio/` | archivio: primo prototipo, non più aggiornato |

## Licenza

© 2026 Marco Razzano. Uso consentito senza scopi commerciali e con citazione dell'autore.

- Contenuti: [CC BY-NC-SA 4.0](LICENSE-CONTENT.txt)
- Codice e formalizzazioni: [PolyForm Noncommercial 1.0.0](LICENSE-CODE.txt)

Come citare e materiale di terzi: [LICENSE.md](LICENSE.md).
