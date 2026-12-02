---
title: "When Your AI Feature Breaks and You Didn't Change Anything"
title_sr: "Kad se tvoja AI funkcija pokvari, a ti ništa nisi mijenjao"
date: 2026-12-02
time: 09:00
tags: [ai-in-qa, model-drift, regression-testing, llm-testing, vendor-updates]
excerpt: Why AI-powered features can suddenly behave worse even when nobody touched the code, and simple ways to catch it before users do.
excerpt_sr: Zašto AI funkcije odjednom mogu da rade lošije iako niko nije dirao kod, i jednostavni načini da to uhvatiš prije korisnika.
image: assets/blog/testing-ai-model-drift-vendor-updates.jpg
---
Imagine your app has a feature that uses AI — say, it automatically sorts incoming customer messages into categories like "billing," "bug report," or "how-to question." It's been working fine for months. Nobody on your team touched the code this week. And yet, suddenly, a lot of messages are ending up in the wrong category.

![Illustration: on the left, a desk with a monitor showing locked code and a green checkmark; on the right, a robotic hand adjusting a gear inside a glowing brain while envelopes on a conveyor belt fall into the wrong trays](assets/blog/testing-ai-model-drift-vendor-updates.jpg)

What happened? The AI model behind that feature changed — not because you changed it, but because the company that provides it (OpenAI, Anthropic, Google, or whoever) updated it on their end. Your code is exactly the same. The "brain" doing the work is not.

This is called **model drift**, and it's a sneaky kind of bug: the usual testing checks don't catch it, because nothing in your own project changed. The problem lives outside your codebase, on a schedule you don't control.

## Why the usual testing habits miss this

Normally, testing assumes something only changes when you change it. You edit code, your tests run, and if something breaks, you know exactly which commit caused it. AI models used through an API break that assumption, for a simple reason: the company providing the model can swap it out behind the scenes, without telling you, and without changing anything on your side that a test would notice.

There are two ways this shows up, and they're almost opposite problems:

- If your app always calls "the current version" of a model (a generic name, not a specific dated version), it updates quietly whenever the provider pushes a change. Nothing errors out. The behavior just shifts under you, and you may not notice until users complain.
- If your app is locked to one specific, dated version of a model, it keeps behaving the same way — until the provider retires that version on a schedule. Then, instead of a quiet shift, you get a hard stop: the feature stops working entirely on a specific date, unless you've already moved to the replacement.

Locking to a specific version is still the smarter choice when you need consistent behavior, since at least you know when the change is coming. But someone on the team actually has to track that date. A silent, "it might change any day" problem becomes a "it will change on this exact date" problem — better, but only if somebody is watching the calendar.

## A simple example

Picture that support-ticket sorter again. Before trusting a new model version, a reasonable-sounding check is: run a batch of, say, 300 old tickets (where you already know the correct category for each one) through the new model, and see if the overall accuracy looks about the same as before.

Here's the catch: the overall number can look perfectly fine while individual tickets quietly flip from right to wrong. Maybe the new model got better at "billing" tickets but worse at "bug report" tickets — and those two changes cancel each other out in the average. The total score looks healthy. Real users are still hitting a real problem.

A better check doesn't just compare one overall score. It compares the old model and the new model on the exact same tickets, one by one, and then breaks the results down by category — not just "94% correct overall," but "94% correct on billing, 78% correct on bug reports." That's the version that would have caught the drop.

The same idea works for things that aren't neat categories, like AI-written summaries. Instead of expecting an exact match (which is unrealistic — AI text always varies a little), you compare the old and new output for meaning, and flag the cases where they drifted far apart for someone to look at by hand.

## Where this approach falls short

**Running the comparison once isn't always enough.** AI models don't give the exact same answer every single time you ask, even without any update at all. So if you only run each test item through the old and new model once, you can't always tell a real change in behavior from ordinary randomness. If something looks off, it's worth double-checking before sounding the alarm.

**Your test set gets stale.** A batch of 300 example tickets from a year ago reflects what your product and your customers looked like a year ago. If nobody updates that set, it slowly stops testing the things that actually matter today.

**Deciding "how much change is too much" is a judgment call.** There's no formula that tells you the right cutoff — that's a business decision about how much risk is acceptable, and it usually needs adjusting after you've seen a few false alarms or a few missed problems.

