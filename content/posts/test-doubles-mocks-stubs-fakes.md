---
title: "Mocks, Stubs, and Fakes: The Test Doubles That Can Pass While Your Integration Breaks"
title_sr: "Mockovi, stubovi i fejkovi: testni dubleri koji prolaze dok ti se integracija lomi"
date: 2026-11-30
time: 09:00
tags: [test-automation, test-strategy, api-testing]
excerpt: A plain-language guide to mocks, stubs, and fakes — the stand-ins testers use for real systems — and the specific ways each one can let a bug through.
excerpt_sr: Jednostavan vodič kroz mockove, stubove i fejkove — zamjene koje testeri koriste umjesto pravih sistema — i konkretne načine na koje svaka od njih može da propusti bug.
image: assets/blog/test-doubles-mocks-stubs-fakes.jpg
---
A test suite goes green, a deploy ships, and the system breaks in production anyway. Nine times out of ten, the postmortem turns up a "stand-in" that was pretending to be a real part of the system — and quietly lying about how that real part actually behaves. In testing, these stand-ins are called test doubles, and the three most common kinds — mocks, stubs, and fakes — fail in three different ways. Picking the wrong one for the job is one of the most common reasons a passing test suite coexists with a broken system.

![Isometric illustration: workers swap stand-in boxes into a payment and server setup — a cardboard server and a wooden card terminal get green checkmarks while the real cables between them are cut and sparking](assets/blog/test-doubles-mocks-stubs-fakes.jpg)

## Why you'd use a stand-in at all

Most software depends on other systems it doesn't control: a payment processor, an email service, a database, another team's API. When testing your own code, you usually don't want to call the real payment processor or hit a real database every time — it's slow, it costs money, and you don't want a test run to accidentally charge a real card. So you swap in a stand-in: something that looks like the real dependency to your code, but is simple, fast, and fully under your control. That stand-in is a test double, the same way a stunt double stands in for an actor in a dangerous scene.

The three common types of test double answer different questions, and mixing them up is where the trouble starts.

**A stub** just hands back a canned answer. It doesn't care how it was used — it simply says "when you ask for the user's balance, I'll tell you $1,500," no matter what. Use a stub to control what a dependency returns (making a fake payment processor say "payment succeeded") without caring about anything else.

**A mock** checks that your code *did the right thing*, not what it got back. A mock lets you confirm, after the test runs, that your code actually called the payment processor, with the right amount, the right number of times. A stub answers "what did the dependency say back"; a mock answers "did my code behave correctly toward the dependency."

**A fake** is a simplified but genuinely working version of the real thing — real logic, not a canned answer. A pretend database that lives in memory instead of a real one, but actually stores and retrieves data the way a real database would, is a fake. It takes more effort to build than a stub, but because it behaves like the real system, it can catch problems nobody thought to script in advance.

| | What it checks | A simple way to think of it |
|---|---|---|
| Stub | The answer it gives back | A scripted line: "say this no matter what" |
| Mock | Whether it was used correctly | A checklist: "did you call me the right way?" |
| Fake | Real, simplified behavior | A toy version of the real thing that actually works |

## A concrete example

Imagine an online checkout: when a customer pays, the system has to (1) charge their card through a payment processor and (2) reduce the item's stock count. A test for this might replace both of those with mocks — stand-ins that just record "was I called correctly?" — like this:

```python
def test_checkout_charges_and_decrements_stock():
    payment_mock = Mock()       # stand-in for the real payment processor
    inventory_mock = Mock()     # stand-in for the real stock system
    checkout = CheckoutService(payment_mock, inventory_mock)

    checkout.complete_order(order)

    # Check: did checkout ask the payment processor to charge the right amount?
    payment_mock.charge.assert_called_once_with(order.total)
    # Check: did checkout tell the stock system to reduce the right item by the right amount?
    inventory_mock.decrement.assert_called_once_with(order.sku, order.qty)
```

In plain terms: this test never talks to a real payment processor or a real stock database. It just checks that the checkout code *tried* to do the right things. That's genuinely useful — but notice what it can't catch. It says nothing about what happens if the real payment processor comes back with "card declined," or if its real response looks different from what the stand-in assumed. If the real processor added a new required field to its response six months ago, and nobody updated the stand-in to match, this test would still pass today, blind to the mismatch. That's the trap: a mock only enforces the shape you told it to expect, not the shape the real system actually produces now.

