---
title: "Behavior-Driven Development: Where Given/When/Then Earns Its Keep, and Where It Becomes Ceremony"
title_sr: "Behavior-Driven Development: gdje Given/When/Then zaista donosi korist, a gdje postaje puki ritual"
date: 2026-12-21
time: 09:00
tags: [qa, methodology, bdd, gherkin, test-strategy]
excerpt: A practical look at Behavior-Driven Development and Gherkin — what the format is actually for, a worked example, and the maintenance traps that turn a BDD suite into busywork.
excerpt_sr: Praktičan pogled na Behavior-Driven Development i Gherkin — čemu format zapravo služi, konkretan primjer, i zamke u održavanju koje BDD testove pretvaraju u prazan posao.
image: assets/blog/bdd-gherkin-given-when-then-practical-guide.jpg
---
A product manager describes a refund rule in a planning meeting. The developer builds something slightly different from what they heard. The tester writes test cases from a third interpretation. Nobody notices until a customer gets refunded twice, or not at all. This gap between what people say a feature should do and what actually gets built is the problem Behavior-Driven Development (BDD) was designed to close.

BDD is a way of working where a business person, a developer, and a tester agree on concrete examples of how a system should behave, written in a plain-language format, before the code is written. Those examples then double as automated tests. The most common format is Gherkin, a structured but readable syntax using the keywords Given, When, and Then (the starting condition, the action, and the expected result). Tools like Cucumber, Behave, or Reqnroll run these plain-language scenarios directly against automation code.

![Illustration titled "Behavior-Driven Development: Where Given/When/Then Earns Its Keep, and Where It Becomes Ceremony". On the left, "Earns its keep": three colleagues from product, development and testing gather around a table with Given, When and Then blocks, speech bubbles and a "Collaborative & clear" sign. On the right, "Becomes ceremony": a stressed engineer at a desk buried under Gherkin spec binders and long paper scrolls of click-by-click steps like "Given I click…", "And I hover…", "And I scroll…", "Then I see button…", tangled in red tape and gears](assets/blog/bdd-gherkin-given-when-then-practical-guide.jpg)

## What a Gherkin scenario actually looks like

Here's a scenario for a checkout refund rule:

```gherkin
Feature: Order refunds

  Scenario: Refund is blocked after the return window closes
    Given an order was delivered 35 days ago
    And the store's return window is 30 days
    When the customer requests a refund
    Then the refund request is rejected
    And the customer sees the message "Return window has closed"
```

A product manager, a support lead, and an engineer can all read this and agree it's correct, without any of them writing or reading code. Behind the scenes, each line ("Given an order was delivered 35 days ago") is mapped to a short piece of automation code called a step definition, which sets up that exact condition, performs the action, and checks the result. The business-readable sentence and the technical implementation are deliberately kept apart: the feature file says *what* should happen, the step definition handles *how*.

The real value shows up before any code is written, in a conversation often called "Three Amigos": someone from product, someone from testing, and someone from development work through concrete examples together, surfacing edge cases (what about a return window that falls on a weekend? a partial refund?) that a one-line requirement like "allow refunds within 30 days" would never have revealed. The scenarios that come out of that conversation are run as regression tests for as long as the feature exists.

## Where it goes wrong

BDD has a reputation problem, and it's earned. Most teams that abandon it don't fail because the idea is flawed; they fail because of a handful of recurring habits.

**The scenarios get written after the code, not before.** When a developer finishes a feature and then writes Gherkin to match what they built, the scenarios stop driving anything. They become decorative test names bolted onto behavior that was never discussed with anyone outside engineering, and the whole communication benefit disappears.

**The wrong person ends up writing them.** Gherkin was meant to be written collaboratively, with business input. In practice, it's often an automation engineer writing both the scenario and the code behind it, alone, because nobody else was in the room. At that point there's no shared language being built, just a test written in an unusual syntax.

**Step definitions get coupled to one feature.** A step definition that only makes sense inside one feature file, instead of being written around reusable domain concepts, leads to duplicate step definitions scattered across the suite. Cucumber's own documentation names this directly: feature-coupled step definitions and conjunction steps (cramming two actions into one step with "and") are both listed as anti-patterns that cause an explosion of near-duplicate code and rising maintenance cost over time.

**Feature files turn into scripts.** If a scenario reads like a list of UI clicks ("Given I click the login button, And I type my password, And I click submit") instead of describing a behavior, it has become a brittle end-to-end test wearing a readable costume. A small UI change breaks dozens of scenarios, and the format's main benefit, readability for non-engineers, is gone anyway because nobody outside engineering wants to read a click-by-click script.

**The business language drifts.** When product, testing, and development each describe the same rule slightly differently inside the feature files, the scenarios stop being shared documentation and become another translation layer to maintain.

None of these problems are inherent to Gherkin. They're what happens when a team adopts the syntax without the collaboration it was built to support.

