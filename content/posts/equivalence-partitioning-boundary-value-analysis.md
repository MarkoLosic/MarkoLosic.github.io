---
title: "Equivalence Partitioning and Boundary Value Analysis: The Boundaries Worth Testing Aren't Always in the Spec"
title_sr: "Particionisanje ekvivalencije i analiza graničnih vrijednosti: granice vrijedne testiranja nisu uvijek u specifikaciji"
date: 2026-12-07
time: 18:30
tags: [test-strategy, manual-testing]
excerpt: A practical refresher on equivalence partitioning and boundary value analysis, and the infrastructure and pagination limits most test suites miss.
excerpt_sr: Praktičan podsjetnik na particionisanje ekvivalencije i analizu graničnih vrijednosti, i na infrastrukturna ograničenja i ograničenja paginacije koja većina test suite-ova propusti.
image: assets/blog/equivalence-partitioning-boundary-value-analysis.jpg
---
A test suite can have hundreds of passing cases and still miss the bug that takes down production, because almost nobody tests the exact value where behavior changes. Equivalence partitioning (EP) and boundary value analysis (BVA) are two of the oldest techniques in the test design toolbox, old enough that most QA engineers learned them once, nodded, and never applied them systematically again. That's a mistake, because the bugs they're built to catch — off-by-one errors, miscoded comparisons, silent failures at a limit nobody documented — are still some of the most common defects reaching production.

![Illustration of boundary value analysis: a tester kneels with a magnifying glass at the border between colored partitions on a number line, where small test objects cluster right at the boundary](assets/blog/equivalence-partitioning-boundary-value-analysis.jpg)

## The two techniques, briefly

Equivalence partitioning starts by splitting an input domain into groups that the system is supposed to treat the same way. If an API accepts a page size between 1 and 100, you don't need to test every integer in that range — you need one representative value from "valid" (say, 50), one from "too small" (0), and one from "too large" (150). That's three tests instead of 151, with the same defect-finding power, as long as the system really does treat every value inside a partition alike.

Boundary value analysis then targets the edges of those partitions, because that's where implementations actually go wrong. A developer who means to write `size <= 100` and instead writes `size < 100` has created a defect that equivalence partitioning's "any valid value" test (50) will never catch, but a boundary test at exactly 100 will.

There are two common ways to run BVA. Two-value BVA tests each boundary and its nearest neighbor on the other side of the partition: for a limit of 100, that's 100 and 101. Three-value BVA adds the neighbor on the same side too: 99, 100, and 101. The extra value matters more than it looks. If "size ≤ 100" is miscoded as "size = 100," the pair from two-value BVA (100 and 101) both behave as expected and the defect slips through — only 99, which should pass but doesn't, exposes it. Three-value BVA costs one more test case per boundary and catches a class of bugs two-value BVA structurally cannot.

## Where this plays out: a pagination example

Imagine an internal reporting API that returns records in pages, with a documented limit of 100 items per page. The spec's boundary is obvious: test page sizes of 99, 100, and 101. Those three cases pass. What the spec doesn't mention is that the underlying export job has a separate, undocumented runtime cap: any query that has to scan 1,000 rows or more hits a 30-second timeout. With offset pagination, page 10 at 100 items per page scans rows 1 through 1,000. A client paging through a large report works fine for nine pages, then the tenth page — landing exactly on the row-count ceiling — times out.

The boundary that actually broke production wasn't a form-field limit anyone wrote down. It was an infrastructure boundary: a runtime cap buried in a job scheduler config, invisible to anyone reading the API spec. The same pattern shows up constantly in other forms — a session cookie the browser silently drops once it grows past 4 KB after a user links a fifth OAuth provider, a billing job tested against 30-day months that breaks on February's 28, a connection pool sized for 20 concurrent queries that was never tested at 21.

A simple table makes the planning concrete:

