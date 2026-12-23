---
title: "Testing for Cost Regressions: When an AI Feature Still Works, But Costs Ten Times More"
title_sr: "Testiranje regresija u troškovima: kada AI funkcionalnost i dalje radi, ali košta deset puta više"
date: 2026-12-23
time: 09:00
tags: [ai-in-qa, llm-testing, test-automation, cost-monitoring]
excerpt: AI features can get far more expensive without anyone touching the model or the prompt. Here's how to add cost regression checks to your QA process.
excerpt_sr: AI funkcionalnosti mogu postati mnogo skuplje, a da niko ne dira ni model ni prompt. Evo kako da provjere regresija u troškovima uvedete u svoj QA proces.
image: assets/blog/ai-cost-regression-testing-token-spend.jpg
---
A team ships a small, unrelated change to an AI feature — a new log line, a reordered list of tools, a timestamp added to the system prompt "for debugging." Every test passes. The feature answers exactly as before. Then the next invoice arrives, and the bill for that feature has tripled. Nobody changed the model or the prompt's meaning. The feature still works — it just quietly got far more expensive to run, and nothing in the test suite was built to notice.

This is a cost regression: a change that doesn't break functionality but breaks the economics of a feature. It's a blind spot most QA processes don't cover, because "does it still answer correctly" and "does it still cost what we expect" are different questions, and only the first one usually has a test.

![Illustration titled "Testing for Cost Regressions: When an AI Feature Still Works, But Costs Ten Times More". On the left, a green screen shows "Functional tests: 100% passed" with a friendly robot labeled "AI feature: working". In the middle, a code panel flags "Cache miss!" next to a "Timestamp before cache marker" comment, a gauge shows tokens jumping from 1,800 to 18,000, and a CI/CD pipeline reports "Token count assertion failed". On the right, a red screen shows a soaring cost chart labeled "Token cost: 10x spend!" with "Cost regression detected" warnings, while a developer at a desk holds a tablet that still says "Pass"](assets/blog/ai-cost-regression-testing-token-spend.jpg)

## Why AI features get silently more expensive

Most AI-powered features are billed per token — a token is roughly a chunk of a word, and providers charge per thousand or million tokens sent in (input) and generated back (output). Two mechanisms make that bill far more volatile than most teams expect.

**Prompt caching.** Providers let you reuse an identical block of text — typically a long, unchanging system prompt or set of tool definitions — across calls at a steep discount, often around a tenth of the normal input price. The catch is that the discount only applies if that block is byte-for-byte identical, in the same position, every single call. Insert one dynamic value before it — a timestamp, a request ID, a list of tools serialized in a different order because it came from an unordered set or dictionary — and the match breaks. The provider re-processes and fully bills the whole block, every time, with no error or warning. One widely shared account from a team running an agent described exactly this: a routine-looking commit added a current-timestamp line above an 18,000-token block of static tool schemas and documentation, and the bill tripled between one deploy and the next with no change in behavior.

**Runaway agent loops.** When an AI feature is built as an agent that calls tools, reasons, and calls more tools in a loop, a missing or misconfigured stop condition (an iteration limit left unset, say) means the agent keeps calling itself until some other limit stops it. Each iteration resends the growing conversation history, so cost grows with every pass until a single stuck session can cost many times a normal one.

Both bugs share the same shape: the feature's output looks fine in a spot check, so they pass ordinary QA, and only show up later as a number on a bill.

## A concrete example: a cache-breaking diff

Here's a simplified version of the kind of change that causes this, using an Anthropic-style prompt with a cache marker:

```python
# Before: static block is cacheable
messages = [
    {"role": "system", "content": [
        {"type": "text", "text": TOOL_SCHEMAS_AND_DOCS,
         "cache_control": {"type": "ephemeral"}}
    ]}
]

# After: looks harmless, breaks the cache
messages = [
    {"role": "system", "content": [
        {"type": "text", "text": f"Current time: {now()}\n"},
        {"type": "text", "text": TOOL_SCHEMAS_AND_DOCS,
         "cache_control": {"type": "ephemeral"}}
    ]}
]
```

