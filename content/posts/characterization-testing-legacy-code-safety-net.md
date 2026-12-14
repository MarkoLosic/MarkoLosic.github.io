---
title: "Characterization Testing: How to Put a Safety Net Under Code Nobody Dares to Touch"
title_sr: "Characterization testiranje: kako postaviti sigurnosnu mrežu ispod koda koji niko ne smije da dira"
date: 2026-12-14
time: 09:00
tags: [qa, test-automation, legacy-code, characterization-testing, golden-master]
excerpt: A practical guide to characterization (golden master) testing: capturing what untested legacy code actually does, so you can change it without guessing what breaks.
excerpt_sr: Praktičan vodič kroz characterization (golden master) testiranje: kako zabilježiti šta netestirani legacy kod zaista radi, da bi mogao da ga mijenjaš bez nagađanja šta će puknuti.
image: assets/blog/characterization-testing-legacy-code-safety-net.jpg
---
Every codebase has at least one function like this: a pricing calculator, a report generator, a tax rule, something nobody fully understands anymore, with no tests, that everyone is afraid to touch because nobody knows what else it's quietly doing. The usual advice — "just write tests first" — doesn't work here, because to write a normal test you have to know what the code is *supposed* to do, and that's exactly what's been lost. Characterization testing is the technique for this specific situation: instead of testing what the code should do, you test what it actually does right now, so you have something to check your work against when you change it.

![Illustration: a tangle of old servers, gauges and cables hangs from rusty scaffolding, with loose parts falling into a glowing golden safety net labeled "Golden Master", "Baseline", "Input / Output" and "Characterization Test", while engineers with laptops on platforms on both sides hold the net in place](assets/blog/characterization-testing-legacy-code-safety-net.jpg)

## What a characterization test actually checks

A characterization test (also called a golden master test) doesn't assert correctness. It asserts *sameness*. You run the existing code with a set of real inputs, record whatever it outputs, and save that recorded output as your baseline — the "golden master." From then on, the test simply re-runs the code and compares the new output to the saved one. If they match, nothing changed. If they don't, something did, and now you have to decide whether that's the refactor working as intended or a regression.

This is a useful inversion of normal testing. A regular test says "input X should produce output Y, because that's the requirement." A characterization test says "input X currently produces output Y, whatever that's worth, and I want to know the moment that stops being true." It's deliberately agnostic about whether Y is correct — it only cares that it stays the same while you're not trying to change behavior.

A simplified example, using a legacy shipping-cost function nobody wants to open:

```python
import json

# Step 1: capture current behavior across a representative set of inputs
cases = [
    {"weight_kg": 0.5, "country": "US", "express": False},
    {"weight_kg": 0.5, "country": "US", "express": True},
    {"weight_kg": 12, "country": "DE", "express": False},
    {"weight_kg": 0, "country": "XX", "express": False},  # edge case
]

baseline = [
    {"input": c, "output": calculate_shipping_cost(**c)} for c in cases
]
with open("shipping_cost.golden.json", "w") as f:
    json.dump(baseline, f, indent=2)

# Step 2: the actual test, run on every future change
def test_shipping_cost_matches_golden_master():
    with open("shipping_cost.golden.json") as f:
        golden = json.load(f)
    for record in golden:
        actual = calculate_shipping_cost(**record["input"])
        assert actual == record["output"], f"changed for {record['input']}"
```

The inputs matter more than the code here: a handful of realistic cases plus a deliberately odd one (an unrecognized country code, a zero weight) is more useful than one happy-path run, because an edge case is exactly where a "harmless" refactor tends to quietly change behavior.

## Getting legacy code to run under test in the first place

Before you can capture anything, the code has to be runnable in isolation — and legacy code is often wired directly into a database, a clock, or some other system that makes that hard. Software engineer Michael Feathers, who popularized this whole approach in his book on working with legacy code, calls the place where you can substitute that kind of dependency a "seam": a spot where you can swap in a fake version of something without editing the code itself. A function that calls `datetime.now()` directly has no seam; one that accepts a clock as a parameter does. Finding or creating one seam — often just enough to pass in a fake database connection or a fixed timestamp — is usually the real unblocker, more than the test-writing itself.

## Pitfalls and limits

A golden master test proves nothing about correctness — it only proves that output hasn't changed. If the legacy function has a bug, the characterization test will faithfully capture that bug and then fail the moment someone accidentally fixes it. Review the captured baseline before you trust it; don't assume "it matched" means "it's right."