| Boundary | Just below | At the boundary | Just above |
|---|---|---|---|
| Page size ≤ 100 | 99 (valid) | 100 (valid) | 101 (rejected) |
| Rows scanned < 1,000 (undocumented) | 999 (succeeds) | 1,000 (times out) | 1,001 (times out) |
| Cookie size ≤ 4,096 bytes | 4,095 bytes (stored) | 4,096 bytes (stored) | 4,097 bytes (silently dropped) |

The first row is what the spec tells you to test. The second and third rows are what actually ship the incident.

## Pitfalls and limits

BVA is not free, and it's easy to apply badly:

- **Confusing the border with the boundary values.** The border is the line between two partitions; the boundary values are the concrete inputs on either side of it. Testing "around 100" in the abstract catches nothing — you have to pick 99, 100, and 101 (or whichever values the constraint actually implies).
- **Misreading the constraint's wording.** "At least 100," "fewer than 100," and "up to 100" each put the boundary in a different place. A large share of off-by-one defects trace back to a tester or developer misreading exactly this kind of phrase.
- **Treating the documented spec as the full list of boundaries.** The pagination example above is the normal case, not the exception: config files, database column widths, third-party API quotas, and infrastructure timeouts create boundaries the product spec never mentions.
- **Assuming BVA applies cleanly to multiple interacting inputs.** Classic BVA is built for one variable at a time. When two or more inputs interact (a discount percentage and an order total that must jointly stay under a fraud threshold, for instance), you need domain analysis or combinatorial techniques layered on top, not more single-variable boundary tests.
- **Missing boundaries where the output doesn't visibly change.** If a shipping fee is the same amount on both sides of a weight threshold, a boundary test that only checks the output value won't reveal anything — you have to test close enough to find where the fee actually does change.

## What to do next

1. For your next feature, write down every input's constraints in plain language first, then translate each "at least," "fewer than," and "up to" into an explicit boundary value before you start automating.
2. Pick one existing suite and run a quick audit: for each numeric or length-based input, do your tests include the boundary and both its neighbors, or just "a valid value" and "an invalid value"?
3. Ask where the undocumented boundaries live — config limits, provider quotas, pagination page counts, timeout thresholds — and add at least one test at each that you find.
4. For a boundary where two inputs interact, don't force single-variable BVA onto it; flag it for a combinatorial or domain-analysis pass instead.

When inputs interact, [Pairwise Testing](/blog/pairwise-combinatorial-testing/) is the natural next step, [Property-Based Testing](/blog/property-based-testing-automated-test-generation/) can hunt for boundaries you didn't know existed, and [Risk-Based Testing Prioritization](/blog/risk-based-testing-prioritization/) helps decide which boundaries deserve a test first.


## Sources

