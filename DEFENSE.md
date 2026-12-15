# DEFENSE — Завдання 1: ER-модель передзамовлення обіду в офісі

**1. Що я просив у AI.** Задати питання стосовно теми, яку я вибрав, і зробити діаграму. Промпти: [`task1/ai/00-prompt.md`](task1/ai/00-prompt.md), мої відповіді — [`task1/ai/`](task1/ai/).

**2. Топ-3 розбіжності, які я знайшов і виправив** (spec ↔ вихід AI; повний список — [`task1/audit.md`](task1/audit.md)):

| # | Що було не так (проти якого пункту spec) | Мій слід (промпт / фідбек / дод. spec) | Виправлення (коміт) |
| - | ---------------------------------------- | -------------------------------------- | ------------------- |
| 1 | _(буде)_ | [`ai/04-audit.md`](task1/ai/04-audit.md) п. 2 · v1→v2: [`ai/03-er-v1.md`](task1/ai/03-er-v1.md) → [`ai/05-er-v2.md`](task1/ai/05-er-v2.md) | [`93c1bca`](https://github.com/illia-kozlovskuy/Labs-lunch/commit/93c1bcaed92b4a8f1ba109c816f2310c98738f7d) |
| 2 | _(буде)_ | [`ai/04-audit.md`](task1/ai/04-audit.md) п. 3 · v2→v3: [`ai/06-er-v3.md`](task1/ai/06-er-v3.md) | [`424c98d`](https://github.com/illia-kozlovskuy/Labs-lunch/commit/424c98dacfe9cf6c53b94ad5cb1a7e95e3ac5253) |
| 3 | _(буде)_ | [`ai/04-audit.md`](task1/ai/04-audit.md) п. 4 · v3→v4: [`ai/07-er-v4.md`](task1/ai/07-er-v4.md) | [`630eaf3`](https://github.com/illia-kozlovskuy/Labs-lunch/commit/630eaf3aae8286647af49a3d4c83694721d6e139) |

**3. Ключове рішення:** те, що замовлення може бути і комплексом, і окремими стравами. У кожної людини свій смак, і це дуже важливо: бувають алергії, або люди просто не переносять смак, наприклад, чорносливу. ([`adr/0004-many-orders-per-day.md`](task1/adr/0004-many-orders-per-day.md))

**4. Перевірка:** _(буде)_