**This doesn't replace watching for shutdown dates.** Catching quiet behavior changes is one problem. A model being switched off entirely on a fixed date is a different one, and it needs its own checklist, not just this kind of test.

## What to do next

1. **Make a list of every AI model your product relies on**, and note which ones are "always current version" versus "locked to one specific version." You can't manage what you haven't written down.
2. **Keep a small, real set of examples with known correct answers** for each AI-powered feature, and re-run it regularly — even just once a week — against whatever model version is actually live.
3. **Compare results item by item and category by category**, not just as one overall score, so a hidden drop in one area doesn't get averaged away.
4. **Sign up for your AI providers' update and retirement notices**, and put the deadline on the calendar the day you get the notice — not the week before the cutoff.

## Sources

- [Why Is My Prompt Getting Worse? Rethinking Regression Testing for Evolving LLM APIs](https://arxiv.org/pdf/2311.11123v2) — Ma, Yang, Kästner, CAIN 2024
- [What Aggregate Scores Miss: Measuring Item-Level Regressions in Commercial LLM API Migrations](https://arxiv.org/pdf/2608.17719)
- [OpenAI API deprecations](https://developers.openai.com/api/docs/deprecations.md)
- [Databricks retired models policy](https://docs.databricks.com/gcp/en/machine-learning/retired-models-policy)

<!--sr-->
Zamisli da tvoja aplikacija ima funkciju koja koristi AI — recimo, automatski razvrstava pristigle poruke korisnika u kategorije kao što su "naplata", "prijava buga" ili "pitanje kako se nešto radi". Mjesecima radi bez problema. Niko iz tima ove sedmice nije dirao kod. A ipak, odjednom mnogo poruka završava u pogrešnoj kategoriji.

![Ilustracija: lijevo sto sa monitorom na kojem je zaključan kod i zelena kvačica; desno robotska ruka podešava zupčanik u užarenom mozgu dok koverte sa pokretne trake padaju u pogrešne pregrade](assets/blog/testing-ai-model-drift-vendor-updates.jpg)

Šta se desilo? AI model iza te funkcije se promijenio — ne zato što si ga ti promijenio, nego zato što ga je kompanija koja ga pruža (OpenAI, Anthropic, Google ili neko drugi) ažurirala sa svoje strane. Tvoj kod je potpuno isti. "Mozak" koji obavlja posao nije.

Ovo se zove **model drift** (pomjeranje ponašanja modela) i to je podmukla vrsta buga: uobičajene provjere ga ne hvataju, jer se u tvom projektu ništa nije promijenilo. Problem živi van tvog koda, po rasporedu koji ti ne kontrolišeš.

## Zašto ovo promakne uobičajenim navikama testiranja

Testiranje obično polazi od pretpostavke da se nešto mijenja samo kad ga ti promijeniš. Izmijeniš kod, testovi se pokrenu, i ako nešto pukne, tačno znaš koji commit je kriv. AI modeli koje koristiš preko API-ja ruše tu pretpostavku iz prostog razloga: kompanija koja pruža model može da ga zamijeni iza kulisa, bez da ti javi, i bez ikakve promjene na tvojoj strani koju bi test primijetio.

Ovo se javlja na dva načina, i to su gotovo suprotni problemi:

- Ako tvoja aplikacija uvijek poziva "trenutnu verziju" modela (opšte ime, ne konkretnu verziju sa datumom), ona se tiho ažurira kad god pružalac izbaci izmjenu. Ništa ne baca grešku. Ponašanje se samo pomjeri ispod tebe, a možda nećeš primijetiti dok se korisnici ne požale.
- Ako je tvoja aplikacija zaključana na jednu konkretnu verziju modela sa datumom, ona se ponaša isto — sve dok pružalac po planu ne ugasi tu verziju. Tada, umjesto tihog pomjeranja, dobiješ nagli prekid: funkcija prestaje da radi potpuno, određenog dana, osim ako već nisi prešao na zamjenu.

Zaključavanje na konkretnu verziju je i dalje pametniji izbor kad ti treba dosljedno ponašanje, jer bar znaš kad promjena dolazi. Ali neko u timu stvarno mora da prati taj datum. Tihi problem tipa "može da se promijeni bilo kog dana" postaje problem tipa "promijeniće se tačno tog dana" — bolje, ali samo ako neko gleda u kalendar.

## Jednostavan primjer

Vratimo se na onaj razvrstavač tiketa. Prije nego što vjeruješ novoj verziji modela, provjera koja zvuči razumno je: provuci kroz novi model paket od, recimo, 300 starih tiketa (za koje već znaš tačnu kategoriju) i pogledaj da li ukupna tačnost izgleda otprilike kao prije.

Kvaka je u ovome: ukupan broj može da izgleda sasvim u redu dok pojedinačni tiketi tiho prelaze iz tačnog u pogrešno. Možda je novi model postao bolji u tiketima za "naplatu", a lošiji u "prijavama buga" — i te dvije promjene se u prosjeku međusobno ponište. Ukupan rezultat izgleda zdravo. Pravi korisnici i dalje nailaze na pravi problem.

Bolja provjera ne poredi samo jedan ukupan rezultat. Ona poredi stari i novi model na potpuno istim tiketima, jedan po jedan, a zatim rezultate razbije po kategorijama — ne samo "94% tačno ukupno", nego "94% tačno za naplatu, 78% tačno za prijave buga". To je verzija koja bi uhvatila pad.

Ista ideja radi i za stvari koje nisu uredne kategorije, kao što su sažeci koje piše AI. Umjesto da očekuješ potpuno isti tekst (što je nerealno — AI tekst uvijek malo varira), porediš stari i novi izlaz po značenju i označiš slučajeve gdje su se mnogo udaljili, da ih neko pogleda ručno.

## Gdje ovaj pristup ne dobacuje

**Jedno pokretanje poređenja nije uvijek dovoljno.** AI modeli ne daju potpuno isti odgovor svaki put kad ih pitaš, čak ni bez ikakvog ažuriranja. Pa ako svaki primjer provučeš kroz stari i novi model samo jednom, ne možeš uvijek da razlikuješ stvarnu promjenu ponašanja od obične nasumičnosti. Ako nešto izgleda čudno, vrijedi provjeriti još jednom prije nego što dizneš uzbunu.

**Tvoj skup testova zastarijeva.** Paket od 300 primjera tiketa od prije godinu dana odražava kako su tvoj proizvod i tvoji korisnici izgledali prije godinu dana. Ako ga niko ne ažurira, polako prestaje da testira ono što je danas zaista bitno.

**Odluka "koliko promjene je previše" je stvar procjene.** Ne postoji formula koja ti kaže pravu granicu — to je poslovna odluka o tome koliki rizik je prihvatljiv, i obično je treba podesiti nakon što vidiš nekoliko lažnih uzbuna ili nekoliko promašenih problema.

**Ovo ne zamjenjuje praćenje datuma gašenja.** Hvatanje tihih promjena ponašanja je jedan problem. Model koji se potpuno ugasi određenog dana je drugi, i za njega treba posebna lista za provjeru, a ne samo ova vrsta testa.

## Šta dalje

1. **Napravi spisak svih AI modela na koje se tvoj proizvod oslanja** i zabilježi koji su "uvijek trenutna verzija", a koji "zaključani na jednu konkretnu verziju". Ne možeš upravljati onim što nisi zapisao.
2. **Čuvaj mali, stvaran skup primjera sa poznatim tačnim odgovorima** za svaku AI funkciju i pokreći ga redovno — makar jednom sedmično — protiv verzije modela koja je stvarno aktivna.
3. **Poredi rezultate primjer po primjer i kategoriju po kategoriju**, ne samo kao jedan ukupan rezultat, da se skriveni pad u jednoj oblasti ne izgubi u prosjeku.
4. **Prijavi se na obavještenja svojih AI pružalaca o ažuriranjima i gašenju modela** i stavi rok u kalendar istog dana kad dobiješ obavještenje — a ne sedmicu prije isteka.

## Izvori

- [Why Is My Prompt Getting Worse? Rethinking Regression Testing for Evolving LLM APIs](https://arxiv.org/pdf/2311.11123v2) — Ma, Yang, Kästner, CAIN 2024
- [What Aggregate Scores Miss: Measuring Item-Level Regressions in Commercial LLM API Migrations](https://arxiv.org/pdf/2608.17719)
- [OpenAI API deprecations](https://developers.openai.com/api/docs/deprecations.md)
- [Databricks retired models policy](https://docs.databricks.com/gcp/en/machine-learning/retired-models-policy)