The `cache_control` marker tells the provider "everything up to here can be cached." Caching works on the exact prefix up to that marker, so putting a timestamp in front of it changes the prefix on every call, and the cache never matches. The fix is just to move anything dynamic — timestamps, request IDs, user-specific context — after the cached, static block, and to make sure anything inside that static block (like a list of available tools) is always serialized in the same order. Nothing here is a logic bug a functional test would catch; the model still answers correctly either way.

## Pitfalls and limits

This isn't a replacement for functional or safety testing, and it comes with its own traps:

- **Noisy signals.** Cost per request can rise for good reasons — more users, longer legitimate answers, a new feature that needs more context — so a cost check needs a baseline and a reasonable threshold, not a one-size-fits-all alarm that fires on every change.
- **Live-call costs in CI.** Running your AI feature's test suite against the real model on every pull request burns real money on its own, and teams running large nightly regression suites against live models can spend more on testing than the feature itself costs in production. Measuring tokens doesn't require hitting the live model every time; where possible, record token counts from a smaller, representative sample instead.
- **No single owner.** Cost sits between engineering, QA, and finance, and if nobody explicitly owns "did this change make us more expensive," the question falls through the cracks even when the tooling exists.
- **It's a new discipline, not a mature one.** Token-level cost observability tools are still young and vary a lot between vendors, so expect to adapt whatever you build as the ecosystem matures.

## What to do next

