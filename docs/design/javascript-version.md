# Design: a JavaScript version of Privacy Service

Status: proposal, 2026-12-10. Open for review by the maintainers of this repository.

## Why

Privacy Service runs server-side in Python (Presidio, spaCy, ai4privacy, EDS-NLP). That is the right
place for batch work and for the API, but it cannot answer one need that keeps coming back:
**pseudonymise a text before it leaves the person's device**. A public-facing chat (a citizen
assistant, an embedded agent widget) can then promise that identifiers never leave the browser, and
the model and the platform only ever see placeholders.

The first case is a citizen assistant on public-service procedures, where a person describes their
situation in free text (names, addresses, social security numbers, phone numbers). Its demo ships a
small rules-only pseudonymiser written for it (about 80 lines). It catches structured identifiers
and names announced by a civility or a family word, and misses a bare first name in the middle of a
sentence. This proposal turns that need into a maintained library, aligned with this one.

## Goals

- The same two operations as the Python service, `detect` and `anonymize`, plus what a client needs
  and the server does not: **reversible pseudonymisation**. Each value becomes a stable typed token
  (`[PERSON_1]`, `[PHONE_1]`), the mapping stays in memory on the device, and `restore` puts the
  values back into the answer before it is shown.
- **No network.** Nothing is sent anywhere. Model weights, when used, are served from the host's own
  origin. A strict Content Security Policy (`connect-src 'none'`, or the host alone) still holds.
- Runs in the **browser** first, then in **Node** and **Cloudflare Workers** (rules layer at least).
- **French first**, English second, like the Python defaults.
- **Measured against the Python service** on the same benchmark, per entity type, so the two never
  drift silently.

## Non-goals

- Replacing the Python service. It stays the reference, and the server-side pass for what a browser
  cannot do (large models, medical text with EDS-NLP).
- Anonymisation in the legal sense. Like the Python service, this is pseudonymisation: it reduces
  exposure, it does not make a text anonymous.

## Design

Three layers, each optional above the first, run in order, with their spans merged.

1. **Rules, with validation.** A port of the pattern recognizers the French defaults rely on:
   e-mail, phone (French and international), NIR with its key check, IBAN with the mod-97 check,
   SIREN and SIRET and card numbers with the Luhn check, dates, postal codes, street addresses.
   The checksums are what keep false positives low on numbers. Zero dependencies, a few kilobytes.
2. **Context rules.** Names and places introduced by a trigger: a civility (`M.`, `Mme`), “je
   m'appelle”, “mon fils”, “ma mère”, “né à”. Cheap, and they cover the most common way a
   person writes their own name in a request.
3. **A small NER model, loaded on demand.** A token-classification model exported to ONNX,
   quantised to int8, run with `onnxruntime-web` (WASM, WebGPU when available) or `transformers.js`.
   It catches what the first two miss: a bare first name, a company, a place. It is loaded lazily,
   only when the host asks for it, and the library falls back to layers 1 and 2 if it cannot load.

### API

```ts
import { createPseudonymizer } from '@bayesimpact/privacy'

const p = createPseudonymizer({ language: 'fr', model: false })   // model: false | 'auto' | URL
const { text, items } = await p.anonymize("Je m'appelle Fatima Benali, 06 12 34 56 78")
// text  -> "Je m'appelle [PERSON_1], [PHONE_1]"
// items -> [{ type: 'PERSON', start, end, value, token, layer: 'context' }, ...]
p.restore('Bonjour [PERSON_1] ...')   // back to clear values, on the device only
p.forget()                           // drop the mapping (new conversation)
```

Entity names follow the Python service's Presidio types (`PERSON`, `PHONE_NUMBER`,
`EMAIL_ADDRESS`, `LOCATION`, `FR_NIR`, `IBAN_CODE` and so on), so the two produce comparable output
and share the benchmark's mapping.

### Packaging

- `@bayesimpact/privacy`: layers 1 and 2, ESM, no dependency, browser, Node and Workers.
- `@bayesimpact/privacy-ner`: layer 3, the runtime and a pinned model, browser and Node.
- Lives in this repository under `js/`, so the rules, the test corpus and the benchmark are shared
  and reviewed together.

### Model choice: the open question

The repository's benchmark (Open PII Masking 500k, validation split, 22,466 rows) already says which
families do well. For `PERSON`, EDS-NLP reaches an F1 of 0.93, spaCy 0.70 and ai4privacy 0.63; on
phone numbers, ai4privacy (0.94) and EDS-NLP (0.96) are well above spaCy (0.54). The browser adds a
constraint the server does not have: **size and latency on a mid-range phone**. The spike therefore
compares, on that benchmark plus a French sample of free-text requests:

- an ONNX export of the EDS-NLP pseudonymisation model, if its architecture and licence allow it;
- a multilingual PII token classifier of the ai4privacy family, distilled or small;
- a generic French NER model (for example a CamemBERT-based one) for `PERSON` and `LOCATION` only.

Budget to start from: about 40 MB quantised, under 300 ms for a 500-character text on a mid-range
Android phone after the first load. The weights' licences are checked before anything ships.

## Testing

- **Parity tests**: the same inputs through the Python service and the JS library, rules layer by
  rules layer, in CI.
- **The benchmark in JS**: a script that runs the existing benchmark set through the JS library and
  writes the same JSON as `benchmark_results.json`, so the two tables sit side by side.
- **Round trip**: `restore(anonymize(x))` gives `x` back for every case of the test corpus.

## Milestones

1. Rules and context layers, with the reversible API and the round-trip tests. The citizen
   assistant's pseudonymiser is the seed.
2. The JS benchmark and the parity tests against the Python service.
3. The model spike: two or three candidates, size, latency and scores, and a recommendation.
4. Packages published, the citizen assistant switched to them, and an option in the platform's chat
   widget to pseudonymise before sending.

## Questions for the maintainers

- Is `js/` in this repository the right home, or a repository of its own?
- Who owns the spike and the model choice?
- Should the platform's chat widget offer client-side pseudonymisation as a setting, with this
  library behind it?
