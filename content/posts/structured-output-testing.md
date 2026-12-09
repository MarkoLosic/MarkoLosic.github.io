---
title: "Testing Structured AI Output: Where JSON Schemas Quietly Break"
title_sr: "Testiranje strukturisanog AI izlaza: gdje JSON šeme tiho pucaju"
date: 2026-12-09
time: 09:00
tags: [ai-in-qa, llm-testing, json-schema, test-automation]
excerpt: AI features that return data instead of text aren't automatically correct just because the data is well-formed. Here's where that assumption breaks, and how to test for it.
excerpt_sr: AI funkcije koje vraćaju podatke umjesto teksta nisu automatski tačne samo zato što su podaci uredno formatirani. Evo gdje ta pretpostavka puca i kako to testirati.
image: assets/blog/structured-output-testing.jpg
---
A growing share of AI features don't write back a paragraph for a person to read — they write back data for another piece of software to act on directly: an order summary, a support-ticket category, instructions for another program to run. That data is usually written as JSON, a plain-text format for labeled fields that looks like `{"status": "resolved"}` — simple enough that code can read it straight off, often without a person checking it first. The problem: most teams only test whether the AI's answer *looks* well-formed, not whether the data inside it is actually correct. Those are two different guarantees, and the gap between them is where a specific, testable class of AI bugs lives.

![Infographic: an AI model sends JSON through a schema validator that shows "Schema validation: pass", while four failures slip past it — type drift, cross-field contradiction, truncated output and hallucinated data — next to a three-layer test harness of syntax check, schema match and semantic and logic checks](assets/blog/structured-output-testing.jpg)

## "Valid JSON" isn't the same promise as "correct data"

AI providers typically offer two related but different features. Plain JSON mode (an instruction like "answer only in JSON") guarantees the reply is written in valid JSON — it won't crash a program trying to read it — and nothing more. Structured output modes go further and check the reply against a JSON Schema: a form template spelling out which fields are required, what type each one must be (text, a number, yes/no...), and that nothing extra sneaks in. JSON mode guarantees "written in the right format"; a schema guarantees "the form was filled in correctly." A test that only checks "did this parse without an error" is confirming the first, not the second — and plenty of production systems quietly assume they have the second when they've only confirmed the first.

## The failure modes a schema can, and can't, catch

**Type drift.** Testing of nested schemas across several current AI models found a recurring pattern: a field meant to hold a properly structured sub-section instead comes back as one long piece of text that merely *describes* that structure. It reads fine on the surface, because that text happens to itself be valid JSON — but a schema check correctly flags the wrong shape. Without that check, the mistake surfaces two steps later, when some other part of the system tries to pull a value directly out of what it wrongly assumed was already structured.

**Cross-field contradiction.** A schema checks each field in isolation — this one's text, that one's a number — but has no concept of whether fields agree with each other. A support-ticket classifier can legally hand back "status: resolved" next to "resolution date: none" in the same reply, and every individual field still passes. Catching that needs a second, separate check that looks at how fields relate to each other, not just their individual shapes.

**Getting cut off, or rejected outright.** If a model runs out of its allotted reply length partway through, what comes back starts out right and then stops mid-sentence. Separately, a schema written too loosely for a provider's strict checking mode can be rejected before the model ever sees the request. Both can look identical to "the model got it wrong" in a log, but the fix for each is completely different, and neither is really about the model's judgment.

**Forcing the format can cost you accuracy.** Making a model stick rigidly to a form narrows what it can say at each point while composing its answer, and that narrowing has been shown, in published research, to measurably hurt how often the underlying answer is correct — drops of several percentage points on reasoning tasks have been reported. One study on a math problem found accuracy swing by double digits depending on whether the form asked for the final answer before or after the model's working-out: asking up front cut the model off before it could reason its way there, the way a student forced to write the final number first, with no room to work the problem out, tends to do worse. The size of this cost varies by model and form, so measure it for your own case rather than assuming it.

## A minimal test harness

Here's what this looks like in a test suite: first check the reply is valid JSON at all, then check it against the schema, then run one hand-written check for a field-to-field contradiction a schema can't catch on its own.

```python
import json
from jsonschema import validate, ValidationError

def check_structured_response(raw_text, schema):
    try:
        data = json.loads(raw_text)
    except json.JSONDecodeError:
        return "invalid_json", None
    try:
        validate(instance=data, schema=schema)
    except ValidationError as e:
        return f"schema_violation: {e.message}", data
    # second layer: relationships a schema can't express
    if data.get("status") == "resolved" and not data.get("resolution_date"):
        return "cross_field_contradiction", data
    return "ok", data
```

In plain terms: the first check throws out anything that isn't JSON, the second throws out JSON that doesn't match the required form, and the third catches two fields disagreeing even though each looks fine alone. A real test suite needs cases that deliberately target all three gates — not just normal-looking inputs that happen to pass.

## Pitfalls and limits

