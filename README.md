\* [A magyar nyelvű leírásért görgess lejjebb.](#magyar)

<div align="center">

<img src="images/title.png" width="640" alt="REVOLVER DEMO start picture: two smoking revolvers under the title">

# REVOLVER – Western Arena Duel · Limited demo

**Grab a joystick, call your friends, and settle it like they did in the old west.**

A western shoot-out for 1–4 players on the **Commodore 64** with a **16 MB REU**

### Download: [English version](../../raw/main/download/revolver_demo_v0.207_en.zip) · [Magyar változat](../../raw/main/download/revolver_demo_v0.207_hu.zip)

Demo v0.207 · 31 December 2026

[What's in the demo?](#whats-in-the-demo) · [Getting started](#getting-started) · [Controls](#controls) · [How a duel goes](#how-a-duel-goes) · [Heroes](#pick-your-gunslinger) · [Arenas](#where-youll-be-fighting) · [Story mode](#playing-alone) · [Why a REU?](#why-does-it-need-a-reu) · [What's next](#whats-next)

<img src="images/gameplay.gif" width="640" alt="Four players duel in the Town while the train thunders through">

</div>

Howdy, stranger! Glad you stopped by.

REVOLVER is best with a few friends squeezed onto the same sofa. Up to four of you share one screen and one dusty arena, and whoever is
still standing at the end takes the round. You'll have the hang of it within a minute. Then the train whistle blows while you're
busy aiming at somebody, and you'll see why everyone wants "just one more round".

## What's in the demo?

Quite a lot, actually, and it won't expire on you. It's simply a smaller slice of the game:

| | In this demo | In the full game |
|---|---|---|
| **Heroes** | Marshal Cole, Scarlett Kane, Black Jack Mason and Red Coyote | The Shadow and Bowie Bill join them |
| **Arenas** | Town and Graveyard, three layouts each | 7 arenas, 21 layouts |
| **With friends** | duels for 2–4 players | plus ability cards, if you like to gamble |
| **Story mode** | the first two duels | seven duels, two of them against bosses, and an ending for each hero |
| **Shooting gallery** | practice, for one or two | a bonus round in the story, too |
| **High scores** | remembered until you switch off | saved to a file |

You can play it in English or in Hungarian. Further down you'll also read about things that only the full game has. We've marked those, so you won't
go looking for them here.

## Getting started

Here's what you'll need:

- a PAL Commodore 64 with an **Ultimate II+**, or an **Ultimate 64 / Ultimate 64 Elite II**
- these settings on the Ultimate: **REU enabled, 16 MB** · **Command Interface enabled** · **drive A in 1581 mode** · **no cartridge**
- a controller each, ideally with two fire buttons, and a **Protovision 4 Player Adapter** (or a compatible one) if there are three or four of you
- a second SID at `$D420` or `$D500`, if you happen to have one. It's a treat, but you don't need it.

Got everything? Then:

1. Download the version you'd like and unpack it. Keep the `.d81` and the `.reu` file together in the same folder.
2. Mount the `.d81`.
3. Type `LOAD"*",8,1`, then `RUN`, and off you go. Seen the intro already? SPACE skips it.

**It can't find the `.reu` file?** Don't worry, you can load it by hand: press ENTER on the file in the Ultimate's menu, choose *Load into REU*
and start the disk again. *REU Preload* with offset 0 works as well. And if the REU doesn't seem to be there at all, check whether a SID or
some other device is sitting at `$DF00`–`$DFFF`, because that hides it.

## Controls

One fire button is enough to play. If you can, though, do try it with **two buttons**, on a controller that sends them on separate signal lines. It feels so much
better! REVOLVER is in fact the first official game developed for the **WASDPad+**, a competitive two-button controller.

| | With two buttons | With one button |
|---|---|---|
| **Move** | push the stick, 8 directions | the same, but you won't turn while you hold FIRE |
| **Shoot** | FIRE 1 | FIRE |
| **Roll** | FIRE 1 + FIRE 2 together | hold FIRE and push the stick twice, quickly, the way you want to roll |
| **Special shot** | FIRE 2 | hold FIRE, then flick the stick back and forward, as seen from the way you're facing |

So what do you gain with that second button? Mostly time. Both buttons down, and you're already rolling, while the one-button move takes two
pushes within about a third of a second. You also save a bullet, since a one-button move always starts with a shot. We're planning a
bomb throw for later as well.

Tell the game what you're holding under *Extras → Settings*:

| Setting | To begin with | Change it when… |
|---|---|---|
| *2FIRE P1/P2* | enable | …players 1 and 2 have one-button joysticks: *disable* |
| *2FIRE P3/P4* | disable | …your adapter passes on the second button and you have the controllers for it: *enable* |

**Are you player 3 or 4?** You plug into the 4-player adapter on the user port. The usual adapters, Protovision's and its clones, don't wire the
second button, so stick with the one-button moves and leave *2FIRE P3/P4* on *disable*. We're designing an adapter that does wire it, and the game
is already prepared for it. Old Kingsoft/Starbyte adapters unfortunately won't work; they're wired differently.

In the menus, up and down pick a line, left and right change it, FIRE 1 says yes and the ← key takes you back. Forgot which button does what? Press I.

## How a duel goes

You start with a few lives, six bullets and a stamina bar. Shoot, duck behind something, reload, and roll out of the way when things get hot. Just
don't get carried away with the rolling: each one eats half of your stamina, and after two in a row you'll be standing there panting while everybody else
takes aim.

Don't get too attached to your cover, either. Barrels, crates, fences and even tombstones fall apart when they're shot at. And if everyone
is hiding when the clock runs out? Then it's **sudden death**, with one life left for each survivor. (Too cruel? You can switch it off.)

You decide how long the evening gets: 2–4 players, 3, 5, 7 or 9 rounds, with 20, 30 or 60 seconds for each.

### Pick your gunslinger

| | |
|:---:|:---:|
| <img src="images/hero-cole.png" width="216" alt="Marshal Cole"><br>**Marshal Cole**<br>The lawman is a tough one: he can take one more hit than the others. A good pick for your first duel. | <img src="images/hero-scarlett.png" width="216" alt="Scarlett Kane"><br>**Scarlett Kane**<br>By the time you've noticed that this bounty hunter is reloading, she's shooting again. |
| <img src="images/hero-black-jack.png" width="216" alt="Black Jack Mason"><br>**Black Jack Mason**<br>Don't let this outlaw get close! His special shot is a five-pellet shotgun blast. | <img src="images/hero-red-coyote.png" width="216" alt="Red Coyote"><br>**Red Coyote**<br>Love rolling around? The scout's stamina comes back twice as fast as anyone else's. |

In the full game you'll also meet **The Shadow**, a ninja who throws shuriken left and right at the same time, and **Bowie Bill**, who thinks guns are for
other people. He brings a knife that does triple damage, five lives and a pair of very quick feet.

### Where you'll be fighting

| | |
|:---:|:---:|
| <img src="images/town.png" width="400" alt="Town with the D.W.C train"> | <img src="images/graveyard.png" width="400" alt="Graveyard with a ghost and poison gas"> |

**Town** looks peaceful until you hear the whistle. When the barrier opens, get off the track, because nothing saves you from the train, not even a roll. While it
rattles past it stops bullets, so you can catch your breath behind it. Then run for the crate it leaves behind: double damage for eight seconds! The
time of day changes from round to round, too. In the midday heat you recover faster in the shade, and at night you can shoot down
the lanterns. They leave a patch of fire that costs a life, unless you roll through it.

**Graveyard** is where it gets spooky. If white fog drifts in, hide in it, since nobody can hit you there. If the cloud is green, run! That one is poison and takes a life every
second and a half. Mind the open grave, or you'll spend two seconds in it as a sitting duck. And please leave the raven alone. Shoot at it and it
flies away, and until it's back, ghosts come after you. Bullets won't stop them. You can only roll out of their way.

Each arena comes in three layouts, and the game draws one for every match. So the barrel you hid behind last time may well be somewhere else today.

**And in the full game?** Five more places to get into trouble:

- **Canyon:** dynamite crates, a mine cart that's both a danger and moving cover, and a wagon that drops gold nuggets worth a point.
- **Frontier:** mounted archers gallop in while you're circling the campfire. You can't cross the fire, but your bullets can.
- **Fort Diablo:** there's a Gatling gun in the middle. Need we say more? Well, it overheats, you can't move while you're firing it, and when the bell tolls, the guard in the tower joins in.
- **Night train:** a gunfight on the roof of a moving train. Jump the gaps between the cars with a roll, and when you hear the whistle, get ready to roll under the edge of the tunnel.
- **Mississippi:** you can wade through the creek, slowly. The alligator likes that. The three footbridges are safer, and you can hide behind the crowns of the trees.

### Feeling lucky? (full game)

If you turn on the **ability cards**, the match begins at the saloon table. Five cards lie face down, you put your chip on one, and
whatever it turns out to be is yours for the whole match:

- **Mug of beer:** down to your last life? Survive three seconds without a hit and you get one back, once per round. (Not in sudden death, sorry.)
- **Double load:** your first hit of the round takes two lives.
- **Horseshoe:** about one in four bullets and stabs simply bounces off you.
- **Steel ball:** the sixth bullet in your cylinder goes straight through cover.
- **Disarm:** your first hit of the round empties the other one's gun.

## Playing alone

<div align="center">
<img src="images/wanted.png" width="400" alt="WANTED poster before a duel of the story mode">
<img src="images/shooting-gallery.png" width="400" alt="Two-player shooting gallery in front of the saloon">
</div>

Nobody around tonight? The computer will gladly shoot at you. In story mode you pick a hero and go bounty hunting. Every duel starts with a WANTED poster and a bit of
trash talk, and each opponent fights in their own way. Lose one, and you can continue as long as you have a credit, but the bounty you've
collected is gone.

In the demo you can play the first two duels, one in the Town and one in the Graveyard. The full game goes on from there: you'll face all five of the others, each
sharper than the last. After them comes **Pancho Sanza**, who throws dynamite on the bank of the Mississippi and patches himself up in between. And
finally, in Fort Diablo, there's **El Diablo** himself, with eight lives, a machine pistol and a $10,000 price on his head. Beat him and you'll find out what becomes of
your hero.

### Warm up at the shooting gallery

You'll find it in the Extras menu. For 45 seconds bandits keep popping up from behind the scenery; point the stick at them and fire. You get $100 for a
hit, $150 if you're quick, and another $500 for every fifth in a row. Careful with the civilians, though: shoot one and you pay $500.

It's even more fun for two, because you're both after the same targets and only the faster one gets paid. Keep an eye out for the spinning star,
too. It shows up once, only for a second or so, and it's worth $1000!

## Why does it need a REU?

Because that's how the whole thing started. Today's C64s, the Ultimate II+ and the Ultimate 64 among them, can do things we could only dream of back
then, yet hardly any software makes use of it. We wanted to finally see a game that does. So the REU wasn't bolted on later: REVOLVER was built around it from
the very first moment.

And what does it give you? Think of it this way: the C64 has 64 KB of memory, while the full game's data comes to about **3 MB**. All of that sits in the
REU, and its DMA chip can hand it to the C64 at roughly **a byte per clock cycle**, several times faster than the processor could copy it. It's like having a giant
cartridge where everything is always within reach. Here's where you'll notice it (the numbers are from the full game, but the demo runs on the same engine):

- **You never wait for the disk.** Once the game has started, arenas, menus, story pages and music are simply there.
- **Everybody moves smoothly.** Each hero has 80 animation frames, and Bowie Bill and the bosses have even more. They'd never fit into the C64's own memory.
- **The arenas keep changing.** There are 21 complete bitmap pictures, three for each arena.
- **The music gets plenty of room.** There's about 570 KB of it, over eight times the C64's whole memory. It streams from the REU to the SID step by step, so it hardly takes any processor time.
- **Big things can move.** Like the long steam train in the Town with its turning wheels, or, in the full game, the night landscape rushing past the train in several layers.
- **The light flickers nicely.** The lamplight is prepared in advance and only has to be copied in, so the duel doesn't slow down because of it.
- **Every arena can have its own tricks.** Each one brings its own piece of program, which is loaded only when you play there.
- **The intro can show off a bit.** Watch for the zoom into the sheriff's eye. It takes 48 steps!

And all this at the good old 1 MHz. You don't need to turn on any turbo mode.

## Music

Turn it up! The tunes in the menu, the shooting gallery and both arenas of the demo are by Heinrich "MIKROBY" Róbert. Stinger wrote the intro music and *Frontier
Riders*, which plays while the duellists are insulting each other, and in the full game also *Iron Rails* for the night train and *Bayou Showdown* for the Mississippi.

It all works on a single SID. If you have two, the music gets one to itself in the arenas and the gunshots go to the other. You can set this up under *Extras →
Settings*, or turn the music off if the neighbours complain.

## What's next?

We expect to finish the full game in the **first quarter of 2027**, and it will premiere on **itch.io**. A physical edition is in the works as well, with a few extras for
the fans.

Until then, have fun with the demo, and tell us how you liked it! You can reach us at [www.retroid.hu](https://www.retroid.hu) or info@retroid.hu.

## Who made it?

- **Idea, programming, tools:** Stinger (Retroid)
- **Graphics:** CoPass
- **Music:** Heinrich "MIKROBY" Róbert and Stinger
- **Testers:** Norbert Krisztián Megott, Péter Krajnyák, Tibor Puskás
- **Thanks to:** keviny, kumite, igyenes, Ko-Ko, Róbert Tihanyi, RetroStation

And a big thank-you to the card game *Bang!* for the inspiration.

*We took the pictures in the VICE emulator.*

---

<a id="magyar"></a>

# REVOLVER – Western Aréna Párbaj · Limitált demó

**Kapd elő a joystickot, hívd át a haverokat, és intézzétek el úgy, ahogy a vadnyugaton szokás!**

Vadnyugati lövöldözés 1–4 játékosnak, **Commodore 64-re**, **16 MB-os REU-val**

### [A magyar demó letöltése](../../raw/main/download/revolver_demo_v0.207_hu.zip)

Demó v0.207 · 2026. december 31.

[Mi van a demóban?](#mi-van-a-demóban) · [Hogyan indul?](#hogyan-indul) · [Irányítás](#irányítás) · [Így zajlik egy párbaj](#így-zajlik-egy-párbaj) · [Hősök](#válassz-pisztolyhőst) · [Helyszínek](#itt-fogtok-lövöldözni) · [Egyedül](#ha-egyedül-játszol) · [Miért kell a REU?](#miért-kell-hozzá-reu) · [Mi jön még?](#mi-jön-még)

Üdv, idegen! Örülünk, hogy erre jártál.

A REVOLVER akkor az igazi, ha páran összezsúfolódtok a gép előtt. Akár négyen is lövöldözhettek egymásra ugyanazon a poros pályán, és aki a végén még áll a
lábán, azé a forduló. Egy perc alatt bele lehet jönni. Aztán épp céloznál valakire, amikor füttyent a vonat, és máris érteni fogod, miért hangzik
el annyiszor, hogy „na jó, még egy menet”.

## Mi van a demóban?

Elég sok minden, és nem is jár le. Egyszerűen csak egy kisebb szeletet kapsz a játékból:

| | Ebben a demóban | A teljes játékban |
|---|---|---|
| **Hősök** | Marshal Cole, Scarlett Kane, Black Jack Mason és Red Coyote | hozzájuk csatlakozik Az Árnyék és Bowie Bill |
| **Helyszínek** | Főtér és Temető, három-három pályaváltozattal | 7 helyszín, 21 pályaváltozat |
| **Haverokkal** | párbaj 2–4 játékosnak | plusz képességkártyák, ha szeretsz szerencsézni |
| **Egyjátékos mód** | az első két párbaj | hét párbaj, köztük két főellenség, és minden hősnek saját befejezés |
| **Céllövölde** | gyakorolni, egyedül vagy ketten | a történetben bónuszkörként is |
| **Ranglista** | kikapcsolásig emlékszik rád | fájlba menti az eredményeket |

Magyarul és angolul is játszhatod. Lejjebb olyasmiről is mesélünk, ami csak a teljes játékban lesz benne. Ezeket jeleztük, nehogy itt keresd őket.

## Hogyan indul?

Ezekre lesz szükséged:

- egy PAL Commodore 64-re **Ultimate II+** cartridge-dzsal, vagy egy **Ultimate 64 / Ultimate 64 Elite II** gépre
- az Ultimate-en ezekre a beállításokra: **REU bekapcsolva, 16 MB** · **Command Interface bekapcsolva** · **az A meghajtó 1581 módban** · **cartridge nincs**
- fejenként egy kontrollerre, lehetőleg kétgombosra, és ha hárman vagy négyen vagytok, egy **Protovision 4 Player Adapterre** (vagy egy vele egyezőre)
- ha van, jól jön egy második SID a `$D420` vagy a `$D500` címen, de nélküle is minden megy

Megvan minden? Akkor nincs más hátra:

1. Töltsd le és csomagold ki. A `.d81` és a `.reu` maradjon együtt, egy mappában.
2. Csatold a `.d81`-et.
3. Írd be, hogy `LOAD"*",8,1`, aztán `RUN`, és már mehet is! Láttad már az intrót? SPACE-szel átugorhatod.

**Nem találja a `.reu` fájlt?** Semmi gond, kézzel is betöltheted: az Ultimate menüjében nyomj ENTER-t a fájlon, válaszd a *Load into REU* pontot, és
indítsd újra a lemezt. A *REU Preload* is jó, 0 eltolással. Ha pedig úgy tűnik, mintha REU sem volna a gépben, nézd meg, nem ül-e egy SID vagy
más eszköz a `$DF00`–`$DFFF` címen, mert az eltakarja.

## Irányítás

Egy tűzgombbal is simán játszhatsz. De ha teheted, próbáld ki **két gombbal**, olyan kontrollerrel, amelyik külön jelúton küldi a kettőt. Összehasonlíthatatlanul jobb
érzés! A REVOLVER egyébként a **WASDPad+**, egy kompetitív kétgombos kontroller első hivatalos fejlesztése.

| | Két gombbal | Egy gombbal |
|---|---|---|
| **Mozgás** | joystickkal, 8 irányba | ugyanúgy, de amíg nyomod a tüzet, nem fordulsz el |
| **Lövés** | FIRE 1 | FIRE |
| **Gurulás** | FIRE 1 + FIRE 2 egyszerre | tartsd nyomva a tüzet, és bökj a joystickkal kétszer gyorsan arra, amerre gurulnál |
| **Speciális lövés** | FIRE 2 | tartsd nyomva a tüzet, és gyorsan húzd hátra, majd told előre a joystickot (ahhoz képest, amerre nézel) |

Hogy mit nyersz a második gombbal? Leginkább időt. Lenyomod a kettőt, és már gurulsz is, míg egy gombbal kétszer kell bökni kb. harmad másodpercen belül. Meg egy
golyót is spórolsz, mert az egygombos mozdulat mindig lövéssel kezdődik. Később egy bombadobást is szeretnénk rátenni.

Az *Extra → Beállítások* alatt mondd meg a játéknak, mi van a kezedben:

| Beállítás | Alapból | Állítsd át, ha… |
|---|---|---|
| *2FIRE P1/P2* | igen | …az 1. és a 2. játékosnak egygombos joystickja van: *nem* |
| *2FIRE P3/P4* | nem | …az adaptered a második gombot is átadja, és kontrolleretek is van hozzá: *igen* |

**Te vagy a 3. vagy a 4. játékos?** Akkor a userportra dugott adapterbe csatlakozol. A megszokott adapterek, vagyis a Protovision-féle és a klónjai, nem kötik be a második
gombot, úgyhogy maradj az egygombos mozdulatoknál, a *2FIRE P3/P4* pedig a „nem”-en. Már tervezünk egy olyan adaptert, amelyik ezt is tudja, és a
játék fel van rá készítve. A régi Kingsoft/Starbyte adapterek sajnos nem jók hozzá, azok másképp vannak bekötve.

A menükben fel-le lépkedsz, balra-jobbra állítasz, FIRE 1-gyel választasz, a ← billentyűvel pedig visszalépsz. Elfelejtetted, melyik gomb mit csinál? Nyomd meg az I-t!

## Így zajlik egy párbaj

Van néhány életed, hat golyód és egy staminacsíkod. Lősz, beugrasz valami mögé, újratöltesz, és ha forró a helyzet, elgurulsz. Csak ne vidd túlzásba a
gurulást: mindegyik a stamina felét viszi el, és kettő után ott állsz lihegve, miközben a többiek szépen célba vesznek.

A fedezékedhez se ragaszkodj nagyon. A hordó, a láda, a kerítés, de még a sírkő is szétesik, ha elég golyót kap. És ha mindenki csak bujkál, amíg le nem jár az idő?
Akkor jön a **hirtelen halál**, és minden túlélőnek egyetlen élete marad. (Túl kegyetlen? Ki is kapcsolhatod.)

Hogy meddig tart az este, azt ti döntitek el: 2–4 játékos, 3, 5, 7 vagy 9 forduló, egyenként 20, 30 vagy 60 másodperc.

### Válassz pisztolyhőst!

- **Marshal Cole**, a törvény embere. Kemény fickó, eggyel több találatot bír ki, mint a többiek. Első párbajhoz jó választás.
- **Scarlett Kane**, a fejvadász. Mire észreveszed, hogy tölt, már megint lő.
- **Black Jack Mason**, a bandita. Ne engedd közel magadhoz! A speciális lövése öt sörétet küld feléd egyszerre.
- **Red Coyote**, a felderítő. Szeretsz gurulni? Neki kétszer olyan gyorsan jön vissza a staminája, mint bárki másnak.

A teljes játékban **Az Árnyékkal** is összefuthatsz, aki ninja, és egyszerre dobál shurikent balra meg jobbra. És ott lesz **Bowie Bill**, aki szerint a
pisztoly másoknak való: ő késsel jön, háromszoros sebzéssel, öt élettel, és nagyon fürgén szedi a lábát.

### Itt fogtok lövöldözni

A **Főtér** békésnek látszik, amíg meg nem hallod a füttyöt. Ha nyílik a sorompó, tűnj el a sínről, mert a vonat ellen semmi sem véd, a gurulás sem! Amíg elzakatol,
felfogja a golyókat, úgyhogy mögötte kifújhatod magad. Utána viszont fuss a ládáért, amit ott hagy: nyolc másodpercig dupla sebzést kapsz tőle. A napszak is
fordulónként változik. Déli hőségben az árnyékban hamarabb összeszeded magad, éjszaka pedig lelőheted a lámpásokat. Ahová leesnek, ott tűz lesz, és egy
életedbe kerül, ha belesétálsz. Átgurulni szabad.

A **Temető** már kísértetiesebb. Ha fehér köd úszik be, bújj bele nyugodtan, ott senki sem talál el. Ha viszont zöld, akkor futás! Az mérges gáz, és másfél
másodpercenként elvisz egy életet. Vigyázz a nyitott sírral is, mert ha beleesel, két másodpercig te vagy a céltábla. A hollót pedig, kérünk, hagyd békén. Ha
rálősz, elrepül, és amíg vissza nem jön, szellemek járnak a nyomodban. Golyóval hiába próbálkozol, csak elgurulni tudsz előlük.

Mindkét helyszínnek három változata van, és a játék minden meccs előtt sorsol egyet. Szóval a hordó, ami múltkor megmentett, lehet, hogy ma már máshol áll.

**És a teljes játékban?** Még öt hely, ahol bajba kerülhetsz:

- **Kanyon:** dinamitos ládák, egy csille, ami elüt, de fedezéknek is jó, meg egy lovaskocsi, ami néha elhagy egy-egy pontot érő aranyrögöt.
- **Határvidék:** miközben a tábortüzet kerülgeted, lovas íjászok vágtatnak be. A tűzön te nem mehetsz át, a golyód igen.
- **Erőd:** középen ott egy gatling. Kell ennél több? Na jó, azért túlmelegszik, lövés közben nem mozdulhatsz mellőle, és ha megkondul a harang, a toronyőr is beszáll.
- **Éjszakai vonat:** tűzpárbaj egy robogó vonat tetején. A kocsik közti résen átgurulhatsz, ha pedig sípszót hallasz, készülj, mert az alagút pereme alatt is gurulni kell.
- **Mississippi:** a patakon át lehet gázolni, csak lassan. Az aligátor ennek kifejezetten örül. A három gyaloghíd biztonságosabb, a fák lombja mögé meg el is bújhatsz.

### Szerencsés napod van? (teljes játék)

Ha bekapcsolod a **képességkártyákat**, a meccs a szalon asztalánál kezdődik. Öt lap fekszik lefordítva, ráteszed az egyikre a zsetonodat, és ami alatta van, az
egész meccsre a tiéd:

- **Korsó sör:** már csak egy életed van? Bírj ki három másodpercet találat nélkül, és kapsz még egyet, fordulónként egyszer. (Hirtelen halálban sajnos nem.)
- **Dupla töltet:** a forduló első találatod két életet visz.
- **Patkó:** nagyjából minden negyedik golyó vagy szúrás egyszerűen lepattan rólad.
- **Acélgolyó:** a tár hatodik golyója átmegy a fedezéken.
- **Lefegyverzés:** a forduló első találatod kiüríti a másik tárát.

## Ha egyedül játszol

Ma este senki sem ér rá? A gép szívesen lő rád helyettük. Az egyjátékos módban választasz egy hőst, és elindulsz fejpénzre vadászni. Minden párbaj egy WANTED-plakáttal és némi
szájkaratéval kezdődik, és minden ellenfél másképp harcol. Ha kikapsz, a kreditedből folytathatod, csak az addig összeszedett vérdíjnak kell búcsút intened.

A demóban az első két párbajt játszhatod végig, egyet a Főtéren, egyet a Temetőben. A teljes játékban innen megy tovább a történet: mind az öt pisztolyhőssel megküzdesz, és
egyik keményebb dió, mint a másik. Utánuk a Mississippi partján **Pancho Sanza** vár, aki dinamitot dobál, közben meg foltozgatja magát. A legvégén pedig, az Erődben, maga **El
Diablo**: nyolc élet, géppisztoly és tízezer dollár a fejére. Ha őt is legyőzöd, megtudod, mi lett a hősödből.

### Bemelegítésnek ott a céllövölde

Az Extra menüben találod. 45 másodpercig ugrálnak elő a banditák, te meg arra tolod a joystickot, amerre kibukkannak, és lősz. Egy találat $100, ha gyors vagy, $150, és minden
ötödik egymás utáni találatért még $500 üti a markodat. A civilekre azért vigyázz: ha egyet lelősz, $500-ba kerül neked!

Ketten még jobb, mert ugyanazokra a célpontokra vadásztok, és csak a gyorsabb kap pénzt. Figyeljétek a forgó csillagot is! Egyszer villan fel, alig egy másodpercre, és $1000-t ér.

## Miért kell hozzá REU?

Mert az egész ezzel kezdődött. A mai C64-ek, például az Ultimate II+ és az Ultimate 64, olyasmiket tudnak, amikről annak idején csak álmodtunk, mégis alig van program, ami
kihasználja őket. Szerettük volna, hogy végre legyen egy ilyen játék. A REU-t ezért nem utólag tettük hozzá: a REVOLVER az első pillanattól kezdve köré épült.

És mit kapsz tőle? Gondolj bele: a C64-ben 64 KB memória van, a teljes játék adatai meg nagyjából **3 MB**-ot tesznek ki. Ez mind ott ül a REU-ban, és a DMA-áramköre
órajelenként kb. **egy bájtot** ad át a C64-nek, sokkal gyorsabban, mint ahogy a processzor másolni tudná. Olyan, mintha egy óriási cartridge lenne a gépben, amin mindig minden
kéznél van. Hogy ebből mit veszel észre? (A számok a teljes játékéi, de a demóban is ugyanaz a motor dolgozik.)

- **Nem kell a lemezre várnod.** Ha egyszer elindult a játék, a pályák, a menük, a történet képei és a zenék azonnal ott vannak.
- **Szépen mozog mindenki.** Minden hősnek 80 animációs fázisa van, Bowie Billnek és a főellenségeknek még több. Ennyi sosem férne el a C64 saját memóriájában.
- **A pályák sem mindig ugyanolyanok.** Összesen 21 teljes bitmap kép van a játékban, helyszínenként három.
- **A zenének is bőven jut hely.** Kb. 570 KB, több mint nyolcszor annyi, mint a C64 egész memóriája! Lépésenként csordogál a REU-ból a SID-be, így a processzornak alig van vele dolga.
- **Nagy dolgok is megmozdulhatnak.** Mint a Főtéren a hosszú gőzvonat, forgó kerekekkel, vagy a teljes játékban az éjszakai táj, ami több rétegben suhan el a vonat mellett.
- **Szépen pislákolnak a fények.** A lámpafény előre elkészül, a játéknak csak be kell másolnia, így a párbaj sem lassul be tőle.
- **Minden pályának lehetnek saját trükkjei.** Mindegyik hozza a maga programrészét, ami csak akkor kerül be, amikor ott játszotok.
- **Az intró is villanthat egy kicsit.** Figyeld, ahogy a kamera ráközelít a seriff szemére: 48 lépésben teszi!

És mindez a jó öreg 1 MHz-en megy, semmilyen turbót nem kell bekapcsolnod.

## Zene

Hangosítsd fel! A menü, a céllövölde és a demó két helyszínének zenéjét Heinrich „MIKROBY” Róbert írta. Az intró zenéje és a *Frontier Riders*, ami a párbaj előtti
szócsaták alatt szól, Stinger munkája, ahogy a teljes játékban az éjszakai vonat zenéje, az *Iron Rails*, és a Mississippié, a *Bayou Showdown* is.

Egy SID-en is szépen szól minden. Ha kettő van a gépedben, a pályákon az egyik csak a zenével foglalkozik, a másikon meg dörögnek a pisztolyok. Ezt az *Extra → Beállítások* alatt
választhatod ki, és ha már szólt a szomszéd, a zenét ott ki is kapcsolhatod.

## Mi jön még?

A teljes játékkal várhatóan **2027 első negyedévében** készülünk el, a premier az **itch.io**-n lesz. Készül egy fizikai kiadás is, pár extrával a rajongóknak.

Addig is jó szórakozást a demóhoz, és meséld el, hogy tetszett! Itt elérsz minket: [www.retroid.hu](https://www.retroid.hu), info@retroid.hu.

## Kik csinálták?

- **Ötlet, programozás, eszközök:** Stinger (Retroid)
- **Grafika:** CoPass
- **Zene:** Heinrich „MIKROBY” Róbert és Stinger
- **Tesztelők:** Norbert Krisztián Megott, Péter Krajnyák, Tibor Puskás
- **Köszönet:** keviny, kumite, igyenes, Ko-Ko, Róbert Tihanyi, RetroStation

És persze köszönjük a *Bang!* kártyajátéknak az ihletet!
