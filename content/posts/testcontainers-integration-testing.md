---
title: "Testcontainers: What Real Dependencies in Your Test Suite Actually Buy You, and What They Cost in CI"
title_sr: "Testcontainers: šta zaista dobijate sa pravim zavisnostima u testovima, a koliko vas to košta u CI-ju"
date: 2026-12-28
time: 09:00
tags: [qa, test-automation, testcontainers, integration-testing, ci-cd]
excerpt: A practical look at using Testcontainers to run integration tests against real databases and queues, and the CI pitfalls that come with it.
excerpt_sr: Praktičan pogled na Testcontainers — kako da integracione testove pokrećete nad pravim bazama i redovima poruka, i koje zamke to donosi u CI-ju.
image: assets/blog/testcontainers-integration-testing.jpg
---
A test suite can be green for months and still miss the bug that takes down production on deploy day. One common reason: the tests never talked to the real database, queue, or cache your app depends on — they talked to a lightweight stand-in that behaves just differently enough to let a real problem through. Testcontainers is a tool built to close that gap by running the actual dependency, in a disposable Docker container, for the length of a single test run.

![Isometric illustration of shipping containers labeled Postgres, Redis, Kafka and Database on platforms and a conveyor belt. On the left, gauges titled "CI runner resources" show CPU at 82% next to a memory gauge and a "Docker daemon" icon, above a code window reading "Tests passed" and "Testcontainers started in 3.4s". On the right, server racks carry a continuous integration pipeline: Build, Testcontainers, Integration tests, Deploy](assets/blog/testcontainers-integration-testing.jpg)

## The problem with convenient stand-ins

A common integration-testing shortcut is to swap a production dependency for something smaller and faster: an in-memory database instead of the real one, a fake queue instead of the real message broker. It's a reasonable instinct — these stand-ins start in milliseconds and need no extra infrastructure. The catch is that an in-memory database is not the same database engine your app runs against in production, and the two don't always agree on what's valid. A schema migration can use syntax the in-memory substitute quietly accepts and the production database rejects, and a test suite built on that substitute will never see the failure until it's a deploy-time outage.

This is the gap Testcontainers is designed to close. Instead of a stand-in, each test (or test suite) starts a real instance of the dependency — Postgres, MySQL, Redis, Kafka, Elasticsearch, whatever the app actually uses — inside a Docker container (a lightweight, isolated package that runs a piece of software as if it had its own small machine), runs the tests against it, and tears the container down afterward. The library exists for most major languages (Java, Go, .NET, Python, Node), and the pattern is the same everywhere: describe the container you need, wait until it's actually ready, point your test's connection string at it, run the test.

## What this looks like in practice

Here's a trimmed example in Java with JUnit 5, starting a real Postgres container for a repository test:

```java
@Testcontainers
class OrderRepositoryTest {

    @Container
    static PostgreSQLContainer<?> postgres =
        new PostgreSQLContainer<>("postgres:16")
            .withDatabaseName("orders_test");

    @Test
    void savesAndReloadsAnOrder() {
        var dataSource = DataSourceBuilder.create()
            .url(postgres.getJdbcUrl())
            .username(postgres.getUsername())
            .password(postgres.getPassword())
            .build();

        var repo = new OrderRepository(dataSource);
        repo.save(new Order("ord-1", "pending"));

        assertThat(repo.findById("ord-1").status())
            .isEqualTo("pending");
    }
}
```

Nothing here is mocked. The test runs real SQL against a real Postgres engine, through the same JDBC driver and the same Flyway or Liquibase migrations the application uses in production, so a migration that's invalid on real Postgres fails the test instead of surfacing after a deploy. Frameworks like Spring Boot, Quarkus, and Micronaut now wire this up almost automatically, injecting the container's connection details straight into the app's configuration so you don't hand-wire a data source for every test class.