- [Boundary Value Analysis white paper — ISTQB](https://istqb.org/wp-content/uploads/2025/10/Boundary-Value-Analysis-white-paper.pdf)
- [Boundary Value Analysis: The Functional Testing Technique That Catches Off-By-One Bugs — QAwerk](https://qawerk.com/blog/boundary-value-analysis/)
- [RFC 6265: HTTP State Management Mechanism (cookie size limits) — IETF](https://datatracker.ietf.org/doc/html/rfc6265)

<!--sr-->

Test suite može imati stotine testova koji prolaze, a ipak propustiti bag koji obori produkciju, jer skoro niko ne testira tačnu vrijednost na kojoj se ponašanje mijenja. Particionisanje ekvivalencije (equivalence partitioning, EP) i analiza graničnih vrijednosti (boundary value analysis, BVA) su dvije od najstarijih tehnika dizajna testova, dovoljno stare da ih je većina QA inženjera naučila jednom, klimnula glavom i nikad ih više nije sistematski primijenila. To je greška, jer bagovi za koje su napravljene — off-by-one greške, pogrešno napisana poređenja, tihi padovi na granici koju niko nije dokumentovao — i dalje su među najčešćim defektima koji stignu do produkcije.

![Ilustracija analize graničnih vrijednosti: testerka kleči sa lupom na granici između obojenih particija na brojevnoj pravoj, gdje se mali test objekti gomilaju tačno uz granicu](assets/blog/equivalence-partitioning-boundary-value-analysis.jpg)

## Dvije tehnike, ukratko

Particionisanje ekvivalencije počinje tako što se domen ulaza podijeli na grupe koje bi sistem trebalo da tretira na isti način. Ako API prima veličinu stranice od 1 do 100, ne morate testirati svaki cijeli broj u tom opsegu — treba vam jedna reprezentativna vrijednost iz grupe "validno" (recimo 50), jedna iz "premalo" (0) i jedna iz "previše" (150). To su tri testa umjesto 151, sa istom moći pronalaženja defekata, pod uslovom da sistem zaista tretira svaku vrijednost unutar particije jednako.

Analiza graničnih vrijednosti zatim cilja ivice tih particija, jer tu implementacije zaista griješe. Developer koji je htio da napiše `size <= 100`, a napisao je `size < 100`, napravio je defekt koji test "bilo koja validna vrijednost" (50) iz particionisanja ekvivalencije nikad neće uhvatiti, ali granični test tačno na 100 hoće.

Postoje dva uobičajena načina da se radi BVA. BVA sa dvije vrijednosti testira svaku granicu i njenog najbližeg susjeda sa druge strane particije: za ograničenje od 100 to su 100 i 101. BVA sa tri vrijednosti dodaje i susjeda sa iste strane: 99, 100 i 101. Ta dodatna vrijednost je važnija nego što izgleda. Ako je "size ≤ 100" pogrešno napisano kao "size = 100", par iz BVA sa dvije vrijednosti (100 i 101) ponaša se kako se očekuje i defekt prolazi — samo 99, koje bi trebalo da prođe, a ne prolazi, ga otkriva. BVA sa tri vrijednosti košta jedan test više po granici i hvata klasu bagova koju BVA sa dvije vrijednosti strukturno ne može da uhvati.

## Gdje se ovo dešava: primjer sa paginacijom

Zamislite interni API za izvještaje koji vraća zapise po stranicama, sa dokumentovanim ograničenjem od 100 stavki po stranici. Granica iz specifikacije je očigledna: testirajte veličine stranice 99, 100 i 101. Ta tri testa prolaze. Ono što specifikacija ne pominje je da export job ispod toga ima zasebno, nedokumentovano ograničenje: svaki upit koji mora da skenira 1.000 ili više redova udari u timeout od 30 sekundi. Kod offset paginacije, deseta stranica sa 100 stavki skenira redove od 1 do 1.000. Klijent koji lista veliki izvještaj radi bez problema devet stranica, a onda deseta stranica — koja pada tačno na plafon broja redova — istekne.

Granica koja je zaista oborila produkciju nije bilo ograničenje polja u formi koje je neko zapisao. Bila je to infrastrukturna granica: ograničenje vremena izvršavanja zakopano u konfiguraciji job scheduler-a, nevidljivo svakome ko čita specifikaciju API-ja. Isti obrazac se stalno pojavljuje u drugim oblicima — session kolačić koji pregledač tiho odbaci kad naraste preko 4 KB nakon što korisnik poveže peti OAuth provajder, job za naplatu testiran na mjesecima od 30 dana koji pukne na februarskih 28, connection pool dimenzionisan za 20 istovremenih upita koji nikad nije testiran na 21.

Jednostavna tabela čini planiranje konkretnim:

| Granica | Odmah ispod | Na granici | Odmah iznad |
|---|---|---|---|
| Veličina stranice ≤ 100 | 99 (validno) | 100 (validno) | 101 (odbijeno) |
| Skenirani redovi < 1.000 (nedokumentovano) | 999 (uspješno) | 1.000 (timeout) | 1.001 (timeout) |
| Veličina kolačića ≤ 4.096 bajtova | 4.095 bajtova (sačuvan) | 4.096 bajtova (sačuvan) | 4.097 bajtova (tiho odbačen) |

Prvi red je ono što vam specifikacija kaže da testirate. Drugi i treći red su ono što zaista izazove incident.

## Zamke i ograničenja

BVA nije besplatan i lako ga je loše primijeniti:

- **Miješanje granice i graničnih vrijednosti.** Granica je linija između dvije particije; granične vrijednosti su konkretni ulazi sa obje strane te linije. Testiranje "negdje oko 100" u apstraktnom smislu ne hvata ništa — morate izabrati 99, 100 i 101 (ili koje god vrijednosti ograničenje zaista podrazumijeva).
- **Pogrešno čitanje formulacije ograničenja.** "Najmanje 100", "manje od 100" i "do 100" svaka stavlja granicu na drugo mjesto. Veliki dio off-by-one defekata potiče od testera ili developera koji je pogrešno pročitao upravo ovakvu frazu.
- **Tretiranje dokumentovane specifikacije kao potpune liste granica.** Primjer sa paginacijom iznad je normalan slučaj, a ne izuzetak: konfiguracioni fajlovi, širine kolona u bazi, kvote API-ja trećih strana i infrastrukturni timeout-i stvaraju granice koje specifikacija proizvoda nikad ne pominje.
- **Pretpostavka da se BVA čisto primjenjuje na više ulaza koji utiču jedan na drugi.** Klasični BVA je napravljen za jednu promjenljivu odjednom. Kad dva ili više ulaza utiču jedan na drugi (na primjer procenat popusta i ukupan iznos narudžbe koji zajedno moraju ostati ispod praga za prevaru), treba vam domain analysis ili kombinatorne tehnike povrh toga, a ne još graničnih testova za jednu promjenljivu.
- **Propuštanje granica na kojima se izlaz vidljivo ne mijenja.** Ako je cijena dostave ista sa obje strane praga težine, granični test koji provjerava samo izlaznu vrijednost neće ništa otkriti — morate testirati dovoljno blizu da nađete gdje se cijena zaista mijenja.

## Šta dalje

1. Za sljedeću funkcionalnost prvo zapišite ograničenja svakog ulaza običnim jezikom, pa svako "najmanje", "manje od" i "do" prevedite u eksplicitnu graničnu vrijednost prije nego što počnete sa automatizacijom.
2. Izaberite jedan postojeći suite i uradite brzu reviziju: da li za svaki numerički ulaz ili ulaz zasnovan na dužini vaši testovi uključuju granicu i oba njena susjeda, ili samo "jednu validnu" i "jednu nevalidnu vrijednost"?
3. Pitajte gdje žive nedokumentovane granice — konfiguraciona ograničenja, kvote provajdera, broj stranica u paginaciji, pragovi timeout-a — i dodajte bar jedan test na svakoj koju nađete.
4. Za granicu na kojoj dva ulaza utiču jedan na drugi ne gurajte na silu BVA za jednu promjenljivu; označite je za kombinatornu analizu ili domain analysis.

Kad ulazi utiču jedan na drugi, [Pairwise testiranje](/sr/blog/pairwise-combinatorial-testing/) je prirodan sljedeći korak, [Property-based testiranje](/sr/blog/property-based-testing-automated-test-generation/) može da pronađe granice za koje niste ni znali, a [Testiranje zasnovano na riziku](/sr/blog/risk-based-testing-prioritization/) pomaže da odlučite koje granice prve zaslužuju test.


## Izvori

- [Boundary Value Analysis white paper — ISTQB](https://istqb.org/wp-content/uploads/2025/10/Boundary-Value-Analysis-white-paper.pdf)
- [Boundary Value Analysis: The Functional Testing Technique That Catches Off-By-One Bugs — QAwerk](https://qawerk.com/blog/boundary-value-analysis/)
- [RFC 6265: HTTP State Management Mechanism (ograničenja veličine kolačića) — IETF](https://datatracker.ietf.org/doc/html/rfc6265)