## What to do next

- Before writing a feature file, run a short Three Amigos conversation (15–20 minutes) with someone from product, testing, and development, and build the scenarios from concrete examples raised in that conversation, not from a requirements document alone.
- Keep feature files at three to five steps per scenario, each one describing a business rule, not a UI action. If a scenario needs more than about seven steps, it's likely testing more than one behavior.
- Organize step definitions by domain concept (orders, refunds, accounts) rather than by which feature file first needed them, so the same step can be reused across scenarios without duplication.
- Before investing further in a BDD suite, ask whether anyone outside engineering actually reads the feature files. If the honest answer is no, the collaboration benefit isn't being realized, and a lighter-weight automation approach may serve the team better.

## Sources

- [Cucumber: Feature-Coupled Step Definitions anti-pattern](https://github.com/cucumber/docs/commit/fa563a135a1869ad6a7e962d73f4e18d51e97204)
- [Cucumber: Step Organization](https://docs.cucumber.io/gherkin/step-organization/)
- [SD Times: Why behavior-driven development is hurting your test automation efforts](https://sdtimes.com/test/why-behavior-driven-development-is-hurting-your-test-automation-efforts/)
- [TechYorker: Common BDD Pitfalls and How to Avoid Them](https://techyorker.com/common-bdd-pitfalls-and-how-to-avoid-them/)
- [DEV Community: 3 Things Nobody Tells You About BDD Before Your Cucumber Suite Becomes a Maintenance Nightmare](https://dev.to/qawalah/3-things-nobody-tells-you-about-bdd-before-your-cucumber-suite-becomes-a-maintenance-nightmare-9c7)

<!--sr-->
Produkt menadžer na sastanku za planiranje opiše pravilo za povraćaj novca. Programer napravi nešto malo drugačije od onoga što je čuo. Tester napiše test slučajeve na osnovu treće interpretacije. Niko ništa ne primijeti dok kupac ne dobije novac nazad dvaput, ili nijednom. Taj jaz između onoga što ljudi kažu da funkcionalnost treba da radi i onoga što se zaista napravi jeste problem koji je Behavior-Driven Development (BDD) osmišljen da zatvori.

BDD je način rada u kojem se neko iz biznisa, programer i tester dogovore oko konkretnih primjera kako sistem treba da se ponaša, zapisanih jednostavnim jezikom, prije nego što se napiše kod. Ti primjeri onda služe i kao automatizovani testovi. Najčešći format je Gherkin, strukturisana ali čitljiva sintaksa sa ključnim riječima Given, When i Then (početno stanje, akcija i očekivani rezultat). Alati kao što su Cucumber, Behave ili Reqnroll pokreću ove scenarije napisane običnim jezikom direktno nad kodom za automatizaciju.

![Ilustracija sa naslovom „Behavior-Driven Development: gdje Given/When/Then zaista donosi korist, a gdje postaje puki ritual“. Lijevo, „donosi korist“: troje kolega iz produkta, razvoja i testiranja okupljeno oko stola sa blokovima Given, When i Then, oblačićima za razgovor i natpisom „Collaborative & clear“. Desno, „postaje ritual“: iscrpljen inženjer za stolom zatrpan fasciklama sa Gherkin specifikacijama i dugim svicima papira sa koracima klik po klik, kao što su „Given I click…“, „And I hover…“, „And I scroll…“, „Then I see button…“, upetljan u crvenu traku i zupčanike](assets/blog/bdd-gherkin-given-when-then-practical-guide.jpg)

## Kako Gherkin scenario zapravo izgleda

Evo scenarija za pravilo povraćaja novca u online prodavnici:

```gherkin
Feature: Order refunds

  Scenario: Refund is blocked after the return window closes
    Given an order was delivered 35 days ago
    And the store's return window is 30 days
    When the customer requests a refund
    Then the refund request is rejected
    And the customer sees the message "Return window has closed"
```

Produkt menadžer, šef podrške i inženjer mogu svi da pročitaju ovo i slože se da je tačno, a da niko od njih ne piše niti čita kod. U pozadini, svaka linija („Given an order was delivered 35 days ago“ — porudžbina je isporučena prije 35 dana) povezana je sa kratkim komadom koda za automatizaciju koji se zove step definition (definicija koraka). On postavi tačno to stanje, izvrši akciju i provjeri rezultat. Rečenica čitljiva za biznis i tehnička implementacija namjerno su razdvojene: feature fajl kaže *šta* treba da se desi, a definicija koraka rješava *kako*.

Prava vrijednost se pokaže prije nego što se napiše ijedna linija koda, u razgovoru koji se često zove „Three Amigos“ (tri prijatelja): neko iz produkta, neko iz testiranja i neko iz razvoja zajedno prolaze kroz konkretne primjere i otkrivaju granične slučajeve (šta ako rok za povraćaj pada na vikend? šta sa djelimičnim povraćajem?) koje zahtjev od jedne rečenice, poput „dozvoli povraćaj u roku od 30 dana“, nikad ne bi otkrio. Scenariji koji proisteknu iz tog razgovora pokreću se kao regresioni testovi dok god funkcionalnost postoji.

## Gdje stvari krenu naopako

BDD ima problem sa reputacijom, i to zasluženo. Većina timova koji ga napuste ne propadne zato što je ideja loša, nego zbog nekoliko navika koje se stalno ponavljaju.

**Scenariji se pišu poslije koda, a ne prije.** Kad programer završi funkcionalnost pa tek onda napiše Gherkin da odgovara onome što je napravio, scenariji prestaju da bilo šta usmjeravaju. Postaju ukrasni nazivi testova zakačeni na ponašanje o kojem niko van inženjeringa nikad nije razgovarao, i cijela korist za komunikaciju nestaje.

**Piše ih pogrešna osoba.** Gherkin je zamišljen da se piše zajednički, uz učešće biznisa. U praksi ga često piše inženjer za automatizaciju, i scenario i kod iza njega, sam, jer niko drugi nije bio u prostoriji. Tada se ne gradi nikakav zajednički jezik, nego samo nastaje test napisan neobičnom sintaksom.

**Definicije koraka se vežu za jednu funkcionalnost.** Definicija koraka koja ima smisla samo unutar jednog feature fajla, umjesto da bude napisana oko domenskih pojmova koji se mogu ponovo koristiti, vodi do dupliranih definicija koraka razbacanih po cijelom skupu testova. Cucumber-ova dokumentacija ovo direktno imenuje: definicije koraka vezane za jednu funkcionalnost i „spojeni“ koraci (dvije akcije nagurane u jedan korak sa „and“) navedeni su kao anti-paterni koji vremenom dovode do eksplozije skoro identičnog koda i rastućeg troška održavanja.

**Feature fajlovi postaju skripte.** Ako se scenario čita kao spisak klikova po interfejsu („Given I click the login button, And I type my password, And I click submit“) umjesto da opisuje ponašanje, postao je krhak end-to-end test u čitljivom kostimu. Mala izmjena interfejsa obori desetine scenarija, a glavna prednost formata, čitljivost za one koji nisu inženjeri, ionako nestaje, jer niko van inženjeringa ne želi da čita skriptu klik po klik.

**Poslovni jezik se razilazi.** Kad produkt, testiranje i razvoj svako na svoj način malo drugačije opisuju isto pravilo u feature fajlovima, scenariji prestaju da budu zajednička dokumentacija i postaju još jedan sloj prevođenja koji treba održavati.

Nijedan od ovih problema nije urođen Gherkin-u. To je ono što se desi kad tim usvoji sintaksu bez saradnje koju je ta sintaksa trebalo da podrži.

## Šta dalje

- Prije pisanja feature fajla, održite kratak Three Amigos razgovor (15–20 minuta) sa nekim iz produkta, testiranja i razvoja, i gradite scenarije od konkretnih primjera koji se pojave u tom razgovoru, a ne samo iz dokumenta sa zahtjevima.
- Držite scenarije na tri do pet koraka, gdje svaki korak opisuje poslovno pravilo, a ne akciju u interfejsu. Ako scenariju treba više od otprilike sedam koraka, vjerovatno testira više od jednog ponašanja.
- Organizujte definicije koraka po domenskim pojmovima (porudžbine, povraćaji, nalozi), a ne po tome kojem je feature fajlu prvom zatrebala, kako bi se isti korak mogao koristiti u više scenarija bez dupliranja.
- Prije daljeg ulaganja u BDD testove, zapitajte se da li iko van inženjeringa zaista čita feature fajlove. Ako je iskren odgovor ne, korist od saradnje se ne ostvaruje, i lakši pristup automatizaciji bi timu možda bolje poslužio.

## Izvori

- [Cucumber: Feature-Coupled Step Definitions anti-pattern](https://github.com/cucumber/docs/commit/fa563a135a1869ad6a7e962d73f4e18d51e97204)
- [Cucumber: Step Organization](https://docs.cucumber.io/gherkin/step-organization/)
- [SD Times: Why behavior-driven development is hurting your test automation efforts](https://sdtimes.com/test/why-behavior-driven-development-is-hurting-your-test-automation-efforts/)
- [TechYorker: Common BDD Pitfalls and How to Avoid Them](https://techyorker.com/common-bdd-pitfalls-and-how-to-avoid-them/)
- [DEV Community: 3 Things Nobody Tells You About BDD Before Your Cucumber Suite Becomes a Maintenance Nightmare](https://dev.to/qawalah/3-things-nobody-tells-you-about-bdd-before-your-cucumber-suite-becomes-a-maintenance-nightmare-9c7)