Passing the schema check only tells you the shape is right, not that the content is right — a confidently wrong but correctly formatted answer sails straight through. Tightening the schema to catch more shape problems can quietly cost accuracy on the underlying task, so track "is the shape correct" and "is the answer correct" as two separate numbers, not one pass/fail. What works for one provider's strict mode often doesn't carry over to another's. And because none of this holds steady forever, a schema that passed cleanly last month needs re-checking, not assuming, after any model or provider update.

## What to do next

1. Add a schema check as a hard gate in the code path — not just "did it parse" — since the two catch entirely different failures.
2. Write a small set of field-to-field checks for every reply whose fields should logically agree.
3. Add test cases that deliberately cut a reply short or oversize the request — among the most common real-world ways structured output actually breaks.
4. Track "shape right" and "answer right" as two separate numbers whenever evaluating a new model version or schema change, and re-check both together.

## Sources

- [Benchmarking LLM Structured Outputs](https://dev.to/david_moores_cbc0233b7447/benchmarking-llm-structured-outputs-1ijc)
- [Your JSON Is Valid but Your Data Is Wrong: Five Failure Modes LLM Structured Outputs Won't Catch](https://towardsdatascience.com/your-json-is-valid-but-your-data-is-wrong-five-failure-modes-llm-structured-outputs-wont-catch/)
- [LLM Structured Output Validation in Python That Holds Up](https://dev.to/rosgluk/llm-structured-output-validation-in-python-that-holds-up-3inc)
- [The Hidden Cost of Structure: How Constrained Decoding Affects Language Model Performance](https://aclanthology.org/2025.ranlp-1.124)
- [Structured Output Fixed My JSON and Cut Math Accuracy by 18 Points](https://dev.to/vaibhav_mittal_ac22a2c5d6/structured-output-fixed-my-json-and-cut-math-accuracy-by-18-points-jm5)

<!--sr-->
Sve više AI funkcija ne vraća pasus teksta koji čita čovjek — vraćaju podatke na osnovu kojih neki drugi dio softvera direktno nešto radi: sažetak narudžbe, kategoriju tiketa podrške, instrukcije koje treba da izvrši drugi program. Ti podaci su obično zapisani kao JSON, običan tekstualni format sa označenim poljima koji izgleda ovako: `{"status": "resolved"}` — dovoljno jednostavan da ga kod pročita direktno, često bez da ga ijedan čovjek prethodno provjeri. Problem je u tome što većina timova testira samo da li AI odgovor *izgleda* uredno, a ne da li su podaci u njemu zaista tačni. To su dvije različite garancije, a u razmaku između njih živi jedna konkretna klasa AI bagova koja se može testirati.

![Infografika: AI model šalje JSON kroz validator šeme koji pokazuje „Schema validation: pass“, dok pored njega prolaze četiri greške — type drift, kontradikcija između polja, odsječen izlaz i izmišljeni podaci — a pored je test harness u tri sloja: provjera sintakse, poklapanje sa šemom i semantičke i logičke provjere](assets/blog/structured-output-testing.jpg)

## „Validan JSON“ nije isto obećanje kao „tačni podaci“

AI provajderi obično nude dvije srodne, ali različite funkcije. Obični JSON mod (instrukcija tipa „odgovaraj samo u JSON-u“) garantuje da je odgovor napisan kao validan JSON — neće srušiti program koji pokušava da ga pročita — i ništa više od toga. Modovi za strukturisani izlaz idu korak dalje i provjeravaju odgovor prema JSON šemi (JSON Schema): šablonu obrasca koji tačno kaže koja polja su obavezna, kog tipa svako mora biti (tekst, broj, da/ne...) i da se ništa višak ne ušunja. JSON mod garantuje „napisano u pravom formatu“; šema garantuje „obrazac je ispravno popunjen“. Test koji provjerava samo „da li se ovo parsiralo bez greške“ potvrđuje prvo, a ne drugo — a mnogi produkcijski sistemi tiho pretpostavljaju da imaju drugo, iako su potvrdili samo prvo.

## Greške koje šema može, i ne može, da uhvati

**Type drift (pomjeranje tipa).** Testiranje ugniježđenih šema na nekoliko aktuelnih AI modela pokazalo je obrazac koji se ponavlja: polje koje treba da sadrži pravilno strukturisan pod-dio umjesto toga stigne kao jedan dugačak komad teksta koji tu strukturu samo *opisuje*. Na prvi pogled sve izgleda u redu, jer je i taj tekst sam po sebi validan JSON — ali provjera šeme ispravno prijavi pogrešan oblik. Bez te provjere, greška izađe na vidjelo dva koraka kasnije, kad neki drugi dio sistema pokuša da izvuče vrijednost direktno iz nečega za šta je pogrešno pretpostavio da je već strukturisano.

**Kontradikcija između polja.** Šema provjerava svako polje zasebno — ovo je tekst, ono je broj — ali nema pojma da li se polja međusobno slažu. Klasifikator tiketa podrške može sasvim legalno da vrati „status: riješeno“ pored „datum rješavanja: nema“ u istom odgovoru, i svako pojedinačno polje i dalje prolazi. Da bi se to uhvatilo, potrebna je druga, odvojena provjera koja gleda kako se polja odnose jedno prema drugom, a ne samo njihov pojedinačni oblik.

**Odsječen odgovor, ili odbijen u startu.** Ako modelu ponestane dozvoljene dužine odgovora negdje na pola, ono što stigne počne ispravno pa se prekine usred rečenice. Odvojeno od toga, šema koja je napisana previše labavo za strogi mod provjere kod nekog provajdera može biti odbijena prije nego što model uopšte vidi zahtjev. U logu oba slučaja mogu izgledati identično kao „model je pogriješio“, ali je rješenje za svaki potpuno drugačije, i nijedan zapravo nije stvar procjene modela.

**Forsiranje formata može da te košta tačnosti.** Kad model natjeraš da se kruto drži obrasca, sužavaš ono što smije da kaže u svakom trenutku dok sastavlja odgovor, a objavljena istraživanja pokazuju da to sužavanje mjerljivo smanjuje koliko često je sam odgovor tačan — prijavljeni su padovi od nekoliko procentnih poena na zadacima rezonovanja. Jedna studija na matematičkom zadatku pokazala je da tačnost skače ili pada za dvocifren broj procenata u zavisnosti od toga da li obrazac traži konačan odgovor prije ili poslije modelovog postupka rješavanja: kad se odgovor traži odmah, model se prekine prije nego što stigne da dođe do njega — kao učenik koji mora prvo da napiše konačan broj, bez prostora da uradi zadatak, pa obično prođe lošije. Veličina ove cijene zavisi od modela i obrasca, zato je izmjeri za svoj slučaj umjesto da je pretpostaviš.

## Minimalni test harness

Evo kako to izgleda u test suite-u: prvo provjeri da li je odgovor uopšte validan JSON, zatim ga provjeri prema šemi, pa pokreni jednu ručno napisanu provjeru za kontradikciju između polja koju šema sama ne može da uhvati.

```python
import json
from jsonschema import validate, ValidationError

def check_structured_response(raw_text, schema):
    try:
        data = json.loads(raw_text)
    except json.JSONDecodeError:
        return "invalid_json", None
    try:
        validate(instance=data, schema=schema)
    except ValidationError as e:
        return f"schema_violation: {e.message}", data
    # drugi sloj: odnosi koje šema ne može da izrazi
    if data.get("status") == "resolved" and not data.get("resolution_date"):
        return "cross_field_contradiction", data
    return "ok", data
```

Jednostavno rečeno: prva provjera odbacuje sve što nije JSON, druga odbacuje JSON koji ne odgovara traženom obrascu, a treća hvata dva polja koja se ne slažu iako svako zasebno izgleda u redu. Pravi test suite treba slučajeve koji namjerno gađaju sve tri kapije — a ne samo normalne ulaze koji slučajno prođu.

## Zamke i ograničenja

To što je provjera šeme prošla govori ti samo da je oblik ispravan, a ne i sadržaj — samouvjereno pogrešan, ali ispravno formatiran odgovor prođe bez problema. Pooštravanje šeme da bi se uhvatilo više problema sa oblikom može tiho da smanji tačnost na samom zadatku, zato prati „da li je oblik ispravan“ i „da li je odgovor tačan“ kao dva odvojena broja, a ne jedan prolaz/pad. Ono što radi za strogi mod jednog provajdera često se ne prenosi na drugog. I pošto ništa od ovoga ne ostaje isto zauvijek, šemu koja je prošla bez problema prošlog mjeseca treba ponovo provjeriti, a ne pretpostaviti, nakon svakog ažuriranja modela ili provajdera.

## Šta dalje

1. Dodaj provjeru šeme kao obaveznu kapiju u kodu — ne samo „da li se parsiralo“ — jer te dvije provjere hvataju potpuno različite greške.
2. Napiši mali skup provjera između polja za svaki odgovor čija bi polja logično morala da se slažu.
3. Dodaj test slučajeve koji namjerno skrate odgovor ili naprave prevelik zahtjev — to su neki od najčešćih stvarnih načina na koje strukturisani izlaz puca.
4. Prati „oblik ispravan“ i „odgovor tačan“ kao dva odvojena broja kad god procjenjuješ novu verziju modela ili izmjenu šeme, i provjeravaj ih zajedno.

## Izvori

- [Benchmarking LLM Structured Outputs](https://dev.to/david_moores_cbc0233b7447/benchmarking-llm-structured-outputs-1ijc)
- [Your JSON Is Valid but Your Data Is Wrong: Five Failure Modes LLM Structured Outputs Won't Catch](https://towardsdatascience.com/your-json-is-valid-but-your-data-is-wrong-five-failure-modes-llm-structured-outputs-wont-catch/)
- [LLM Structured Output Validation in Python That Holds Up](https://dev.to/rosgluk/llm-structured-output-validation-in-python-that-holds-up-3inc)
- [The Hidden Cost of Structure: How Constrained Decoding Affects Language Model Performance](https://aclanthology.org/2025.ranlp-1.124)
- [Structured Output Fixed My JSON and Cut Math Accuracy by 18 Points](https://dev.to/vaibhav_mittal_ac22a2c5d6/structured-output-fixed-my-json-and-cut-math-accuracy-by-18-points-jm5)