Two patterns are worth adopting from the start rather than retrofitting later. First, let the library assign the container's port at runtime (`postgres.getJdbcUrl()` above) instead of hardcoding one — a fixed port collides the moment two test suites run side by side in CI. Second, for a test suite with dozens of integration test classes, starting a fresh container per class adds up fast; a shared "singleton container" that starts once for the whole run (or persists across local runs with a reuse flag) cuts that cost sharply without weakening the tests, since each test still resets its own data.

## Pitfalls and limits

Real infrastructure is heavier than a fake one, and that weight shows up in specific, predictable ways.

**CI runners get resource-starved fast.** A database container competes with your test runner for the same CPU and memory the CI box has, and many pipelines run Docker-in-Docker (one Docker daemon running inside another, needed when the CI job itself runs in a container), which adds a second layer of disk overhead on top of an already loaded runner. Run three or four such containers in parallel and container startup — not your application code — becomes the slowest, least predictable part of the pipeline.

**`Thread.sleep` is a trap, not a fix.** It's tempting to wait a fixed number of seconds for a container to be "ready," but readiness time varies with image pull speed and host load, so a fixed sleep is either too short (flaky failures) or too long (a slow suite) depending on the day. Poll for the actual condition you care about — a port accepting connections, a health endpoint returning 200 — with a sensible timeout, and let the test fail fast with a real error when that condition is never met.

**Leaked containers quietly eat CI capacity.** Every container a test starts needs to be stopped, including on a failed test; skip that and CI runners accumulate zombie containers until a job starts failing with "resource exhausted" errors that have nothing to do with the code being tested.

**It's not a universal replacement.** Locked-down CI environments without Docker access can't run it at all, and for a feature that's genuinely covered by a fast unit test, spinning up a container is pure overhead with no payoff. The right scope is the integration layer: the handful of tests that specifically exist to catch what a fake dependency would hide.

## What to do next

