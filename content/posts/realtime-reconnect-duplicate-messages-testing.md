---
title: "Testing Real-Time Features: The Reconnect Bug That Shows the Same Message Twice"
title_sr: "Testiranje real-time funkcija: bag pri ponovnom povezivanju koji istu poruku prikaže dvaput"
date: 2026-12-11
time: 09:00
tags: [qa, real-world-use-case, websocket, real-time-testing, reconnection]
excerpt: Why chat, live dashboards, and collaboration tools duplicate or lose updates after a dropped connection, and how to actually test for it.
excerpt_sr: Zašto chat, live dashboardi i alati za saradnju dupliraju ili gube ažuriranja nakon prekida veze, i kako to zaista testirati.
image: assets/blog/realtime-reconnect-duplicate-messages-testing.jpg
---
Picture opening a chat app on a train that goes through a tunnel. The connection drops for ten seconds, comes back, and the message you sent right before the tunnel is now sitting in the thread twice. Nobody tapped "send" again — the app did that on its own while reconnecting. This is one of the most common bugs in any feature built on a live connection, and it almost never shows up in a test suite that only checks the happy path where the network never blinks.

![Illustration: a train leaves a tunnel as the connection goes from "Connection lost" to "Reconnected (WebSocket)", and a phone chat shows the same message "Hey, is the store still open?" twice, flagged as a duplicate bug; a timeline below reads Message sent → Dropped signal → Reconnect → Duplicate message (id: 42)](assets/blog/realtime-reconnect-duplicate-messages-testing.jpg)

## Why reconnection is where real-time bugs hide

Chat threads, live dashboards, multiplayer tools, and collaborative documents all rely on a WebSocket: a connection that stays open so the server can push updates to the app, instead of the app having to keep asking "anything new?" every few seconds. While that connection is open and stable, these features generally behave. The interesting failures show up at the edges — the moment the connection drops and the app tries to pick back up where it left off.

The reason is structural, not incidental. A single open connection normally delivers messages in the order they were sent, but reconnecting after a drop opens a brand-new connection, and anything that was in flight during the gap has no guaranteed place in that new sequence. If the client re-subscribes to a data feed without checking whether it was already subscribed, it gets two copies of everything that arrives next. If it has no way to ask "what did I miss," it just quietly loses whatever happened while it was offline. Both bugs can sit in production for a long time, because on a fast, stable connection they never fire.

## A support-chat widget, reconnecting mid-ticket

To make this concrete, imagine a team shipping a live support-chat widget for an online store (the scenario below is illustrative, not a specific real incident). A customer is mid-conversation with a support agent when their phone briefly loses signal. The widget auto-reconnects a few seconds later, and the customer sees the agent's last reply appear a second time. Separately, a QA engineer testing on an unreliable office Wi-Fi notices that messages sent by the agent during the exact moment of a dropped connection never arrive at all — the customer's view simply skips ahead.

Both bugs trace back to the same root cause: the team had tested that the widget reconnects, but never tested what state the conversation was in after it reconnected. The connection indicator turned green again, which the test suite treated as success. Whether the message history was complete and free of duplicates was never actually checked.

## What a reconnect test actually needs to check

A useful reconnect test does three things: establishes a connection, forces a disconnect partway through a sequence of messages, and then asserts on the exact final state the client ends up with — not just that it reconnected. One common fix for the underlying bug is to give every message a unique ID or an increasing sequence number, so both the server and the client can tell a duplicate from a genuinely new message. A simplified version looks like this:

```javascript
// Client remembers the ID of the last message it has processed
let offset = getLastSeenOffset(); // 0 on first connection

socket.on('chat message', (msg, id) => {
  if (id <= offset) return;  // already applied this one, ignore it
  renderMessage(msg);
  offset = id;
});

// On reconnect, the client tells the server where it left off
socket.on('connect', () => {
  socket.emit('resume', { since: offset });
});
```

In plain terms: instead of trusting that reconnecting means "all caught up," the client remembers the last message it actually processed and tells the server to resume from there. The server, in turn, needs to be able to answer "what happened after offset X," which usually means persisting recent events rather than only pushing them live.

A reconnect test suite built around this should specifically check:

- **Duplicate delivery** — disconnect and reconnect mid-stream, then assert that no message appears twice in the final state, not just that the count "looks about right."
- **Out-of-order delivery** — send several messages in quick succession around a disconnect and confirm they're applied in the right order, since a new connection doesn't inherit the ordering guarantees of the old one.
- **Silent gaps** — hold a message back during the disconnected window and confirm it's delivered on resume, instead of being dropped because the client only listens for new events, not missed ones.

## Pitfalls and limits