A fake narrows that gap. A fake stock system, built with real (if simplified) logic, will actually refuse to sell an item once it hits zero stock — the same way the real system would — so you can test that case without scripting it by hand. It can't help with the payment processor specifically, since you don't control how that outside system behaves. But it shows the general idea: wherever you can afford a small, genuinely working stand-in instead of a scripted one, you get a test that exercises real logic instead of one that just plays back assumptions you already had.

## Where this goes wrong

**Standing in for a system you don't control.** If a test builds a stand-in that copies the exact shape of an outside service's response (a payment processor, a shipping API, a third-party code library), and that service later changes its real response, the stand-in doesn't change with it. The test keeps passing because it only checks against its own frozen assumption, while the real connection silently breaks. The fix is to put a thin layer of your own code between your system and the outside service, test against that layer, and keep at least one test that occasionally talks to the real service.

**Stand-ins with missing pieces.** If a stand-in includes only the few details the current test happens to check, it can quietly leave out other details other parts of the system rely on. Nothing in the test notices the gap, because it was never told to look for it — so it only shows up once real data, with all its real detail, reaches production.

**Checking the stand-in instead of the real behavior.** It's easy to end up checking "was my stand-in used the way I expected" rather than "did the system actually produce the right result." If every check in a test just confirms how the stand-in was called, with nothing checking an output a user would actually see, a harmless reorganization of the code can still break a pile of tests for no real reason.

**Two systems that quietly disagree.** When two services talk to each other, each can pass all its own tests — built entirely with stand-ins — while secretly disagreeing about the exact shape of what they send each other, because nothing in either team's tests checks the two against each other. This is the gap that "contract testing" tools such as Pact close: the team using a service writes down exactly what it expects to receive, that expectation becomes a shared, checkable agreement, and the team providing the service checks against it before shipping a change — so a mismatch is caught before release, not after.

## What to do next

- Pick one test that uses a stand-in and ask: does any check in it look at a real result, or does it only check that the stand-in was called a certain way? If it's only the latter, it's worth strengthening.
- For any stand-in that's copying an outside service you don't control, put your own thin layer in front of that service, test against your layer, and keep at least one test that occasionally talks to the real service so a real-world change gets noticed.
- Where a stand-in's canned response was typed in by hand, compare it against a current, real response from that system and add back any details it's missing — not just the ones your test happens to read today.
- If two systems talk to each other and both sides are only tested with stand-ins, consider whether a shared, checkable agreement between them (a "contract test") would catch a mismatch that neither side's own tests would ever see.

## Sources