- Pick one integration test suite that currently runs against an in-memory or mocked database, and convert its slowest or most-trusted test to a real container for the same engine you run in production.
- Replace any fixed-delay waits in that suite with a polling check against an actual readiness signal.
- If the suite has more than a handful of test classes, introduce a shared container (singleton pattern, or your framework's built-in Testcontainers support) before the per-class startup cost becomes a CI complaint.
- Budget CI resources explicitly for this suite — run it on its own job or with limited parallelism — rather than discovering the contention after flaky failures start.

## Sources

- [Testcontainers Explained: Bringing Real Services to Your Test Suite, DZone](https://dzone.com/articles/testcontainers-explained-bringing-real-services-to)
- [Stop Lying to Your Tests: Real Infrastructure Testing with Testcontainers (Spring Boot 4), DEV Community](https://dev.to/ximanta/stop-lying-to-your-tests-real-infrastructure-testing-with-testcontainers-spring-boot-4-pl9)
- [Testcontainers Best Practices, Docker](https://www.docker.com/blog/testcontainers-best-practices/)
- [SeaTunnel Test Coding Guide: dynamic ports, polling over sleep, resource cleanup](https://seatunnel.apache.org/docs/3.1.0/developer/test-coding-guide)

<!--sr-->
Testovi mogu mjesecima biti zeleni, a da ipak propuste bug koji obori produkciju na dan deploya. Jedan čest razlog: testovi nikad nisu razgovarali sa pravom bazom, redom poruka ili kešom od kojih aplikacija zavisi — razgovarali su sa laganom zamjenom koja se ponaša taman toliko drugačije da pravi problem prođe. Testcontainers je alat napravljen da zatvori tu rupu: pokreće pravu zavisnost, u Docker kontejneru za jednokratnu upotrebu, tačno onoliko koliko traje jedno pokretanje testova.

![Izometrijska ilustracija brodskih kontejnera sa natpisima Postgres, Redis, Kafka i Database na platformama i pokretnoj traci. Lijevo, mjerači sa naslovom „CI runner resources“ prikazuju CPU na 82%, pored mjerača memorije i ikone „Docker daemon“, a ispod njih je prozor sa kodom i porukama „Tests passed“ i „Testcontainers started in 3.4s“. Desno, na serverskim ormarima je prikazan CI pipeline: Build, Testcontainers, Integration tests, Deploy](assets/blog/testcontainers-integration-testing.jpg)

## Problem sa praktičnim zamjenama

Česta prečica u integracionom testiranju je da se produkcijska zavisnost zamijeni nečim manjim i bržim: in-memory baza umjesto prave, lažni red umjesto pravog message brokera. Instinkt je razuman — takve zamjene se pokreću za nekoliko milisekundi i ne traže dodatnu infrastrukturu. Kvaka je u tome što in-memory baza nije isti engine nad kojim vaša aplikacija radi u produkciji, a njih dvije se ne slažu uvijek oko toga šta je ispravno. Migracija šeme može da koristi sintaksu koju in-memory zamjena tiho prihvati, a produkcijska baza odbije, i testovi izgrađeni na toj zamjeni nikad neće vidjeti grešku dok ona ne postane pad pri deployu.

Upravo tu rupu Testcontainers treba da zatvori. Umjesto zamjene, svaki test (ili skup testova) pokreće pravu instancu zavisnosti — Postgres, MySQL, Redis, Kafka, Elasticsearch, šta god aplikacija zaista koristi — unutar Docker kontejnera (laganog, izolovanog paketa koji pokreće softver kao da ima svoju malu mašinu), izvrši testove nad njom, i poslije ugasi kontejner. Biblioteka postoji za većinu glavnih jezika (Java, Go, .NET, Python, Node), a obrazac je svuda isti: opišite kontejner koji vam treba, sačekajte da zaista bude spreman, usmjerite connection string testa na njega, pokrenite test.

## Kako to izgleda u praksi

Evo skraćenog primjera u Javi sa JUnit 5, koji pokreće pravi Postgres kontejner za test repozitorijuma:

```java
@Testcontainers
class OrderRepositoryTest {

    @Container
    static PostgreSQLContainer<?> postgres =
        new PostgreSQLContainer<>("postgres:16")
            .withDatabaseName("orders_test");

    @Test
    void savesAndReloadsAnOrder() {
        var dataSource = DataSourceBuilder.create()
            .url(postgres.getJdbcUrl())
            .username(postgres.getUsername())
            .password(postgres.getPassword())
            .build();

        var repo = new OrderRepository(dataSource);
        repo.save(new Order("ord-1", "pending"));

        assertThat(repo.findById("ord-1").status())
            .isEqualTo("pending");
    }
}
```

Ovdje ništa nije mockovano. Test izvršava pravi SQL nad pravim Postgres engineom, kroz isti JDBC drajver i iste Flyway ili Liquibase migracije koje aplikacija koristi u produkciji, pa migracija koja nije ispravna na pravom Postgresu obori test umjesto da ispliva nakon deploya. Frameworci kao što su Spring Boot, Quarkus i Micronaut danas ovo povezuju skoro automatski: podatke za konekciju na kontejner ubacuju pravo u konfiguraciju aplikacije, pa ne morate ručno da povezujete izvor podataka za svaku test klasu.

Dva obrasca vrijedi usvojiti od početka, umjesto da ih naknadno ugrađujete. Prvo, pustite biblioteku da dodijeli port kontejnera pri pokretanju (`postgres.getJdbcUrl()` iznad) umjesto da ga upišete fiksno — fiksni port dovodi do sudara čim se dva skupa testova pokrenu uporedo u CI-ju. Drugo, kod projekta sa desetinama integracionih test klasa, trošak pokretanja novog kontejnera po klasi se brzo nakupi; zajednički „singleton kontejner“ koji se pokrene jednom za cijelo izvršavanje (ili ostaje živ između lokalnih pokretanja uz reuse opciju) drastično smanjuje taj trošak, a ne slabi testove, jer svaki test i dalje resetuje svoje podatke.

## Zamke i ograničenja

Prava infrastruktura je teža od lažne, i ta težina se pokazuje na konkretne, predvidljive načine.

**CI runneri brzo ostanu bez resursa.** Kontejner sa bazom se takmiči sa test runnerom za isti CPU i istu memoriju koju CI mašina ima, a mnogi pipelinei koriste Docker-in-Docker (jedan Docker daemon koji radi unutar drugog, potreban kada se i sam CI posao izvršava u kontejneru), što dodaje još jedan sloj opterećenja diska na već opterećen runner. Pokrenite tri ili četiri takva kontejnera paralelno i pokretanje kontejnera — a ne kod vaše aplikacije — postaje najsporiji i najmanje predvidljiv dio pipelinea.

**`Thread.sleep` je zamka, a ne rješenje.** Primamljivo je sačekati fiksan broj sekundi da kontejner bude „spreman“, ali vrijeme do spremnosti zavisi od brzine preuzimanja imagea i opterećenja mašine, pa je fiksno čekanje, zavisno od dana, ili prekratko (nestabilni testovi) ili predugo (spori testovi). Umjesto toga, periodično provjeravajte stvarni uslov koji vam je bitan — port koji prihvata konekcije, health endpoint koji vraća 200 — uz razuman timeout, i pustite da test brzo padne sa pravom greškom kada se taj uslov ne ispuni.

**Zaostali kontejneri tiho jedu CI kapacitet.** Svaki kontejner koji test pokrene mora i da se ugasi, čak i kada test padne; preskočite to i na CI runnerima se gomilaju zombi kontejneri, dok neki posao ne počne da pada sa „resource exhausted“ greškama koje nemaju nikakve veze sa kodom koji se testira.

**Nije univerzalna zamjena.** Zaključana CI okruženja bez pristupa Dockeru uopšte ne mogu da ga pokrenu, a za funkcionalnost koju brz unit test zaista pokriva, podizanje kontejnera je čist trošak bez ikakve koristi. Pravo mjesto mu je integracioni sloj: ona nekolicina testova koji postoje baš zato da uhvate ono što bi lažna zavisnost sakrila.

## Šta dalje

- Izaberite jedan skup integracionih testova koji se trenutno izvršava nad in-memory ili mockovanom bazom, i prebacite njegov najsporiji test, ili onaj kojem najviše vjerujete, na pravi kontejner sa istim engineom koji koristite u produkciji.
- Zamijenite sva fiksna čekanja u tom skupu periodičnom provjerom stvarnog signala spremnosti.
- Ako skup ima više od nekoliko test klasa, uvedite zajednički kontejner (singleton obrazac ili ugrađenu Testcontainers podršku vašeg frameworka) prije nego što trošak pokretanja po klasi postane pritužba na CI.
- Eksplicitno planirajte CI resurse za ove testove — pokrećite ih u zasebnom poslu ili uz ograničen paralelizam — umjesto da borbu za resurse otkrijete tek kada testovi počnu nasumično da padaju.

## Izvori

- [Testcontainers Explained: Bringing Real Services to Your Test Suite, DZone](https://dzone.com/articles/testcontainers-explained-bringing-real-services-to)
- [Stop Lying to Your Tests: Real Infrastructure Testing with Testcontainers (Spring Boot 4), DEV Community](https://dev.to/ximanta/stop-lying-to-your-tests-real-infrastructure-testing-with-testcontainers-spring-boot-4-pl9)
- [Testcontainers Best Practices, Docker](https://www.docker.com/blog/testcontainers-best-practices/)
- [SeaTunnel Test Coding Guide: dynamic ports, polling over sleep, resource cleanup](https://seatunnel.apache.org/docs/3.1.0/developer/test-coding-guide)