This approach has real limits worth knowing before you invest in it. Testing that the connection indicator turns green again is easy and tempting, but it tells you nothing about whether application state recovered correctly — treat "reconnected" and "caught up" as two separate things to verify. Simulating disconnects in a test environment (killing a socket, pausing a container) also doesn't fully reproduce real mobile network conditions, where connections degrade gradually, frames arrive fragmented, and timeouts behave less predictably than a clean cut. And chasing a strict no-duplicates, no-gaps guarantee is sometimes the wrong investment: a live stock ticker or a "someone is typing" indicator can usually tolerate an occasional duplicate or stale frame, while a shared document or an order queue usually cannot. Decide which guarantee the feature actually needs before building tests (and client logic) around the strongest one.

## What to do next

- Write at least one test that disconnects mid-sequence and asserts the exact final state after reconnect, not just that the socket reconnected.
- Give messages or events a stable ID or sequence number, so both your tests and your production code can tell a duplicate from something new.
- Test the resume path on purpose: send an event while the client is disconnected and confirm it's delivered once reconnection completes.
- Write down which delivery guarantee the feature actually needs — occasional duplicates tolerated, no loss but duplicates handled downstream, or neither — so the test suite is checking against a real requirement instead of a guess.

## Sources

- [How to test WebSocket APIs: handshakes, auth, reconnection, and repeatable scenarios](https://dev.to/jeff_pdc/how-to-test-websocket-apis-handshakes-auth-reconnection-and-repeatable-scenarios-557p) — DEV Community
- [Socket.IO: Delivery guarantees](https://socket.io/docs/v4/delivery-guarantees) — Socket.IO documentation
- [How to Test WebSocket Reconnection and Network Failures in .NET](https://www.c-sharpcorner.com/article/how-to-test-websocket-reconnection-and-network-failures-in-net) — C# Corner
- [Build a Reconnecting SSE Task Stream With Node.js](https://dev.to/magickong/build-a-reconnecting-sse-task-stream-with-nodejs-g92) — DEV Community

<!--sr-->
Zamisli da otvoriš chat aplikaciju u vozu koji prolazi kroz tunel. Veza pukne na deset sekundi, vrati se, a poruka koju si poslao tik prije tunela sad stoji u razgovoru dvaput. Niko nije ponovo pritisnuo „pošalji“ — aplikacija je to uradila sama dok se ponovo povezivala. Ovo je jedan od najčešćih bagova u svakoj funkciji koja radi preko žive veze, i gotovo nikad se ne pojavi u testovima koji provjeravaju samo „srećan put“, gdje mreža nikad ne trepne.

![Ilustracija: voz izlazi iz tunela dok veza prelazi iz „Connection lost“ u „Reconnected (WebSocket)“, a chat na telefonu prikazuje istu poruku „Hey, is the store still open?“ dvaput, označenu kao duplikat bag; ispod je vremenska linija: poruka poslata → izgubljen signal → ponovno povezivanje → duplirana poruka (id: 42)](assets/blog/realtime-reconnect-duplicate-messages-testing.jpg)

## Zašto se real-time bagovi kriju baš u ponovnom povezivanju

Chat razgovori, live dashboardi, alati za više igrača i dokumenti na kojima više ljudi radi istovremeno oslanjaju se na WebSocket: vezu koja ostaje otvorena da bi server mogao sam da gura ažuriranja aplikaciji, umjesto da aplikacija svakih par sekundi pita „ima li nešto novo?“. Dok je ta veza otvorena i stabilna, ove funkcije uglavnom rade kako treba. Zanimljive greške se pojavljuju na ivicama — u trenutku kad veza pukne i aplikacija pokuša da nastavi tamo gdje je stala.

Razlog je u samoj strukturi, a ne slučajnost. Jedna otvorena veza obično isporučuje poruke redom kojim su poslate, ali ponovno povezivanje nakon prekida otvara potpuno novu vezu, i ono što je bilo „u letu“ tokom prekida nema zagarantovano mjesto u tom novom nizu. Ako se klijent ponovo pretplati na tok podataka bez provjere da li je već pretplaćen, dobija dvije kopije svega što stigne poslije. Ako nema način da pita „šta sam propustio“, jednostavno tiho izgubi sve što se desilo dok je bio offline. Oba baga mogu dugo da žive u produkciji, jer se na brzoj, stabilnoj vezi nikad ne aktiviraju.

## Chat podrške koji se ponovo povezuje usred tiketa

Da bude konkretnije, zamisli tim koji pušta live chat podrške za online prodavnicu (scenario je ilustrativan, nije konkretan stvarni incident). Kupac je usred razgovora sa agentom podrške kad mu telefon nakratko izgubi signal. Widget se sam ponovo poveže nakon par sekundi, a kupac vidi agentov posljednji odgovor po drugi put. Odvojeno od toga, QA inženjer koji testira na nepouzdanom kancelarijskom Wi-Fi-ju primijeti da poruke koje agent pošalje baš u trenutku prekida veze nikad ne stignu — kupčev prikaz jednostavno preskoči naprijed.

Oba baga imaju isti uzrok: tim je testirao da se widget ponovo povezuje, ali nikad nije testirao u kakvom je stanju razgovor nakon što se povezao. Indikator veze je ponovo postao zelen, i testovi su to tretirali kao uspjeh. Da li je istorija poruka kompletna i bez duplikata, niko zapravo nije provjerio.

## Šta test ponovnog povezivanja zaista treba da provjeri

Koristan test ponovnog povezivanja radi tri stvari: uspostavi vezu, nasilno je prekine usred niza poruka, a zatim provjerava tačno konačno stanje u kojem klijent završi — ne samo da se ponovo povezao. Jedno uobičajeno rješenje za sam bag je da svaka poruka dobije jedinstveni ID ili rastući redni broj, kako bi i server i klijent mogli da razlikuju duplikat od zaista nove poruke. Pojednostavljena verzija izgleda ovako:

```javascript
// Klijent pamti ID posljednje poruke koju je obradio
let offset = getLastSeenOffset(); // 0 pri prvom povezivanju

socket.on('chat message', (msg, id) => {
  if (id <= offset) return;  // ovu smo već primijenili, ignoriši je
  renderMessage(msg);
  offset = id;
});

// Pri ponovnom povezivanju klijent kaže serveru gdje je stao
socket.on('connect', () => {
  socket.emit('resume', { since: offset });
});
```

Prostim riječima: umjesto da vjeruje da „ponovo povezan“ znači „sve sustigao“, klijent pamti posljednju poruku koju je stvarno obradio i kaže serveru da nastavi odatle. Server, sa svoje strane, mora da zna da odgovori na pitanje „šta se desilo poslije offseta X“, što obično znači da čuva skorašnje događaje, a ne da ih samo gura uživo.

Skup testova ponovnog povezivanja izgrađen oko ovoga treba posebno da provjeri:

- **Duplu isporuku** — prekini i ponovo uspostavi vezu usred toka, pa provjeri da se nijedna poruka ne pojavljuje dvaput u konačnom stanju, a ne samo da broj poruka „otprilike izgleda u redu“.
- **Isporuku van redoslijeda** — pošalji nekoliko poruka brzo jednu za drugom oko trenutka prekida i potvrdi da su primijenjene pravim redom, jer nova veza ne nasljeđuje garancije redoslijeda stare.
- **Tihe rupe** — zadrži poruku tokom perioda bez veze i potvrdi da je isporučena pri nastavku, umjesto da se izgubi zato što klijent sluša samo nove događaje, a ne propuštene.

## Zamke i ograničenja

Ovaj pristup ima stvarna ograničenja koja vrijedi znati prije nego što uložiš vrijeme. Testirati da indikator veze ponovo postane zelen je lako i primamljivo, ali ti ne govori ništa o tome da li se stanje aplikacije ispravno oporavilo — tretiraj „ponovo povezan“ i „sve sustigao“ kao dvije odvojene stvari koje treba provjeriti. Simuliranje prekida u test okruženju (gašenje socketa, pauziranje kontejnera) takođe ne reprodukuje u potpunosti stvarne uslove mobilne mreže, gdje veza slabi postepeno, frejmovi stižu isjeckani, a timeouti se ponašaju manje predvidljivo nego kod čistog prekida. I jurenje stroge garancije „bez duplikata, bez rupa“ ponekad je pogrešna investicija: live berzanski ticker ili indikator „neko kuca“ obično može da podnese povremeni duplikat ili zastario frejm, dok dijeljeni dokument ili red narudžbi obično ne može. Odluči koju garanciju funkcija zaista treba prije nego što gradiš testove (i logiku klijenta) oko najstrože.

## Šta dalje

- Napiši bar jedan test koji prekine vezu usred niza i provjerava tačno konačno stanje nakon ponovnog povezivanja, a ne samo da se socket ponovo povezao.
- Daj porukama ili događajima stabilan ID ili redni broj, kako bi i testovi i produkcijski kod mogli da razlikuju duplikat od nečeg novog.
- Namjerno testiraj putanju nastavka: pošalji događaj dok je klijent bez veze i potvrdi da je isporučen kad se povezivanje završi.
- Zapiši koju garanciju isporuke funkcija zaista treba — povremeni duplikati su prihvatljivi, bez gubitaka ali sa duplikatima koji se rješavaju dalje u sistemu, ili ni jedno ni drugo — kako bi testovi provjeravali stvarni zahtjev, a ne pretpostavku.

## Izvori

- [How to test WebSocket APIs: handshakes, auth, reconnection, and repeatable scenarios](https://dev.to/jeff_pdc/how-to-test-websocket-apis-handshakes-auth-reconnection-and-repeatable-scenarios-557p) — DEV Community
- [Socket.IO: Delivery guarantees](https://socket.io/docs/v4/delivery-guarantees) — Socket.IO dokumentacija
- [How to Test WebSocket Reconnection and Network Failures in .NET](https://www.c-sharpcorner.com/article/how-to-test-websocket-reconnection-and-network-failures-in-net) — C# Corner
- [Build a Reconnecting SSE Task Stream With Node.js](https://dev.to/magickong/build-a-reconnecting-sse-task-stream-with-nodejs-g92) — DEV Community