- [Mock vs Stub vs Fake: Key Differences and When to Use Each](https://www.browserstack.com/guide/mock-vs-stub-vs-fake)
- [Microsoft Engineering Playbook: Mocking in Unit Tests](https://playbook.microsoft.com/code-with-engineering/automated-testing/unit-testing/mocking/)
- [Testing Anti-Patterns reference](https://duthaho.github.io/claudekit/skills/methodology/testing-anti-patterns)
- [Pact documentation: consumer-driven contract testing guides](https://docs.pact.io/guides)

<!--sr-->
Testovi pozelene, deploy ode u produkciju, a sistem se ipak polomi. U devet od deset slučajeva, analiza nakon incidenta otkrije neku "zamjenu" koja se pretvarala da je pravi dio sistema — i tiho lagala o tome kako se taj pravi dio zapravo ponaša. U testiranju se te zamjene zovu testni dubleri (test doubles), a tri najčešće vrste — mockovi, stubovi i fejkovi — otkazuju na tri različita načina. Pogrešan izbor za dati posao jedan je od najčešćih razloga zašto zeleni testovi postoje uporedo sa polomljenim sistemom.

![Izometrijska ilustracija: radnici ubacuju zamjenske kutije u sistem za plaćanje i servere — kartonski server i drveni terminal za kartice dobijaju zelene kvačice, dok su pravi kablovi između njih presječeni i varniče](assets/blog/test-doubles-mocks-stubs-fakes.jpg)

## Zašto uopšte koristiti zamjenu

Većina softvera zavisi od drugih sistema koje ne kontroliše: procesora plaćanja, servisa za slanje mejlova, baze podataka, API-ja drugog tima. Kad testiraš svoj kod, obično ne želiš da svaki put zoveš pravi procesor plaćanja ili udaraš u pravu bazu — sporo je, košta, i ne želiš da ti testiranje slučajno naplati pravu karticu. Zato ubaciš zamjenu: nešto što tvom kodu izgleda kao prava zavisnost, ali je jednostavno, brzo i potpuno pod tvojom kontrolom. Ta zamjena je testni dubler, isto kao što kaskader mijenja glumca u opasnoj sceni.

Tri uobičajene vrste testnih dublera odgovaraju na različita pitanja, i problem počinje kad ih pomiješaš.

**Stub** samo vraća unaprijed pripremljen odgovor. Nije ga briga kako je korišćen — jednostavno kaže "kad pitaš za stanje na računu korisnika, reći ću ti 1.500 $", šta god da se desi. Stub koristiš kad želiš da kontrolišeš šta zavisnost vraća (npr. da lažni procesor plaćanja kaže "plaćanje uspjelo"), a ništa drugo te ne zanima.

**Mock** provjerava da li je tvoj kod *uradio pravu stvar*, a ne šta je dobio nazad. Mock ti omogućava da nakon testa potvrdiš da je tvoj kod zaista pozvao procesor plaćanja, sa pravim iznosom, pravi broj puta. Stub odgovara na pitanje "šta je zavisnost odgovorila"; mock odgovara na pitanje "da li se moj kod ispravno ponio prema zavisnosti".

**Fejk** (fake) je pojednostavljena, ali stvarno funkcionalna verzija prave stvari — prava logika, a ne pripremljen odgovor. Lažna baza podataka koja živi u memoriji umjesto prave, ali zaista čuva i vraća podatke kao što bi prava baza, jeste fejk. Napraviti ga traži više truda nego stub, ali pošto se ponaša kao pravi sistem, može da uhvati probleme koje niko nije unaprijed predvidio.

| | Šta provjerava | Jednostavan način da ga zamisliš |
|---|---|---|
| Stub | Odgovor koji vraća | Napisana replika: "reci ovo šta god da se desi" |
| Mock | Da li je ispravno korišćen | Ček-lista: "da li si me pozvao na pravi način?" |
| Fejk | Pravo, pojednostavljeno ponašanje | Igračka-verzija prave stvari koja zaista radi |

## Konkretan primjer

Zamisli online kasu: kad kupac plati, sistem mora da (1) naplati karticu preko procesora plaćanja i (2) smanji stanje artikla na lageru. Test za ovo bi mogao obje stvari da zamijeni mockovima — zamjenama koje samo bilježe "da li sam ispravno pozvan?" — ovako:

```python
def test_checkout_charges_and_decrements_stock():
    payment_mock = Mock()       # zamjena za pravi procesor plaćanja
    inventory_mock = Mock()     # zamjena za pravi sistem lagera
    checkout = CheckoutService(payment_mock, inventory_mock)

    checkout.complete_order(order)

    # Provjera: da li je kasa tražila od procesora plaćanja da naplati pravi iznos?
    payment_mock.charge.assert_called_once_with(order.total)
    # Provjera: da li je kasa rekla lageru da smanji pravi artikal za pravu količinu?
    inventory_mock.decrement.assert_called_once_with(order.sku, order.qty)
```

Jednostavno rečeno: ovaj test nikad ne razgovara sa pravim procesorom plaćanja niti sa pravom bazom lagera. Samo provjerava da je kod kase *pokušao* da uradi prave stvari. To je zaista korisno — ali obrati pažnju šta ne može da uhvati. Ne govori ništa o tome šta se dešava ako pravi procesor plaćanja odgovori sa "kartica odbijena", ili ako njegov pravi odgovor izgleda drugačije nego što je zamjena pretpostavila. Ako je pravi procesor prije šest mjeseci dodao novo obavezno polje u odgovor, a niko nije ažurirao zamjenu, ovaj test bi i danas prolazio, slijep za razliku. To je zamka: mock nameće samo oblik koji si mu rekao da očekuje, a ne oblik koji pravi sistem danas zaista proizvodi.

Fejk sužava taj jaz. Lažni sistem lagera, napravljen sa pravom (iako pojednostavljenom) logikom, zaista će odbiti da proda artikal kad stanje padne na nulu — isto kao pravi sistem — pa taj slučaj možeš da testiraš bez ručnog skriptovanja. Za sam procesor plaćanja ne može da pomogne, jer ne kontrolišeš kako se taj spoljni sistem ponaša. Ali pokazuje opštu ideju: gdje god možeš da priuštiš malu, stvarno funkcionalnu zamjenu umjesto skriptovane, dobijaš test koji izvršava pravu logiku umjesto testa koji samo ponavlja pretpostavke koje si već imao.

## Gdje ovo krene po zlu

**Zamjena za sistem koji ne kontrolišeš.** Ako test napravi zamjenu koja kopira tačan oblik odgovora spoljnog servisa (procesora plaćanja, API-ja za dostavu, biblioteke treće strane), a taj servis kasnije promijeni svoj pravi odgovor, zamjena se ne mijenja sa njim. Test nastavlja da prolazi jer provjerava samo svoju zamrznutu pretpostavku, dok se prava veza tiho lomi. Rješenje je da između svog sistema i spoljnog servisa staviš tanak sloj sopstvenog koda, testiraš protiv tog sloja, i zadržiš bar jedan test koji povremeno razgovara sa pravim servisom.

**Zamjene kojima fale dijelovi.** Ako zamjena sadrži samo ono nekoliko detalja koje trenutni test slučajno provjerava, može tiho da izostavi druge detalje na koje se oslanjaju drugi dijelovi sistema. Ništa u testu ne primjećuje rupu, jer mu nikad nije rečeno da je traži — pa se pokaže tek kad pravi podaci, sa svim svojim pravim detaljima, stignu u produkciju.

**Provjeravanje zamjene umjesto pravog ponašanja.** Lako je završiti tako da provjeravaš "da li je moja zamjena korišćena kako sam očekivao" umjesto "da li je sistem zaista dao pravi rezultat". Ako svaka provjera u testu samo potvrđuje kako je zamjena pozvana, a ništa ne provjerava rezultat koji bi korisnik zaista vidio, bezazlena reorganizacija koda može da obori gomilu testova bez pravog razloga.

**Dva sistema koja se tiho ne slažu.** Kad dva servisa razgovaraju jedan sa drugim, svaki može da prođe sve svoje testove — napravljene isključivo sa zamjenama — dok se potajno ne slažu oko tačnog oblika onoga što jedan drugom šalju, jer ništa u testovima nijednog tima ne provjerava jedan protiv drugog. Ovu rupu zatvaraju alati za "contract testing", kao što je Pact: tim koji koristi servis zapiše tačno šta očekuje da dobije, to očekivanje postaje zajednički dogovor koji se može provjeriti, a tim koji pruža servis provjerava protiv njega prije nego što isporuči izmjenu — pa se neslaganje uhvati prije izdanja, a ne poslije.

## Šta dalje

- Izaberi jedan test koji koristi zamjenu i pitaj se: da li ijedna provjera u njemu gleda pravi rezultat, ili samo provjerava da je zamjena pozvana na određen način? Ako je samo ovo drugo, vrijedi ga ojačati.
- Za svaku zamjenu koja kopira spoljni servis koji ne kontrolišeš, stavi sopstveni tanak sloj ispred tog servisa, testiraj protiv svog sloja, i zadrži bar jedan test koji povremeno razgovara sa pravim servisom, da se promjena u stvarnom svijetu primijeti.
- Gdje je pripremljen odgovor zamjene ručno ukucan, uporedi ga sa trenutnim, pravim odgovorom tog sistema i vrati detalje koji mu fale — ne samo one koje tvoj test danas slučajno čita.
- Ako dva sistema razgovaraju jedan sa drugim, a obje strane su testirane samo sa zamjenama, razmisli da li bi zajednički, provjerljiv dogovor između njih ("contract test") uhvatio neslaganje koje testovi nijedne strane nikad ne bi vidjeli.

## Izvori

- [Mock vs Stub vs Fake: Key Differences and When to Use Each](https://www.browserstack.com/guide/mock-vs-stub-vs-fake)
- [Microsoft Engineering Playbook: Mocking in Unit Tests](https://playbook.microsoft.com/code-with-engineering/automated-testing/unit-testing/mocking/)
- [Testing Anti-Patterns reference](https://duthaho.github.io/claudekit/skills/methodology/testing-anti-patterns)
- [Pact documentation: consumer-driven contract testing guides](https://docs.pact.io/guides)