1. **Add a token-count assertion to your golden test set.** Alongside checking that a fixed set of test prompts produces the right kind of answer, record the input and output token counts for each and fail the build if a run comes in meaningfully above the recorded baseline — the same idea as a performance regression test, just measured in tokens instead of milliseconds.
2. **Check cache hit rate, not just the cache's existence.** If your provider reports cache-read versus cache-write tokens, log that ratio per feature. A healthy cache hit rate dropping sharply after a deploy is one of the clearest early signals of exactly the bug described above.
3. **Put a hard ceiling on agent loops.** Make sure every agent has an explicit maximum number of iterations or tool calls, test that the limit actually triggers (not just that it's configured), and treat an unset or "unlimited" loop bound as a bug, the same way you'd treat a missing timeout.
4. **Review prompt-template diffs for cache placement.** When any system prompt, tool list, or agent scaffold changes, specifically check whether something dynamic got added before a cached, static block, and whether anything inside that block could now serialize in a different order.

## Sources

- [DEV Community: Your AI Agent's Bill Tripled Overnight. The Prompt Cache Broke, Not the Model.](https://dev.to/speed_engineer/your-ai-agents-bill-tripled-overnight-the-prompt-cache-broke-not-the-model-32b2)
- [Maxim AI: How to Monitor LLM API Costs in Production](https://www.getmaxim.ai/articles/how-to-monitor-llm-api-costs-in-production.md)
- [Braintrust: What is LLM cost management?](https://www.braintrust.dev/articles/what-is-llm-cost-management)
- [PyPI: llmdoctor — static cost-leak checks for LLM SDK calls](https://pypi.org/project/llmdoctor/)
- [LangChain forum: How are you handling runaway agent costs?](https://forum.langchain.com/t/how-are-you-handling-runaway-agent-costs/3913)

<!--sr-->
Tim objavi malu, nepovezanu izmjenu na AI funkcionalnosti — novu liniju u logu, drugačiji redoslijed liste alata, vremensku oznaku dodatu u sistemski prompt „radi debagovanja“. Svi testovi prolaze. Funkcionalnost odgovara tačno kao i prije. Onda stigne sljedeći račun, a trošak za tu funkcionalnost se utrostručio. Niko nije mijenjao model niti smisao prompta. Funkcionalnost i dalje radi — samo je tiho postala mnogo skuplja za pokretanje, a ništa u testovima nije napravljeno da to primijeti.

To je regresija u troškovima: izmjena koja ne kvari funkcionalnost, ali kvari ekonomiju te funkcionalnosti. To je slijepa tačka koju većina QA procesa ne pokriva, jer su „da li i dalje odgovara tačno“ i „da li i dalje košta koliko očekujemo“ različita pitanja, a test obično postoji samo za prvo.

![Ilustracija sa naslovom „Testing for Cost Regressions: When an AI Feature Still Works, But Costs Ten Times More“. Lijevo, zeleni ekran prikazuje „Functional tests: 100% passed“ i prijateljskog robota sa natpisom „AI feature: working“. U sredini, panel sa kodom označava „Cache miss!“ pored komentara „Timestamp before cache marker“, mjerač pokazuje skok tokena sa 1.800 na 18.000, a CI/CD pipeline javlja „Token count assertion failed“. Desno, crveni ekran prikazuje grafikon troškova koji naglo raste, sa natpisom „Token cost: 10x spend!“ i upozorenjima „Cost regression detected“, dok programer za stolom drži tablet na kojem i dalje piše „Pass“](assets/blog/ai-cost-regression-testing-token-spend.jpg)

## Zašto AI funkcionalnosti tiho poskupljuju

Većina AI funkcionalnosti naplaćuje se po tokenu — token je otprilike dio riječi, a provajderi naplaćuju po hiljadu ili milion tokena poslatih (ulaz) i generisanih nazad (izlaz). Dva mehanizma čine taj račun mnogo nestabilnijim nego što većina timova očekuje.

**Keširanje prompta.** Provajderi omogućavaju da se identičan blok teksta — obično dugačak, nepromjenljiv sistemski prompt ili skup definicija alata — ponovo koristi između poziva uz veliki popust, često oko desetine uobičajene cijene ulaza. Kvaka je u tome što popust važi samo ako je taj blok identičan bajt po bajt, na istoj poziciji, u svakom pojedinačnom pozivu. Ubacite jednu dinamičku vrijednost ispred njega — vremensku oznaku, ID zahtjeva, listu alata serijalizovanu drugačijim redoslijedom jer je došla iz neuređenog skupa ili rječnika — i poklapanje se gubi. Provajder ponovo obrađuje i punom cijenom naplaćuje cijeli blok, svaki put, bez greške ili upozorenja. Jedan često dijeljen opis tima koji pokreće agenta opisuje upravo ovo: commit koji je izgledao rutinski dodao je liniju sa trenutnim vremenom iznad bloka od 18.000 tokena sa statičkim šemama alata i dokumentacijom, i račun se utrostručio između jednog i sljedećeg deploya, bez ikakve promjene u ponašanju.

**Agentske petlje koje se otmu kontroli.** Kada je AI funkcionalnost napravljena kao agent koji poziva alate, rezonuje i u petlji poziva još alata, nedostajući ili pogrešno podešen uslov zaustavljanja (recimo, nepostavljeno ograničenje broja iteracija) znači da agent nastavlja da poziva sam sebe dok ga neko drugo ograničenje ne zaustavi. Svaka iteracija ponovo šalje sve dužu istoriju razgovora, pa trošak raste sa svakim prolazom, sve dok jedna zaglavljena sesija ne košta višestruko više od normalne.

Obje greške imaju isti oblik: izlaz funkcionalnosti izgleda u redu pri nasumičnoj provjeri, pa prolaze uobičajeni QA, a pojave se tek kasnije kao broj na računu.

## Konkretan primjer: diff koji kvari keš

Evo pojednostavljene verzije izmjene koja ovo izaziva, u stilu Anthropic prompta sa oznakom za keš:

```python
# Before: static block is cacheable
messages = [
    {"role": "system", "content": [
        {"type": "text", "text": TOOL_SCHEMAS_AND_DOCS,
         "cache_control": {"type": "ephemeral"}}
    ]}
]

# After: looks harmless, breaks the cache
messages = [
    {"role": "system", "content": [
        {"type": "text", "text": f"Current time: {now()}\n"},
        {"type": "text", "text": TOOL_SCHEMAS_AND_DOCS,
         "cache_control": {"type": "ephemeral"}}
    ]}
]
```

Oznaka `cache_control` govori provajderu „sve do ovog mjesta može da se kešira“. Stavljanje vremenske oznake ispred te oznake znači da se sadržaj ispred keširanog bloka mijenja u svakom pozivu, pa se keš nikad ne poklopi. Rješenje je jednostavno: sve dinamičko — vremenske oznake, ID-jeve zahtjeva, kontekst specifičan za korisnika — premjestite iza keširanog, statičkog bloka, i pobrinite se da se sve unutar tog statičkog bloka (na primjer lista dostupnih alata) uvijek serijalizuje istim redoslijedom. Ništa od ovoga nije logička greška koju bi funkcionalni test uhvatio; model i dalje odgovara tačno u oba slučaja.

## Zamke i ograničenja

Ovo nije zamjena za funkcionalno ili bezbjednosno testiranje, i nosi svoje zamke:

- **Signali sa dosta šuma.** Trošak po zahtjevu može da poraste iz dobrih razloga — više korisnika, duži legitimni odgovori, nova funkcionalnost kojoj treba više konteksta — pa provjeri troškova treba osnovna vrijednost (baseline) i razuman prag, a ne univerzalni alarm koji se oglasi na svaku izmjenu.
- **Troškovi pravih poziva u CI-ju.** Pokretanje testova AI funkcionalnosti nad pravim modelom na svakom pull requestu samo po sebi troši pravi novac, a timovi koji svake noći pokreću velike regresione testove nad pravim modelima mogu potrošiti više na testiranje nego što sama funkcionalnost košta u produkciji. Mjerenje tokena ne zahtijeva da svaki put pozovete pravi model; gdje god je moguće, bilježite broj tokena na manjem, reprezentativnom uzorku.
- **Nema jasnog vlasnika.** Troškovi se nalaze između inženjeringa, QA-a i finansija, i ako niko eksplicitno nije zadužen za pitanje „da li nas je ova izmjena poskupila“, ono propadne kroz pukotine čak i kada alati postoje.
- **Ovo je nova disciplina, ne zrela.** Alati za praćenje troškova na nivou tokena su još mladi i dosta se razlikuju od proizvođača do proizvođača, pa očekujte da ćete ono što napravite prilagođavati kako ekosistem sazrijeva.

## Šta dalje

1. **Dodajte provjeru broja tokena u svoj „zlatni“ skup testova.** Pored provjere da fiksni skup test promptova daje odgovarajuću vrstu odgovora, zabilježite broj ulaznih i izlaznih tokena za svaki i oborite build ako je pokretanje primjetno iznad zabilježene osnovne vrijednosti — ista ideja kao test regresije performansi, samo mjereno u tokenima umjesto u milisekundama.
2. **Pratite stopu pogodaka keša, ne samo da keš postoji.** Ako vaš provajder prijavljuje tokene pročitane iz keša nasuprot tokenima upisanim u keš, bilježite taj odnos po funkcionalnosti. Nagli pad inače zdrave stope pogodaka keša nakon deploya jedan je od najjasnijih ranih signala upravo greške opisane gore.
3. **Postavite tvrdu gornju granicu za agentske petlje.** Pobrinite se da svaki agent ima eksplicitan maksimalan broj iteracija ili poziva alata, testirajte da se ograničenje zaista aktivira (a ne samo da je podešeno), i nepostavljenu ili „neograničenu“ granicu petlje tretirajte kao grešku, isto kao što biste tretirali nedostajući timeout.
4. **Pregledajte izmjene šablona prompta zbog pozicije keša.** Kad god se promijeni sistemski prompt, lista alata ili struktura agenta, posebno provjerite da li je nešto dinamičko dodato ispred keširanog, statičkog bloka, i da li bi se nešto unutar tog bloka sada moglo serijalizovati drugačijim redoslijedom.

## Izvori

- [DEV Community: Your AI Agent's Bill Tripled Overnight. The Prompt Cache Broke, Not the Model.](https://dev.to/speed_engineer/your-ai-agents-bill-tripled-overnight-the-prompt-cache-broke-not-the-model-32b2)
- [Maxim AI: How to Monitor LLM API Costs in Production](https://www.getmaxim.ai/articles/how-to-monitor-llm-api-costs-in-production.md)
- [Braintrust: What is LLM cost management?](https://www.braintrust.dev/articles/what-is-llm-cost-management)
- [PyPI: llmdoctor — static cost-leak checks for LLM SDK calls](https://pypi.org/project/llmdoctor/)
- [LangChain forum: How are you handling runaway agent costs?](https://forum.langchain.com/t/how-are-you-handling-runaway-agent-costs/3913)
