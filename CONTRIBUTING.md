# Contributing to ARA 3059 · Fantasy Guide · Labyrinths

Thank you for joining the tour. ARA 3059 is a single-page, local-first Fantasy Guide: it runs entirely in the browser, stores favorites, notes and scores only in `localStorage` under the `ara3059:` prefix, and never sends anything to a server. Contributions should preserve that contract — a good guide never loses the traveler's thread.

## Ground rules

- **Local-first, always.** No analytics, no network calls, no external fonts or scripts. If a feature needs the network, it does not belong in this repository.
- **Trilingual parity (EN / PT / ES).** Every user-facing string must exist in English, Portuguese and Spanish. When you add or change a fact, a quiz question, an oracle line, a session prompt or a UI label, update all three languages in the same commit, and keep `README.md`, `README.pt-BR.md` and `README.es.md` in step.
- **Guide, don't spoil.** New prompts and scenarios should help travelers notice thresholds, turnings, dead ends, guardians, centers and returns — not hand them a finished interpretation. Facts should be true and searchable; the fantasy is in the walking.
- **Accessible by default.** Keep keyboard navigation working, maintain visible focus states, and never rely on color alone to mark a favorite stop or a completed station.

## Making a change

1. Edit `index.html` for the agent itself, `docs/guide.md` for the usage guide, or `examples/scenarios.md` for new guided-tour scenarios.
2. Run the test suite before committing:

   ```sh
   node tests/run.mjs
   ```

   The tests check that the page is self-contained, that all three languages are present, and that the `ara3059:` storage prefix is used consistently.
3. Write a commit message that names the stop you added to the tour, e.g. `Add cathedral labyrinth fact in EN/PT/ES`.
4. Open a pull request; CI runs `node tests/run.mjs` on every push and pull request.

## Style notes

- Prefer concrete guidance over vague wonder: name the station, the choice and the thread.
- Keep session prompts answerable in one honest line; the guide asks, the traveler walks.
- Do not rename existing `localStorage` keys; travelers' notes live there.

## Português

Obrigado por entrar na visita guiada. O ARA 3059 é um Guia de Fantasia de página única e local-first: roda inteiramente no navegador, guarda favoritos, notas e pontuações apenas no `localStorage` com o prefixo `ara3059:` e nunca envia nada a um servidor. Toda mudança visível deve existir em EN, PT e ES no mesmo commit (paridade i18n), incluindo os três READMEs. Novos comandos e cenários devem ajudar o viajante a perceber limiares, curvas, becos, guardiões, centros e retornos — sem entregar uma interpretação pronta. Antes de commitar, rode `node tests/run.mjs`; a CI executa o mesmo comando a cada push e pull request. Não renomeie chaves existentes do `localStorage` — as notas dos viajantes moram nelas.

## Español

Gracias por unirte a la visita guiada. ARA 3059 es una Guía de Fantasía de una sola página y local-first: funciona por completo en el navegador, guarda favoritos, notas y puntuaciones solo en `localStorage` con el prefijo `ara3059:` y nunca envía nada a un servidor. Todo cambio visible debe existir en EN, PT y ES en el mismo commit (paridad i18n), incluidos los tres README. Las consignas y escenarios nuevos deben ayudar al viajero a notar umbrales, curvas, callejones, guardianes, centros y regresos, sin entregar una interpretación ya hecha. Antes de hacer commit, ejecuta `node tests/run.mjs`; la CI corre el mismo comando en cada push y pull request. No renombres las claves existentes de `localStorage`: allí viven las notas de los viajeros.