Non-determinism is the other recurring trap. Timestamps, random IDs, locale-formatted numbers, or hash ordering will make the same logical output look different on every run, producing a test that fails for reasons that have nothing to do with the code you changed. These values need to be normalized or masked out of both the recorded baseline and the new output before comparing them, or the test becomes too flaky to trust.

Golden master tests also tend to accumulate as large, unreviewed snapshot files — useful as a temporary net, but a poor long-term test suite, since nobody reads a 500-line recorded output closely enough to notice a wrong value buried in it. Treat them as scaffolding for a specific refactor, not as a permanent replacement for tests that check actual requirements.

## What to do next

1. Pick one untested function you're genuinely nervous about changing, not a random easy one — the fear is usually a sign it's worth the exercise.
2. Capture its output across 5–10 realistic inputs, including at least one edge case, and save that as your baseline before you write a single line of the refactor.
3. Find or introduce one seam so the function can run in a test harness without its real dependencies, and mask any non-deterministic values before comparing outputs.
4. Once the refactor is done and the characterization tests pass, replace them over time with real tests that assert what the code *should* do — don't leave the golden master as the permanent safety net.

## Sources

- [Characterization test — Wikipedia](https://en.wikipedia.org/wiki/Characterization_test)
- [Legacy Seam — Martin Fowler](https://martinfowler.com/bliki/LegacySeam.html)
- [J.B. Rainsberger, "Surviving Legacy Code with Golden Master and Sampling"](http://blog.thecodewhisperer.com/permalink/surviving-legacy-code-with-golden-master-and-sampling)
- Michael Feathers, *Working Effectively with Legacy Code*

<!--sr-->
Svaki projekat ima bar jednu ovakvu funkciju: kalkulator cijena, generator izvještaja, poresko pravilo — nešto što više niko u potpunosti ne razumije, bez ijednog testa, i što svi izbjegavaju da diraju jer niko ne zna šta još tiho radi u pozadini. Uobičajeni savjet — „prvo napiši testove“ — ovdje ne pali, jer da bi napisao običan test moraš da znaš šta kod *treba* da radi, a upravo je to znanje izgubljeno. Characterization testiranje je tehnika baš za ovu situaciju: umjesto da testiraš šta kod treba da radi, testiraš šta on zaista radi upravo sada, pa imaš sa čim da uporediš svoj rad kad počneš da ga mijenjaš.

![Ilustracija: splet starih servera, mjerača i kablova visi sa zarđale skele, a dijelovi koji otpadaju padaju u svijetleću zlatnu sigurnosnu mrežu sa natpisima „Golden Master“, „Baseline“, „Input / Output“ i „Characterization Test“, dok inženjeri sa laptopovima na platformama sa obje strane drže mrežu na mjestu](assets/blog/characterization-testing-legacy-code-safety-net.jpg)

## Šta characterization test zapravo provjerava

Characterization test (zove se i golden master test) ne provjerava ispravnost. On provjerava *istost*. Pokreneš postojeći kod sa skupom stvarnih ulaza, zabilježiš šta god da vrati i sačuvaš taj zapis kao polaznu tačku (baseline) — „golden master“. Od tog trenutka test samo ponovo pokreće kod i poredi novi izlaz sa sačuvanim. Ako se poklapaju, ništa se nije promijenilo. Ako se ne poklapaju, nešto jeste, i sad moraš da odlučiš da li je to refaktor koji radi kako je zamišljeno ili regresija.

Ovo je korisno izvrtanje uobičajenog testiranja. Običan test kaže „ulaz X treba da da izlaz Y, jer to traži zahtjev“. Characterization test kaže „ulaz X trenutno daje izlaz Y, koliko god to vrijedilo, i želim da znam onog trenutka kad to prestane da važi“. Namjerno ga ne zanima da li je Y tačan — zanima ga samo da Y ostane isti dok ne pokušavaš da mijenjaš ponašanje.

Pojednostavljen primjer, na staroj funkciji za obračun troškova dostave koju niko ne želi da otvori:

```python
import json

# Korak 1: zabilježi trenutno ponašanje na reprezentativnom skupu ulaza
cases = [
    {"weight_kg": 0.5, "country": "US", "express": False},
    {"weight_kg": 0.5, "country": "US", "express": True},
    {"weight_kg": 12, "country": "DE", "express": False},
    {"weight_kg": 0, "country": "XX", "express": False},  # granični slučaj
]

baseline = [
    {"input": c, "output": calculate_shipping_cost(**c)} for c in cases
]
with open("shipping_cost.golden.json", "w") as f:
    json.dump(baseline, f, indent=2)

# Korak 2: sam test, koji se pokreće pri svakoj budućoj izmjeni
def test_shipping_cost_matches_golden_master():
    with open("shipping_cost.golden.json") as f:
        golden = json.load(f)
    for record in golden:
        actual = calculate_shipping_cost(**record["input"])
        assert actual == record["output"], f"changed for {record['input']}"
```

Ovdje su ulazi važniji od samog koda: šačica realnih slučajeva plus jedan namjerno čudan (nepoznat kod države, težina nula) vrijedi više od jednog prolaza kroz „srećan put“, jer su granični slučajevi upravo mjesto gdje „bezazlen“ refaktor obično tiho promijeni ponašanje.

## Kako uopšte pokrenuti legacy kod pod testom

Prije nego što bilo šta zabilježiš, kod mora moći da se pokrene izolovano — a legacy kod je često direktno vezan za bazu, sistemski sat ili neki drugi sistem koji to otežava. Softverski inženjer Michael Feathers, koji je ovaj pristup popularizovao u svojoj knjizi o radu sa legacy kodom, mjesto na kojem možeš da zamijeniš takvu zavisnost naziva „seam“ (šav): tačka na kojoj možeš da ubaciš lažnu verziju nečega bez mijenjanja samog koda. Funkcija koja direktno poziva `datetime.now()` nema šav; funkcija koja prima sat kao parametar ima. Pronalaženje ili pravljenje jednog šava — često taman dovoljno da proslijediš lažnu konekciju na bazu ili fiksni timestamp — obično je ono što zaista otključa posao, više nego samo pisanje testa.

## Zamke i ograničenja

Golden master test ne dokazuje ništa o ispravnosti — dokazuje samo da se izlaz nije promijenio. Ako legacy funkcija ima bag, characterization test će ga vjerno zabilježiti, a zatim pasti onog trenutka kad ga neko slučajno popravi. Pregledaj zabilježeni baseline prije nego što mu povjeruješ; nemoj pretpostaviti da „poklapa se“ znači „tačno je“.

Nedeterminizam je druga zamka koja se stalno ponavlja. Timestampovi, nasumični ID-jevi, brojevi formatirani po lokalnim podešavanjima ili redoslijed u hash strukturama učiniće da isti logički izlaz izgleda drugačije pri svakom pokretanju, pa dobiješ test koji pada iz razloga koji nemaju veze sa kodom koji si mijenjao. Te vrijednosti treba normalizovati ili maskirati i u zabilježenom baselineu i u novom izlazu prije poređenja, inače test postane previše nestabilan (flaky) da bi mu se vjerovalo.

Golden master testovi takođe imaju tendenciju da se nagomilaju u velike, nepregledane snapshot fajlove — korisne kao privremena mreža, ali loše kao dugoročni skup testova, jer niko ne čita zabilježeni izlaz od 500 linija dovoljno pažljivo da primijeti pogrešnu vrijednost zakopanu u njemu. Tretiraj ih kao skelu za jedan konkretan refaktor, a ne kao trajnu zamjenu za testove koji provjeravaju stvarne zahtjeve.

## Šta dalje

1. Izaberi jednu netestiranu funkciju koje se zaista plašiš da mijenjaš, a ne neku nasumičnu laku — taj strah je obično znak da se vježba isplati.
2. Zabilježi njen izlaz za 5–10 realnih ulaza, uključujući bar jedan granični slučaj, i sačuvaj to kao baseline prije nego što napišeš ijednu liniju refaktora.
3. Pronađi ili uvedi jedan šav kako bi funkcija mogla da se pokrene u test okruženju bez svojih stvarnih zavisnosti, i maskiraj sve nedeterminističke vrijednosti prije poređenja izlaza.
4. Kad je refaktor gotov i characterization testovi prolaze, postepeno ih zamijeni pravim testovima koji provjeravaju šta kod *treba* da radi — ne ostavljaj golden master kao trajnu sigurnosnu mrežu.

## Izvori

- [Characterization test — Wikipedia](https://en.wikipedia.org/wiki/Characterization_test)
- [Legacy Seam — Martin Fowler](https://martinfowler.com/bliki/LegacySeam.html)
- [J.B. Rainsberger, „Surviving Legacy Code with Golden Master and Sampling“](http://blog.thecodewhisperer.com/permalink/surviving-legacy-code-with-golden-master-and-sampling)
- Michael Feathers, *Working Effectively with Legacy Code*
