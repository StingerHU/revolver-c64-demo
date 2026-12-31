\* [A magyar nyelvű leírásért görgess lejjebb.](#magyar)

<div align="center">

<img src="images/title.png" width="640" alt="REVOLVER DEMO start picture: two smoking revolvers under the title">

# REVOLVER – Western Arena Duel · Limited demo

**Four gunslingers. Two arenas. One screen. The last one standing takes the round.**

A 1–4 player western arena shooter for the **Commodore 64**, written in 6502 machine code<br>
and built around a **16 MB RAM Expansion Unit**.

### Download: [English version](../../raw/main/download/revolver_demo_v0.207_en.zip) · [Magyar változat](../../raw/main/download/revolver_demo_v0.207_hu.zip)

Demo v0.207 · 31 December 2026 · Full game expected in Q1 2027 · Premiere on itch.io

[In the demo](#what-is-in-the-demo) · [Quick start](#quick-start) · [Controllers](#controllers-two-buttons-recommended) · [Gameplay](#gameplay) · [Heroes](#the-gunslingers) · [Arenas](#the-arenas) · [Story mode](#story-mode-dead-or-alive) · [Why the REU?](#what-the-16-mb-reu-makes-possible) · [Release plans](#release-plans)

<img src="images/gameplay.gif" width="640" alt="Four players duel in the Town while the train thunders through">

</div>

The cylinders spin, dust fills the street, and somebody is not going home tonight. REVOLVER puts up to four
players into the same arena at the same moment: no split screen, no scrolling, nowhere to hide for long.
You learn it in seconds. Then the train comes, a lantern crashes down in flames, a ghost climbs out of the grave, and
you find out how much there is to master.

> **Why REVOLVER exists:** modern takes on the C64 can do far more than the original machine, and it was time for software
> that really uses it. That was the first goal, so REVOLVER has been **designed around the REU from the very first moment**.
> [See what that brings](#what-the-16-mb-reu-makes-possible).

## What is in the demo

The demo is limited by its content, not by time: it never expires.

| | This demo | The full game |
|---|---|---|
| **Heroes** | 4: Marshal Cole, Scarlett Kane, Black Jack Mason, Red Coyote | 6: also The Shadow and Bowie Bill |
| **Arenas** | 2: Town and Graveyard, three layouts each | 7 arenas, 21 layouts |
| **Multiplayer** | duels for 2–4 players | the same, with optional ability cards |
| **Story mode** | the first two duels | seven duels, two of them against bosses, and an ending for each hero |
| **Shooting gallery** | practice for one or two players | also a bonus round in the story |
| **High scores** | kept until the machine is switched off | saved to a file |
| **Languages** | English and Hungarian | English and Hungarian |

Below, everything that only the full game has is marked **(full game)**.

## Quick start

**You need**

- a PAL Commodore 64 with an **Ultimate II+**, or an **Ultimate 64 / Ultimate 64 Elite II**
- in the Ultimate's settings: **REU enabled, 16 MB** · **Command Interface enabled** · **drive A in 1581 mode** · **no cartridge**
- a controller for each player, **preferably with two buttons** (FIRE 2 is read from the paddle line, POTX); a **Protovision 4 Player Adapter** or a compatible one for players 3 and 4
- optional: a second SID at `$D420` or `$D500`

No SID or other device may sit at `$DF00`–`$DFFF` (I/O2), because it would hide the REU.

**Start the game**

1. Download the version you want and unpack it. Keep the `.d81` and the `.reu` file in the same folder.
2. Mount the `.d81` file.
3. Type `LOAD"*",8,1`, then `RUN`.

SPACE skips the loader's logos and the intro.

**If the loader cannot find the `.reu` file**, load it from the Ultimate's menu: press ENTER on the file and choose *Load into REU*, or
set *REU Preload* with offset 0. Then start the disk again; the loader notices that the data is already there.

## Controllers: two buttons recommended

REVOLVER supports one-button joysticks, but **for the best experience we recommend a two-button controller**, one that sends its
two fire buttons on separate signal lines. REVOLVER is the **first official game developed for the WASDPad+**, a competitive
two-button controller, so that two-button control works the way it should.

| | Two-button controller (recommended) | One-button joystick |
|---|---|---|
| **Move** | 8 directions | 8 directions; your gunslinger does not turn while FIRE is held |
| **Shoot** | FIRE 1 | press FIRE |
| **Roll** | FIRE 1 + FIRE 2 together | hold FIRE and push the stick **twice quickly in the same direction**: you roll that way |
| **Special shot** | FIRE 2 | hold FIRE, then quickly **back and forward**, as seen from the way you are facing |

**Choose in the settings** (*Extras → Settings*), separately for the two pairs of players:

| Setting | At the start | When to change it |
|---|---|---|
| *2FIRE P1/P2* | enable | *disable* it if players 1 and 2 have one-button joysticks |
| *2FIRE P3/P4* | disable | *enable* it if their adapter wires the second button and they have two-button controllers |

**What the second button gives you**

- **You roll the moment you need to.** Press both buttons and you are already rolling, in the direction you hold or, without one, the way you are facing. With one button you need two pushes of the stick within about a third of a second.
- **You do not waste a bullet.** With one button, pressing FIRE for a move also fires a shot. The special shot on FIRE 2 does not.
- **More to come:** a secondary bomb throw is planned for a later version.

### Players 3 and 4

Players 3 and 4 plug into a 4-player adapter on the user port.

- **With a common adapter** (Protovision and its clones): leave *2FIRE P3/P4* on *disable*. These adapters do not wire the second button, so both players use the one-button moves above.
- **With an adapter that wires the second button:** set *2FIRE P3/P4* to *enable*, and FIRE 2 works as it does for players 1 and 2. That adapter does not exist yet; we are designing one for the game.
- The old Kingsoft/Starbyte adapters are wired differently and do not work.

**In the menus:** up and down select a line, left and right change a value, FIRE 1 confirms, and the ← key goes back. The I key shows the controls.

## Gameplay

A round is short and brutal. Everybody starts with a few lives, a six-shooter and a stamina bar. Shoot, reload, take cover, and
roll out of the line of fire before the other side reads your move. A roll costs half of your stamina, so two in a row leave
you out of breath and exposed.

- **Cover does not last.** Barrels, crates, fences and tombstones break under fire. Where they stand depends on which of the arena's three layouts you get.
- **Every hero has a special shot**: a short-range spread for three of the demo's heroes, and a wider shotgun fan for Black Jack Mason.
- **The arena joins in.** A whistle, a bell or a flicker usually warns you. What you do with it is up to you.
- **Sudden death:** when the clock runs out, every survivor is left with a single life. It can be switched off in the settings.
- **Your rules:** 2–4 players, 3, 5, 7 or 9 rounds, 20, 30 or 60 seconds each.

### The gunslingers

| | |
|:---:|:---:|
| <img src="images/hero-cole.png" width="216" alt="Marshal Cole"><br>**Marshal Cole**<br>*Lawman*<br>Takes one hit more than the others | <img src="images/hero-scarlett.png" width="216" alt="Scarlett Kane"><br>**Scarlett Kane**<br>*Bounty hunter*<br>Reloads in a flash and hardly ever stops firing |
| <img src="images/hero-black-jack.png" width="216" alt="Black Jack Mason"><br>**Black Jack Mason**<br>*Outlaw*<br>Five-pellet shotgun blast, deadly up close | <img src="images/hero-red-coyote.png" width="216" alt="Red Coyote"><br>**Red Coyote**<br>*Scout*<br>Stamina returns twice as fast, so the next roll comes sooner |

**Two more in the full game:** **The Shadow**, a ninja who throws shuriken to the left and the right at once, and **Bowie Bill**, a knife fighter
with no gun, but with five lives, fast feet and a blade that does triple damage.

### The arenas

| | |
|:---:|:---:|
| <img src="images/town.png" width="400" alt="Town with the D.W.C train"><br>**Town**<br>The whistle blows, the barrier opens, and anyone on the track is dead. Grab the crate the train leaves behind for double damage. | <img src="images/graveyard.png" width="400" alt="Graveyard with a ghost and poison gas"><br>**Graveyard**<br>Lightning, drifting poison gas, an open grave that traps you, and ghosts that no bullet can stop. |

#### Every arena has its own rules

| Arena | What sets it apart |
|---|---|
| **Town**<br>*in the demo* | The **steam train** kills anyone on the track, and rolling does not save you. While it passes, it stops bullets and hides whoever is behind it. Whoever picks up the crate it leaves behind deals double damage for eight seconds. |
| **Graveyard**<br>*in the demo* | In some rounds a cloud drifts across: nobody inside **white fog** can be hit, while **green gas** takes a life every second and a half. Falling into the open grave holds you for two seconds. Shoot at the raven and it flies off; until it returns, **ghosts** come after the players. Only a roll gets you past them. |
| **Canyon**<br>*(full game)* | The **mine cart** runs up and down its track. It costs a life if it hits you, but it also stops bullets, so it is moving cover. **Dynamite crates** blow up under fire and hurt everyone nearby. Pick up a gold nugget from the wagon and you score an extra point. |
| **Frontier**<br>*(full game)* | **Mounted archers** gallop in, draw and shoot. Nobody can walk through the campfire, but bullets fly over it. |
| **Fort Diablo**<br>*(full game)* | Hold FIRE beside the **Gatling gun** to turn it and keep shooting. Its bullets go through everything to the edge of the arena, but you cannot move, and it overheats after about three and a half seconds. When the **bell** tolls, the guard in the tower opens fire on the nearest player. Powder kegs explode. |
| **Night train**<br>*(full game)* | A gunfight on the roof of a moving train. Step into a **gap between the cars** and you lose a life. Cross on a plank or roll over it. A whistle announces the **tunnel**: roll under its low edge as it sweeps along the roof, or stand on a plank. |
| **Mississippi**<br>*(full game)* | You move at half speed in the **creek**, and bullets fly over it. The **alligator** may attack anyone who wades near its pond. Three footbridges are the dry way across, and tree crowns hide you. |

#### The ground changes, too

Every arena has **three layouts**. The game picks one at random at the start of each match, and of each story duel, so
cover and open lines of fire are not always where you remember them. During a round, the players change the arena
themselves: they shoot crates and barrels to pieces, and cover disappears.

The Town also changes with the **time of day** from round to round, in random order. The daytime heat slows your recovery in the
sun, and shade speeds it up. At night, one shot brings a lantern down and leaves a patch of fire that costs a life to walk
through; you can roll across it. In the Graveyard it is always night. In the full game the Canyon, the Frontier and Fort Diablo change with the
time of day as well.

### Ability cards: gamble before you duel (full game)

Switch the cards on, and every match begins at the saloon table. Five cards lie face down. Put your chip on one, watch them
turn over, and live with your luck: the ability is yours **for the whole match**.

| Card | What it does |
|---|---|
| **Mug of beer** | On your last life, three seconds without a hit win one life back (once per round, not in sudden death) |
| **Double load** | Your first hit of the round takes two lives |
| **Horseshoe** | One bullet or stab in four bounces off you |
| **Steel ball** | The sixth shot of the cylinder goes straight through cover |
| **Disarm** | Your first hit of the round empties the other gun |

## Story mode: dead or alive

<div align="center">
<img src="images/wanted.png" width="400" alt="WANTED poster before a duel of the story mode">
<img src="images/shooting-gallery.png" width="400" alt="Two-player shooting gallery in front of the saloon">
</div>

Pick a hero and go hunting. Every duel opens with a WANTED poster, a bounty and a few words the two of you will not take back.
The opponents fight in a style of their own, and you have a credit to continue after a lost duel (one or two, in the settings), but continuing
resets your bounty.

**The demo has the first two duels**, one in the Town and one in the Graveyard, in random order.

**In the full game** you hunt all five of the others across five arenas, and they become faster and more accurate and dodge more. Two men are waiting at the end.
On the bank of the Mississippi, **Pancho Sanza** throws dynamite and patches himself up. In Fort Diablo, **El Diablo** has eight lives,
a machine pistol and a $10,000 price on his head. Beat him, and your hero gets an ending of their own.

### Shooting gallery

Play it from the Extras menu: 45 seconds, with bandits popping up behind eight pieces of cover. Point the stick at one and press FIRE 1.

- A hit pays **$100**, a quick one **$150**, and every fifth hit in a row another **$500**.
- Shooting a civilian costs you **$500**.
- **Two players** race for the same targets: only the first to hit gets paid. Once per game a spinning star appears for a second, worth **$1000**.

In the full game the gallery is also a bonus round after the third duel of the story.

## What the 16 MB REU makes possible

The REU is not an add-on here. The primary goal of the project was to finally have a game that takes advantage of the special
abilities of modern C64 variants, such as the Ultimate II+ and the Ultimate 64. The REU has been at the centre of the design
from day one, and everything below builds on its strengths.

A Commodore 64 has 64 KB of memory. The full game's data file is **3 MB**. A RAM Expansion Unit holds all of it, and its DMA chip
can move data into the C64 at about **one byte per clock cycle**, several times faster than a copy loop on the processor.
The game treats it as a huge, instant cartridge. The demo runs on the same engine; the numbers below are the full game's.

| With the REU | What you notice |
|---|---|
| **Everything is in memory after start-up** | Arenas, menus, story screens and music change without waiting for the disk |
| **Three complete layouts for each arena**, 21 bitmap pictures in all | The same place does not always play the same way |
| **80 animation frames for each hero**, and more for Bowie Bill and the bosses | Smooth walking in eight directions, without squeezing the pictures into the C64's own memory |
| **About 570 KB of music data**, more than eight times the C64's whole memory | Tunes are streamed from the REU to the SID, one step per frame, so little processor time goes into the music |
| **Large moving scenery** | A long steam train with turning wheels in the Town; in the full game, also a night landscape rushing past the train roof in several layers |
| **Prepared light and effects** | Flickering light is copied in ready-made instead of being calculated during the duel |
| **Code on demand** | Each arena has its own program module, brought in only when needed, so it can have its own rules, hazards and tricks |
| **A 48-step intro zoom** | A smooth camera move into the sheriff's eye |

The clock speed stays at the original 1 MHz. No turbo mode is needed.

## Music and sound

Heinrich "MIKROBY" Róbert's soundtrack has its own tune for the menu, the shooting gallery and both arenas of the demo. The intro music and
*Frontier Riders*, heard under the story's dialogues, are by Stinger. In the full game there is music for every arena, with
*Iron Rails* (night train) and *Bayou Showdown* (Mississippi) by Stinger.

On **one SID**, sound effects interrupt the accompaniment and leave the melody alone. With **two SIDs**, the arena music gets one chip
to itself and the effects use the other. Choose in *Extras → Settings*: one SID, a second one at `$D420` or `$D500`, or no music.

## Release plans

- **Completion of the full game:** expected in the first quarter of 2027
- **Premiere:** on **itch.io**
- **Physical edition:** in the works, with extras for fans

## Credits

**A game by Stinger** (idea, programming, tools), Retroid Presents · **Graphics:** CoPass · **Music:** Heinrich "MIKROBY" Róbert; intro,
*Frontier Riders*, *Iron Rails* and *Bayou Showdown*: Stinger · **Testers:** Norbert Krisztián Megott, Tibor Puskás

Inspired by the card game *Bang!* The full list is in the game: Extras → Credits.

Questions and feedback: [www.retroid.hu](https://www.retroid.hu) · info@retroid.hu

*The pictures were taken in the VICE emulator.*

---

<a id="magyar"></a>

# REVOLVER – Western Aréna Párbaj · Limitált demó

**Négy pisztolyhős. Két helyszín. Egy képernyő. Az utolsó, aki talpon marad, viszi a fordulót.**

Vadnyugati párbajjáték 1–4 játékosnak **Commodore 64-re**, 6502-es gépi kódban, **16 MB-os REU memóriabővítőre** építve.

### [A magyar demó letöltése](../../raw/main/download/revolver_demo_v0.207_hu.zip)

Demó v0.207 · 2026. december 31. · A teljes játék várhatóan 2027 első negyedévében készül el · Premier az itch.io-n

[Mi van a demóban?](#mi-van-a-demóban) · [Indítás](#mi-kell-hozzá-és-hogyan-indul) · [Irányítás](#irányítás-két-gomb-ajánlott) · [Játékmenet](#játékmenet) · [Hősök](#a-hősök) · [Helyszínek](#a-helyszínek) · [Egyjátékos mód](#egyjátékos-mód-élve-vagy-halva) · [Miért a REU?](#mire-jó-a-16-mb-os-reu) · [Tervek](#tervek)

Pörögnek a dobtárak, száll a por, valaki ma este nem ér haza. A REVOLVER-ben legfeljebb négy játékos küzd ugyanazon a pályán,
ugyanabban a pillanatban: nincs osztott képernyő, nincs görgetés, és sokáig nincs hová bújni. Pillanatok alatt megtanulható. Aztán jön
a vonat, lángolva lezuhan egy lámpás, szellem mászik ki a sírból, és kiderül, mennyi mindent lehet még kitanulni benne.

> **Miért készült?** A modern C64-változatok sokkal többre képesek, mint az eredeti gép, és ideje volt egy olyan játéknak, amely ezt
> ki is használja. Ez volt az elsődleges cél, ezért a REVOLVER **az első pillanattól kezdve a REU-ra épül**.
> [Nézd meg, mit ad ez a játéknak](#mire-jó-a-16-mb-os-reu).

## Mi van a demóban?

A demót a tartalma korlátozza, nem az idő: nem jár le.

| | Ez a demó | A teljes játék |
|---|---|---|
| **Hősök** | 4: Marshal Cole, Scarlett Kane, Black Jack Mason, Red Coyote | 6: Az Árnyék és Bowie Bill is |
| **Helyszínek** | 2: Főtér és Temető, három-három pályaváltozattal | 7 helyszín, 21 pályaváltozat |
| **Többjátékos mód** | párbaj 2–4 játékosnak | ugyanez, választható képességkártyákkal |
| **Egyjátékos mód** | az első két párbaj | hét párbaj, köztük két főellenség, és minden hősnek saját befejezés |
| **Céllövölde** | gyakorlás egy vagy két játékosnak | a történetben bónuszkör is |
| **Ranglista** | a gép kikapcsolásáig marad meg | fájlba menti a játék |
| **Nyelvek** | magyar és angol | magyar és angol |

Lejjebb **(teljes játék)** jelöli, ami a demóban nincs benne.

## Mi kell hozzá, és hogyan indul?

**Kell hozzá**

- PAL **Commodore 64** **Ultimate II+** cartridge-dzsal, vagy **Ultimate 64 / Ultimate 64 Elite II**
- az Ultimate beállításaiban: **REU bekapcsolva, 16 MB** · **Command Interface bekapcsolva** · **az A meghajtó 1581 módban** · **cartridge nincs**
- játékosonként egy kontroller, **lehetőleg kétgombos** (a FIRE 2-t a játék a paddle-vonalról, a POTX-ről olvassa); a 3. és 4. játékoshoz **Protovision 4 Player Adapter** vagy azzal egyező
- választható: második SID a `$D420` vagy a `$D500` címen

A `$DF00`–`$DFFF` (I/O2) címen ne legyen SID vagy más eszköz, mert eltakarja a REU-t.

**Indítás**

1. Csomagold ki a letöltött fájlt. A `.d81` és a `.reu` maradjon ugyanabban a mappában.
2. Csatold a `.d81` fájlt.
3. Írd be: `LOAD"*",8,1`, majd `RUN`.

A betöltő logói és az intró SPACE-szel átugorhatók.

**Ha a betöltő nem találja a `.reu` fájlt**, töltsd be az Ultimate menüjéből: a fájlon ENTER, majd *Load into REU*, vagy állítsd be a
*REU Preload* pontot 0 eltolással. Utána indítsd újra a lemezt: a betöltő észreveszi, hogy az adat már a REU-ban van.

## Irányítás: két gomb ajánlott

A játék az egygombos joystickokat is támogatja, de **a legjobb élményhez kétgombos kontrollert ajánlunk**, amely a két tűzgombot
külön jelúton küldi. A REVOLVER a **WASDPad+** kompetitív kétgombos kontroller **első hivatalos fejlesztése**, hogy a kétgombos
irányítás úgy működjön, ahogyan kell.

| | Kétgombos kontroller (ajánlott) | Egygombos joystick |
|---|---|---|
| **Mozgás** | 8 irány | 8 irány; amíg nyomva tartod a tüzet, a hősöd nem fordul el |
| **Lövés** | FIRE 1 | FIRE |
| **Gurulás** | FIRE 1 + FIRE 2 együtt | FIRE nyomva tartva, és **kétszer gyorsan ugyanabba az irányba**: arra gurulsz |
| **Speciális lövés** | FIRE 2 | FIRE nyomva tartva, és gyorsan **hátra, majd előre**, ahhoz képest, amerre a hősöd néz |

**A beállításokban** (*Extra → Beállítások*) a két játékospárnak külön választható:

| Beállítás | Alapból | Mikor állítsd át? |
|---|---|---|
| *2FIRE P1/P2* | igen | nem-re, ha az 1. és 2. játékos egygombos joystickkal játszik |
| *2FIRE P3/P4* | nem | igen-re, ha az adapter a második gombot is beköti, és kétgombos kontrollerek vannak rajta |

**Mit ad a második gomb?**

- **Azonnal gurulsz.** A két gomb együttes megnyomására a hősöd rögtön gurul a tartott irányba, irány nélkül pedig arra, amerre néz. Egy gombbal ehhez két mozdulat kell kb. harmad másodpercen belül.
- **Nem megy el fölöslegesen egy golyó.** Egy gombnál a mozdulat elején a játék mindig lő is egyet. A FIRE 2-re adott speciális lövésnél ez nincs.
- **Később:** egy másodlagos bombadobás is tervben van.

### A 3. és 4. játékos

A 3. és 4. játékos a userportra dugott 4 játékos adapterrel játszik.

- **Szokásos adapterrel** (Protovision és klónjai): a *2FIRE P3/P4* maradjon „nem”. Ezek az adapterek nem kötik be a második gombot, ezért a két játékos az egygombos mozdulatokat használja.
- **A második gombot is bekötő adapterrel:** állítsd a *2FIRE P3/P4* sort „igen”-re, és a FIRE 2 úgy működik, mint az 1. és 2. játékosnál. Ilyen adapter még nincs, most tervezzük a játékhoz.
- A régi Kingsoft/Starbyte adapterek más bekötésűek, azokkal nem működik.

**A menükben:** fel/le a sorok között, balra/jobbra az értékek, FIRE 1 választ, a ← billentyű visszalép. Az I billentyű az irányítást mutatja.

## Játékmenet

Egy forduló rövid és kíméletlen. Mindenki néhány élettel, hatlövetűvel és staminával indul. Lőj, tölts újra, keress fedezéket, és
gurulj ki a tűzvonalból, mielőtt a másik kiismer. Egy gurulás a stamina felét viszi el, ezért két egymás utáni gurulás után
kifulladsz, és meg kell várnod, amíg a stamina újra megtelik.

- **A fedezék nem tart örökké.** A hordók, ládák, kerítések és sírkövek szétlőhetők. A helyük a három pályaváltozattól függ.
- **Minden hősnek van speciális lövése:** a demóban hárman rövid hatótávú, szóródó lövést adnak le, Black Jack Mason pedig szélesebb sörétes legyezőt.
- **A pálya is beleszól.** Fütty, harang vagy villogás általában előre jelzi. Hogy mit kezdesz vele, az rajtad áll.
- **Hirtelen halál:** ha lejár az idő, minden túlélőnek egy élete marad. A beállításokban kikapcsolható.
- **A te szabályaid:** 2–4 játékos, 3, 5, 7 vagy 9 forduló, fordulónként 20, 30 vagy 60 másodperc.

### A hősök

| Hős | Szerep | Különlegesség |
|---|---|---|
| **Marshal Cole** | törvényőr | egy találattal többet bír ki, mint a többiek |
| **Scarlett Kane** | fejvadász | villámgyorsan tölt újra, szinte folyamatosan tüzel |
| **Black Jack Mason** | bandita | ötsörétes speciális lövés, közelről pusztító |
| **Red Coyote** | felderítő | kétszer olyan gyorsan visszatérő stamina, hamarabb jön az új gurulás |
| **Az Árnyék** *(teljes játék)* | ninja | egyszerre balra és jobbra dob shurikent |
| **Bowie Bill** *(teljes játék)* | késes | nem lő, hanem szúr: háromszoros sebzés, öt élet, gyors láb |

### A helyszínek

| Helyszín | Mitől különleges? |
|---|---|
| **Főtér**<br>*a demóban* | A **gőzvonat** mindenkit megöl a sínen, a gurulás sem véd. Amíg elhalad, felfogja a golyókat, és eltakarja, aki mögötte áll. Az utána maradt láda nyolc másodpercig dupla sebzést ad. |
| **Temető**<br>*a demóban* | Egyes fordulókban felhő úszik át: a **fehér ködben** állót nem lehet eltalálni, a **zöld gáz** másfél másodpercenként egy életet vesz el. A nyitott sír két másodpercig fogva tart. Lövésre a holló elrepül, és amíg távol van, **szellemek** jönnek a játékosokra. A golyó nem fog rajtuk, csak gurulással lehet kitérni. |
| **Kanyon**<br>*(teljes játék)* | A **csille** fel-le jár a sínen: ha elüt, egy életbe kerül, de a golyókat is felfogja, tehát mozgó fedezék. A **dinamitos ládák** lövésre felrobbannak. A lovaskocsiról lehulló aranyrög egy pontot ér. |
| **Határvidék**<br>*(teljes játék)* | **Lovas íjászok** vágtatnak be, és nyilaznak. A tábortűzön nem lehet átmenni, de a golyó átrepül fölötte. |
| **Erőd**<br>*(teljes játék)* | Állj a **gatling** mellé, és tartsd nyomva a tüzet: forgathatod, és folyamatosan lő, a lövedékei mindenen áthatolnak. Közben nem mozoghatsz, és kb. három és fél másodperc után túlmelegszik. Ha megkondul a **harang**, a toronyőr a legközelebbi játékosra lő. A lőporos hordók robbannak. |
| **Éjszakai vonat**<br>*(teljes játék)* | Tűzharc egy robogó vonat tetején. Aki a **kocsik közé** lép, egy életet veszít; pallón vagy gurulva lehet átjutni. Sípszó jelzi az **alagutat**: gurulj át az alacsony pereme alatt, vagy állj egy pallóra. |
| **Mississippi**<br>*(teljes játék)* | A **patakban** fele olyan gyorsan haladsz, a golyók átszállnak fölötte. Az **aligátor** rátámadhat arra, aki a tava közelében gázol. Három gyaloghíd vezet át szárazon, a fák lombja pedig eltakar. |

**A pálya is változik.** Minden helyszínnek **három pályaváltozata** van. A játék minden meccs és minden egyjátékos párbaj elején véletlenszerűen választ közülük.
Forduló közben ti magatok is átalakítjátok a pályát: a szétlőtt ládák és hordók helyén nem marad fedezék.

A Főtéren fordulónként a **napszak** is változik, véletlenszerű sorrendben. Nappal a tűző napon lassabban, árnyékban gyorsabban
tér vissza a stamina. Éjszaka egy lövéssel leverhetők a lámpások: a tűz egy életbe kerül annak, aki belelép, de gurulva át lehet jutni rajta. A Temetőben
mindig éjszaka van. A teljes játékban a Kanyon, a Határvidék és az Erőd napszakai is változnak.

### Képességkártyák: szerencsejáték a párbaj előtt (teljes játék)

Ha bekapcsolod, minden meccs a szalon asztalánál kezdődik. Öt lap fekszik lefordítva. Tedd az egyikre a zsetonod, nézd végig, ahogy
megfordulnak, és élj a szerencséddel: a képesség **az egész meccsre** a tiéd.

| Kártya | Mit tud? |
|---|---|
| **Korsó sör** | az utolsó életednél három másodperc találat nélkül visszaad egy életet (fordulónként egyszer, hirtelen halálban nem) |
| **Dupla töltet** | a forduló első találatod két életet visz |
| **Patkó** | négyből egy golyó vagy szúrás lepattan rólad |
| **Acélgolyó** | a tár hatodik lövése átmegy a fedezéken |
| **Lefegyverzés** | a forduló első találatod kiüríti az ellenfél tárát |

## Egyjátékos mód: élve vagy halva

Válassz hőst, és indulj vadászni. Minden párbaj előtt WANTED-plakát, vérdíj és néhány olyan mondat jön, amit egyikőtök sem
von vissza. Az ellenfelek mind a maguk stílusában harcolnak. Vesztes párbaj után a kreditedből folytathatod (egy vagy kettő, a beállításokban),
de a vérdíjad nullázódik.

**A demóban az első két párbaj játszható**, egy a Főtéren és egy a Temetőben, véletlenszerű sorrendben.

**A teljes játékban** mind az öt másik hőst levadászod öt helyszínen, és egyre gyorsabbak, pontosabbak, ügyesebben gurulnak. A végén két ember vár:
a Mississippi partján **Pancho Sanza**, aki dinamitot dob és gyógyítja magát, az Erődben pedig **El Diablo**, nyolc élettel, géppisztollyal és 10 000 dolláros vérdíjjal. Ha legyőzöd,
a hősöd saját befejezést kap.

### Céllövölde

Az Extra menüből indul: 45 másodperc, a banditák nyolc fedezék mögül bukkannak fel. Told a joystickot a célpont irányába, és lőj FIRE 1-gyel.

- Egy találat **$100**, gyorsan elkapva **$150**, minden ötödik egymás utáni találat még **$500**.
- Ha civilt lősz le, az **$500** mínusz.
- **Két játékossal** közösek a célpontok: csak az kap pénzt, aki előbb talál. Játékonként egyszer egy forgó csillag is felvillan, **$1000**-t ér.

A teljes játékban a harmadik párbaj után bónuszkörként is jön.

## Mire jó a 16 MB-os REU?

A REU itt nem kiegészítő. A projekt elsődleges célja az volt, hogy végre szülessen egy játék, amely kihasználja a modern C64-változatok,
például az Ultimate II+ és az Ultimate 64 különleges képességeit. A REU az első naptól a tervezés középpontjában áll, és minden, ami itt következik, az előnyeire épül.

A Commodore 64-nek 64 KB memóriája van. A teljes játék adatfájlja **3 MB**. A REU az egészet egyszerre tárolja, a DMA-áramköre pedig
órajelenként kb. **egy bájtot** tud a C64-be másolni, többször gyorsabban, mint a processzor egy másolóciklussal. A játék úgy
használja, mint egy óriási, azonnal elérhető cartridge-ot. A demó ugyanezzel a motorral fut; a lenti számok a teljes játékéi.

| A REU-val | Amit észreveszel belőle |
|---|---|
| **Indítás után minden a memóriában van** | A helyszínek, menük, történetképek és zenék lemezre várás nélkül váltanak |
| **Helyszínenként három teljes pályaváltozat**, összesen 21 bitmap kép | Ugyanaz a hely nem mindig ugyanúgy játszódik |
| **Hősönként 80 animációs fázis**, Bowie Billnek és a főellenségeknek még több | Folyamatos járás nyolc irányba, anélkül, hogy a képeket a C64 saját memóriájába kellene zsúfolni |
| **Kb. 570 KB zenei adat**, a C64 teljes memóriájának több mint nyolcszorosa | A zene a REU-ból érkezik a SID-be, képkockánként egy lépés, így alig visz el processzoridőt |
| **Nagy, mozgó díszletek** | A Főtéren hosszú gőzvonat forgó kerekekkel; a teljes játékban a vonat teteje mellett több rétegben elsuhanó éjszakai táj is |
| **Előre elkészített fények és effektek** | A pislákoló fényt készen másolja be a játék, nem a párbaj közben számolja ki |
| **Programrészek igény szerint** | Minden helyszínnek saját programmodulja van, ezért saját szabályai, veszélyei és trükkjei lehetnek |
| **48 lépéses közelítés az intróban** | A kamera folyamatosan közelít a seriff szemére |

Az órajel az eredeti 1 MHz marad, turbó mód nem kell.

## Zene és hang

Heinrich „MIKROBY” Róbert zenéi külön szólnak a menüben, a céllövöldében és a demó mindkét helyszínén. Az intró zenéje és a párbeszédek alatt hallható
**Frontier Riders** Stinger szerzeménye. A teljes játékban minden helyszínnek van zenéje; az **Iron Rails** (éjszakai vonat) és a
**Bayou Showdown** (Mississippi) szintén Stingeré.

**Egy SID-en** a hangeffektek a kíséret helyére lépnek, a dallam végig szól. **Két SID-del** a pályák zenéje külön chipet kap, az effektek a másikon szólnak. Az *Extra → Beállítások*
oldalon választható: egy SID, második SID a `$D420` vagy a `$D500` címen, vagy nincs zene.

## Tervek

- **A teljes játék elkészülése:** várhatóan 2027 első negyedéve
- **Premier:** az **itch.io**-n
- **Fizikai kiadás:** készül, extrákkal a rajongóknak

## Készítők

**A Game by Stinger** (ötlet, programozás, eszközök), Retroid Presents · **Grafika:** CoPass · **Zene:** Heinrich „MIKROBY” Róbert; az intró, a
Frontier Riders, az Iron Rails és a Bayou Showdown: Stinger · **Tesztelők:** Norbert Krisztián Megott, Tibor Puskás

Az ihletet a *Bang!* kártyajáték adta. A teljes lista a játékban: Extra → Credits.

Kérdés, visszajelzés: [www.retroid.hu](https://www.retroid.hu) · info@retroid.hu
