# CLAUDE.md — Kinguin's Försvar

Projektkontext för Claude Code. Filen ersätter handoff-filerna `kinguin-forsvar-kontext-1…5`.
Senast uppdaterad: 2026-12-12 (nytt svärd för Kinguin, ny ikon, attackanimationer, Q/E dolt på mobil).

---

## 0. Arbetsregler i Claude Code (gäller alltid, går före allt annat)

- **Svara på svenska, kort och i klartext.** Användaren är inte utvecklare.
- **Ändra bara i det spel användaren nämner.** Rör inte de andra spelens repon.
- **Lägg ändringar direkt på `main` och pusha**, så att spelet uppdateras på webbplatsen utan att användaren behöver gå in på GitHub.
  - **Testa innan du pushar** (syntaxkontroll + Playwright-test, se avsnitt 4).
  - **Vid stora eller osäkra ändringar: fråga först.**
- **Uppdatera CLAUDE.md vid varje uppladdning, i samma commit:** ändringslogg (avsnitt 8), kända buggar (5), påbörjat (6) och idéer (7). Användaren jobbar sporadiskt, ofta en prompt i taget från mobilen, och säger inte till när ett pass är slut. Filen ska därför alltid vara aktuell efter varje push.
- **Användarens tre spel (ett repo per spel):**

  | Spel | Repo | Webbadress |
  |---|---|---|
  | Jaktmarken | `murwel1337/Jaktmarken` | https://murwel1337.github.io/Jaktmarken/ |
  | Kinguin's Försvar | `murwel1337/murwel1337.github.io` | https://murwel1337.github.io/ |
  | Guld & Potatis | `murwel1337/Guld` | https://murwel1337.github.io/Guld/ |

- **Kinguins Android-app är kopplad till sajtens rot.** Kinguin får därför **aldrig** flyttas till en undermapp (då slutar `assetlinks.json` och appen att fungera).
- **Alla spelen delar localStorage** (samma domän `murwel1337.github.io`). Varje spel måste ha egna prefix på sina nycklar. Kinguin använder `kf_`; nya nycklar i Kinguin ska också börja med `kf_`.

---

**Om användaren och arbetssättet**
- Användaren skriver på svenska och vill ha **korta svar** för att spara usage.
- Instruktioner för saker användaren själv måste göra (t.ex. i Play Console) ska vara **tydliga steg-för-steg-listor som säger exakt var man klickar**. Ta några steg i taget.
- Användaren behöver inte ladda upp filer till GitHub. Claude Code committar och pushar själv till `main` (se avsnitt 0).
- In-game-changelogen (`const CHANGELOG`) uppdateras **bara när användaren uttryckligen ber om det**. (Ändringsloggen i den här filen, avsnitt 8, uppdateras däremot vid varje push.)

---

## 1. Vad spelet är och hur det spelas

**Kort beskrivning**
- Tower-defense-liknande actionspel i HTML5, i **en enda fristående fil** (`index.html`, ~13 590 rader, ~0,67 MB). Alla texter är på svenska.
- Spelaren väljer en hjälte och försvarar en **portal** (`PORTAL`, x 1600 y 560) mot vågor av grisar. Grisarna vandrar längs två vägar:
  - `pathA` börjar vid Svinstian/grinden uppe (`pigGates`).
  - `pathB` börjar vid hålet längst till vänster (`pigBurrowPos`).
- **Förlust:** när 20 grisar har tagit sig in (`leaked >= 20` → `endGame()`). Ett Bossvin räknas som 10 (`leakValue`).
- **Poäng:** överlevd tid (`gameTime` i sekunder). Den sparas på topplistan.
- Världen är 1700×1050 (`world`). Kameran följer hjälten (`camera`, `updateCamera()`), och en minimap finns uppe till höger (`drawMinimap`).

**Hjältar** (`heroTypeDefs`; passiver i `heroPassiveInfo`)

| id | Namn | Passiv | Förmågor 1–4 (4 = ultimate) |
|---|---|---|---|
| `kinguin` | Kinguin (🐧👑) | Nära & Plundring: tar 20 % mindre skada; i närstrid +20 % skada och AOE | Zombie Penguins!, Läkande vård, Plundring (passiv), Penguinbear |
| `bagas` | Bågas (🏹) | Prickskytt: 10 % crit +1 %/hjältenivå | Studsande pilar (passiv), Dubbelgångare, Barrikad (placeras, max 3 laddningar), Bågas Skräck |
| `magiker` | Ont i Mage (🧙, kallas "magiker") | Manavrede: passiv skadeaura baserad på mana | Giftpöl, Eldförbannelse, Eldboll, Återkallelse |
| `stoney` | Stoney (🗿) | Stenvakt: stensoldat för varje 50:e skada man tar (färre men starkare vid hög max-HP) | Blodig sköld (passiv), Gruskraft, Härdad hud (toggle), Stenskal |
| `blood` | Bobby Blodsättling (🩸, kallas "blood") | Blodtörst: cleave-chans som ger blodorbar; var 10:e orb ger permanent bonus | Blodrusning, Berserk, Bloodlure, Demonform |

Manakostnader står i `abilityManaCostByType`.

**Spelflöde**
1. **Startskärm** (`#startOverlay`). Överst finns knappen **🎓 Tutorial — ny här?** (`startTutorial()`). Därefter väljer man hjälte (`pickHero`) och sedan Solo (`chooseSolo`) eller Multiplayer (lobby).
2. Från startskärmen nås även 📖 Databas, 🏆 Topplista och 📋 Changelog.
3. `startGame()` startar spelet. Ingen fråga om "första gången" visas längre.
4. **Under spelet:**
   - Grisar spawnar hela tiden.
   - Hjälten attackerar automatiskt fiender inom räckvidd.
   - Döda grisar ger guld och XP, ibland drops (bonusar) och ibland kistor.
   - Level-up: **jämna nivåer** ger ny eller uppgraderad förmåga, **udda nivåer** ger en perk.
   - Guld spenderas i **Butiken** (statistik, Svintorn) och **Föremålsbutiken** (föremål och drycker) mitt på banan, samt i **Svintorns** egen butik.
   - Svårigheten ökar med tiden, och specialfiender kommer enligt schema.
5. Man kan ge upp med 🏳️ Ge upp (`confirmGiveUp`). När spelet tar slut körs `endGame()`, man kan spara sitt resultat (`submitHighscore`) och topplistan visas.

**Fiender** (`BESTIARY`; schema i `update()`)
- **Svin:** vanlig gris.
- **Skyttesvin:** var 5:e spawn. Skjuter på avstånd och gör halv skada.
- **Bossvin:** var 100:e spawn. HP ×9, skada ×2,6, guld ×7, XP ×6, `leakValue` 10.
- **Golem:** våg om 5 var 120:e sekund från 2:00 (`spawnGolemWave`). Tar 50 % mindre magisk skada; 5x liv, 1,8x skada.
- **Dampsvin:** våg om 10 var 180:e sekund från 3:00 (`spawnDampsvinWave`).
- **Fläskragnar:** en gång vid 8:00 (`spawnFlaskragnar`). Tappar alltid en kista.
- **Shaman:** våg om 2 från 10:00, därefter var 120:e sekund (`spawnShamanWave`). Helar andra fiender (5 % max-HP/s inom 140), tar dubbel magisk skada, kallar in fåglar. Under Sinneskontroll helar den dina minions.
- **Spiderpig:** från 15:00, därefter var 120:e sekund (`spawnSpiderpig`).
- **Fågel:** `spawnBird`.
- Specialfiender rör sig fritt via `x`/`y`. Övriga grisar följer en väg.

**Svårighetsskalning**
- `scaleMinutes()` = `gameTime/60`. I tutorialen är värdet låst till 1, och i Arena följer det rundan.
- `lateGameMult()` ökar exponentiellt efter 5 minuter och extra efter 10 minuter.
- `earlyGameDmgBoost()` ger extra skada under de första 2 minuterna.
- `pigHpMult()`/`pigDmgMult()` ger ×1,2 i duo.
- Vanlig gris: HP `(26 + min·25)·mult` och skada `(3 + min·1,6)·mult`.
- Spawnintervall: `SPAWN_INTERVAL` 1,7 s minus `gameTime/260`, minst 0,55 s.
- Banners skapas av `checkDifficultyAnnouncements()` och `showBanner()`.

**Styrning på dator** (keydown-lyssnaren runt `window.addEventListener('keydown'`)
- **Gå:** W A S D eller piltangenterna.
- **Förmågor:** 1–4 (`useAbilityLocal(n)`). Placeringsförmågor kräver ett klick på kartan (`isPlacementAbility`, `handlePlacementClick`).
- **Snabbfack (drycker):** Q och E (`clickUsableSlot(0/1)`). Etiketterna Q/E (`.usable-key-hint`) döljs på pekskärm.
- **Butiker:** R = Butiken, F = Föremålsbutiken, T = Svintorns butik (`toggleShopKey`). Fungerar när man står i butikens ingång, eller överallt med perken Online shopping. Esc stänger butiken.
- **Mellanslag:** paus. Stänger även databasen om den är öppen.
- **G:** växlar spelhastighet 1x/2x (`toggleGameSpeed`, `gameSpeedMult`).
- **Knappar uppe till höger:**
  - ⏸️ (`#pauseBtn`), 1x/2x (`#speedBtn`).
  - Grafik Låg/Medel/Hög (`#gfxBtn`, `cycleGfxLevel`, `GFX_PRESETS`).
  - UI/Exp UI (`#uiModeBtn`, `toggleUiMode`; bara dator. Exp UI visar inga nybörjartips).
  - Zoom − och + (`adjustZoom`, `manualZoom` 0,6–1,8).
- På dator visas ett fullskärmstips och efter 30 s ett tangentbordstips (`showFullscreenTip`, `showKeyboardTip`).

**Styrning på mobil**
- Dra med fingret var som helst på banan. En virtuell joystick dyker upp (`joystick`, `showJoy`, `computeMoveVector`).
- Tryck på förmågeknapparna (`#ab1`–`#ab4`) och på snabbfacket.
- Långtryck på ett föremål öppnar en meny för att sälja eller släppa det (`showItemContextMenu`).
- På låga skärmar är autozoom 1,2 (`zoomFactor`). På touch tvingas `uiMode` till `'normal'`.
- Hint längst ner: "Dra med fingret…" (`#mobileHint`). Döljs när spelaren har dragit joysticken första gången.
- På pekskärm (liggande, låg skärm) döljs sifferetiketten 1–4 på förmågeknapparna, och 🏳️ Ge upp ligger strax under XP-baren (top 44px) i stället för över toppraden.
- På låga skärmar (`max-height: 500px`) har modalerna (level-up, butiker, kista, start, databas, changelog, slutskärm) mindre marginaler, mindre rubrik och `max-height: calc(100dvh - 12px)`. Pausmenyn är oförändrad.
- Textfält har 16px text på pekskärm (annars zoomar iOS). `overscroll-behavior: none` på html/body och ingen textmarkering i `#wrap`.
- Som app körs spelet i liggande läge och fullskärm.
- **Helskärm:** på pekskärm begär ett tryck på en knapp på startskärmen helskärm (`requestMobileFullscreen`, `isFullscreenNow`), så att statusfältet (svart rand överst) försvinner i webbläsare/hemskärmsgenväg. Görs inte om man redan är i `display-mode: fullscreen` (appen/installerad PWA). Fungerar inte på iPhone (saknar stöd).
- **Kamerahål/notch:** `viewport-fit=cover` i viewport-meta. Spelplanen fyller hela skärmen; HUD-element flyttas in med marginaler från CSS-variablerna `--sat/--sar/--sab/--sal` (= `env(safe-area-inset-*)`). Topbaren och overlays använder genomskinliga kanter (`border`) så att bakgrunden täcker hela ytan. Nya HUD-element vid skärmkanten ska också få dessa marginaler.

---

## 2. Teknik

**Filer i repot** `murwel1337/murwel1337.github.io` (public, branch `main`, root)
- `index.html`: hela spelet. HTML, CSS i `<style>` och allt JS inline.
- `manifest.json`: PWA-manifest.
  - name "Kinguin's Försvar", short_name "Kinguin", lang sv.
  - description "Försvara portalen mot grisarna med din hjälte — solo eller tillsammans med en vän."
  - start_url/scope "./", display fullscreen, orientation landscape, bakgrund och tema #0a0c12, categories ["games"].
  - ikoner: any 192/512 + maskable 512.
- `sw.js`: service worker.
  - Cache `kf-v1`, network-first (`cache:'no-cache'`), bara same-origin GET, offline-fallback.
  - Om caching-strategin ändras: bumpa cache-namnet.
  - Kommentaren i filen nämner fortfarande Netlify. Den är inaktuell men ofarlig.
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`: ligger **i rotmappen**, inga undermappar. Nya från 2026-12-12 (Kinguin med riktigt svärd, konturer). Ritades med canvas i Playwright (samma `drawKinguinSword` som i spelet); maskable har innehållet i 80 %-zonen. Användaren laddade tidigare upp via mobilens webbläsare, som inte kan ladda upp mappar.
- `.nojekyll`: tom fil som krävs för att `.well-known` ska publiceras.
- `.well-known/assetlinks.json`: Digital Asset Links för Android-appen (se nedan).

**Kodens uppbyggnad**
- **Ingen byggprocess.** Två `<script>`-taggar: Supabase-CDN (jsDelivr, ger `window.supabase`) och ett stort inline-script med allt.
- Rendering med Canvas 2D (`canvas#game`, `ctx`):
  - Basstorlek 940×580 (`BASE_CANVAS_W/H`), max 1700×1050 (`MAX_RENDER_W/H`), `effectiveZoom()`.
  - Den statiska världen (väg, gräs, dekor) bakas i `worldLayer` (`buildWorldLayer`/`getWorldLayer`).
  - Grissprites cachas (`pigSpriteCache`, `getPigSprite`).
- Huvudloop: `loop()` → `update(dt)` (bara host eller solo) → `draw()`. I slutet av varje frame körs bl.a. `updatePauseInfoOverlay()` och `updateTutorial(dt)`.
- `localStorage`-nycklar (prefix `kf_`, eftersom localStorage delas med användarens andra spel på samma domän):
  - `kf_gfx` (grafiknivå), `kf_ui_mode` (UI/Exp UI), `kf_zoom` (zoom).
  - `kf_passive_open` (passiv-rutan expanderad eller inte).
  - All åtkomst ligger i try/catch.

**Externa tjänster**
- **Supabase** (`SUPABASE_URL` `https://ihordfvmtouxfsmmboca.supabase.co`, `SUPABASE_KEY` = publishable key, `supabaseClient`):
  - Tabellen `highscores`: name, hero_type, level, survived_seconds, gold, is_duo, guest_hero_type, perks, guest_perks, damage_stats, mitigation_stats, guest_damage_stats, guest_mitigation_stats, ability_levels, guest_ability_levels, inventory, guest_inventory.
  - Tabellen `playtest_log`: name, hero_type, survived_seconds, is_duo. Varje sparförsök loggas.
  - Realtime används bara för lobby (Presence på `kg-lobby`, `LOBBY_CHANNEL_NAME`) och för WebRTC-signalering (SDP/ICE).
- **Multiplayer:** WebRTC DataChannels P2P (`pc`, `dataChannel`, `fastChannel`). Endast publik STUN (`ICE_SERVERS`: `stun.l.google.com:19302` och `stun1.l.google.com:19302`), ingen TURN. Detaljer i avsnitt 3.

**Publicering**
- **GitHub Pages:** https://murwel1337.github.io. Spelet publiceras när `main` ändras; Actions-jobbet "pages build and deployment" tar några minuter.
  - Tidigare laddade användaren upp en ny `index.html` via GitHub-webben (Add file → Upload files) i mobilen.
  - Från december 2026 sker utvecklingen i Claude Code, som committar och pushar direkt till `main` (se avsnitt 0).
  - `CLAUDE.md` ligger i roten och publiceras därför också på sajten. Den innehåller inget hemligt (se avsnitt 4), men lägg aldrig hemligheter i den.
- **itch.io:** spelet delas även där. itch.io tillåter obegränsat antal uppladdningar per dag.
- **Netlify** användes tidigare men är **ersatt** av GitHub, eftersom Netlifys gratis-krediter inte räckte.
- **Android-app (Google Play):** TWA byggd i PWABuilder.
  - Package ID **`io.github.murwel1337.kinguin`**. Det är permanent och kan aldrig ändras.
  - Ändringar i `index.html` slår igenom direkt i appen, utan ny app-version. **Undantag:** ändringar av appnamn, ikon eller manifest kräver en ny build i PWABuilder med samma signeringsnyckel och högre versionsnummer.
  - Användaren har sparat PWABuilder-zippen: `.aab`, `signing.keystore`, `signing-key-info.txt`. Signeringsnyckeln (uppladdningsnyckeln) får aldrig försvinna eller delas.
  - Play App Signing: Google signerar appen. Därför innehåller `assetlinks.json` **två** SHA-256:
    - Egen uppladdningsnyckel: `37:31:8D:50:EB:4C:7D:32:92:14:50:1D:26:5D:36:CB:3B:B4:46:7C:60:D7:CF:1F:77:44:CF:7E:4E:64:51:35`
    - Googles appsigneringsnyckel: `ED:B8:19:1D:9E:03:ED:E8:CC:C6:58:90:CB:9D:4C:C0:F0:61:46:91:98:7E:7F:A7:C1:5E:72:E7:A3:58:FB:B0`
    - Saknas någon av dem visar appen ett adressfält högst upp.
  - Status för lanseringen står i avsnitt 6.

---

## 3. Viktiga system och hur de hänger ihop

### Global state och konventioner
- **Global mutable state** i toppnivå-variabler. Inga klasser eller moduler. Exempel: `pigs`, `hero`, `heroF`, `soldiers`, `slimes`, `zombiePenguins`, `clones`, `perkTwins`, `floaters`, `particles`, `teleportFlashes`, `wards`, `pigProjectiles`, `heroArrows`/`fireballs`/`bagasVolley`/`stoneyRocks`, `mines`, `pools`, `bloodPools`, `bloodOrbs`/`flyingBloodOrbs`, `barricades`, `meteors`, `chests`, `drops`, `mapItemDrops`, `svintorn`, `gameTime`, `leaked`, `paused`, `gameOver`, `gameStarted`.
- **Grisar** är objekt i `pigs` med stabilt `id` (`pigIdSeq`). Positionen beräknas från `path` och `dist` via `pigPos(pig)`. Specialfiender (fåglar, mind-controlled, Fläskragnar, Shaman, Spiderpig) rör sig fritt via `x`/`y`.
  - Hjälpfunktioner för vägarna: `posAtDistance`, `nearestDistOnPath`, `distToPath`, `pathLength`.
  - `LEN_A`/`LEN_B`, `TRAVEL_TIME` 165 s, `PIG_SPEED`.
- **Allierade minions** (`soldiers`, `slimes`, `zombiePenguins`, `clones`, `perkTwins`) har stabilt `id` via `minionIdSeq`. **Varje ny minion-`push` ska få `id: ++minionIdSeq`**, annars hackar de för gästen.
- **Hjältar** är stora objekt. `hero` är den lokala spelarens hjälte. `heroF` är vännens hjälte: hos hosten är det alltid gästens. Båda skapas med `newHero(x, y, name, heroType)`. `activeHeroes()` ger båda.
  - Viktiga fält: `heroType`, `level`, `xp`, `xpToNext`, `pendingLevelUps`, `abilityLevels{1..4}`, `cooldowns`, `perks{}`, `perkRerollsTotal`, `shopPurchases{}`, `inventory` (6 platser + Packåsna), `usableInventory` (2 platser), `gold`, `mana`/`maxMana`, `health`/`maxHealth`, `attack`, `atkCooldown`, `moveSpeed`, `bloodOrbPickupCount`.
  - `heroSnap(h)` serialiserar nätverksfälten. **Nya hero-fält som behöver synkas måste läggas till där.**

### Strid och skada
- Skada mot grisar går via `damagePig(...)`.
- Statistik: `damageStatsHost/Guest` och `mitigationStatsHost/Guest` (`trackMitigation`). Visas efter spelet (`renderDamageStats`) och sparas på topplistan.
- En hjälte tar skada på **fyra olika ställen** i koden. Kontrollera alla vid ändringar.
- Skadereduktion: `currentDamageReductionPct`, `perkDmgTakenMult`, `wardDmgReductionMult`, `deadManWalkingReduction`, `zombiePenguinDmgReductionMult`, `applyGreedDamageRedirect`.
- Förmågor: `useAbilityLocal(n)` → `useAbility(...)`, som anropar en funktion per hjälte:
  - `useAbilityKinguin`, `useAbilityBagas`, `useAbilityMagiker`, `useAbilityStoney`, `useAbilityBlood`.
  - Specialfunktioner: `castFireball`, `castBagasSkrack`, `placeBagasBarricade`, `castStoneyGruskraft`, `triggerHardenedSkin`, `castBloodrush`, `castBloodlure`, `triggerBloodRage`, `applyBloodOrbEffect`.
  - Siffror och skalning: `kinguinAbilityStats`, `bagasAbilityStats`, `magikerAbilityStats`, `stoneyAbilityStats`, `bloodAbilityStats` (`abilityStatsFnByType`) och `abilityStatLine`.
  - Mana: `abilityManaCostByType`, `showManaWarning`. Cooldown: `cooldownMax`.
- **Attackanimationer (bara visuellt):** vid varje grundattack sätts `h.swingT = 0.22` och `h.atkAng` (vinkel mot målet). Står hjälten still i sidled vänds den mot målet. `heroAtkT(h)` ger framsteg 0→1 och `heroAimLocal(h, lim)` siktvinkeln i hjältens spegelvända ram (mål bakom speglas framåt). `atkAng` och `clawToggle` finns i `heroSnap`.
  - Kinguin: riktigt svärd (`drawKinguinSword(L, icy)`, isblått under Penguinbear) i fenans spets, hugg i båge med spår (`kinguinSwordPose`).
  - Bågas: bågen siktar mot målet, strängen vibrerar efter skottet och en ny pil läggs an. Pilen skjuts från bågen.
  - Ont i Mage: staven i främre handen lutas fram, kristallen blixtrar. Klotet skjuts från stavens topp.
  - Stoney: rak stöt mot målet med dammpuff. Bobby: båda armarna slår framåt (förut slog bakre armen bakåt).
- Minions: `spawnZombiePenguin`, `spawnSlime`, `spawnFireGolem`, `spawnStoneSoldier` (`stoneySpawnThreshold`, `stoneySoldierTierMult`), `spawnSkeleton` (Mörk bok), `spawnPerkTwin` (Tvilling). Bågas dubbelgångare ligger i `clones`. Separation: `applyFriendlySeparation`, `minionSeparationVector`.

### Nivåer och XP
- `gainXp(amount)`: i duo multipliceras XP med 0,65. Varje nivå ger +14 max-HP, +2 attack, +0,2 HP-regen och +5 max-mana.
- Formler: `xpRequiredForLevel(level)`. Förmåga max nivå = `maxAbilityLevelFor` (floor(level/4)+1). Ultimate (förmåga 4) max = `maxUltimateLevelFor` (floor(level/10)), alltså tillgänglig från nivå 10.
- Kedjan: `processLevelUpQueue` → `showLevelUpModal` → `chooseLevelUp` → `applyLevelUpChoice`. Valen är låsta i `LEVELUP_LOCK_MS` (520 ms) för att förhindra felklick.
- Jämna nivåer ger förmåga och udda nivåer perk.
- Perk-omslag: max 3 per spel och 1 per nivå (`perkRerollAvailable`, `renderPerkRerollBtn`).
- I multiplayer används `waitingForTeammateChoice` och `#waitingTeammateOverlay`.

### Perks (`perkOrder`, `perkDefs`, `perkLevel(h,id)`)
- Manahungrig, Minimalist, Tvilling, Matkoma, Domedagen, Paradiset, Jag vill slåss, Hårdhudad, Hulkgener, Dynamit Harry, Sinneskontroll, Livrem, Snabba cash, Packåsna, Kattliv, Kall som is, Stridstorn, Magnet, Online shopping, Interesting!, Plaskdamm.
- Hjälpfunktioner: `perkMoveSpeedMult`, `perkHpRegenBonus`, `perkDmgTakenMult`, `perkGoldMult`, `perkHardySkinMult`, `perkMagnetBonus`, `perkAttackBonus`, `perkTwinPct`, `perkManahungrigMult`, `perkKattlivPct`, `perkInventorySize`, `triggerSnabbaCash`.
- **Paradiset** och **Domedagen** kan bara väljas **en gång per spel totalt**, oavsett vilken spelare (`paradisetActive`, `doomsdayActive` + filter i perk-erbjudandet). Relaterat: `drawParadiset`, `PARADISET_POS`, `spawnMeteor`, `meteors`, `doomsdayTimer`, `allRoadsToRome`.

### Ekonomi och butiker
- Guld delas ut via `awardGold(h, v)` och skalas med `perkGoldMult`.
- **Butiken** (`shopZone` x 700 y 130): `shopItems`, `shopCost`, `shopDoublingAmount`, `shopBuyFor`, `renderShop`, `openShop`/`openShopUI`/`closeShop`.
  - Varor: Skarpare vapen, Attackfart, Tung rustning, Manakristall, Manareg, Tidsamulett (bas 40–80 g, ×1,5 per köp). Längst ner kan man bygga **Svintorn** för 200 g (`renderSvintornShopRow`, `buildSvintorn`).
- **Föremålsbutiken** (`itemShopZone` x 1050 y 130): `inventoryItemDefs`, `buyInventoryItemFor`, `renderItemShop`, `openItemShop`/`closeItemShop`, `renderItemShopUpgrades`.
- Butikerna öppnas när man går in i ingångsrutan (`inShopEntry`, `SHOP_ENTRY_*`) eller med R/F. Med perken Online shopping går det på distans (`openShopRemote`, `openItemShopRemote`, `openSvintornShopRemote`, `updateOnlineShopBtns`). I solo pausar spelet medan en butik är öppen.
- Drops: döda grisar kan tappa bonusar (`drops`, `lootBonusPool`: attack, max-HP, max-mana, fart, HP-regen, mana-regen, guld) som plockas upp på kartan.

### Föremål, inventory, rarity och kistor
- **Drycker** (snabbfack Q/E, `usableInventory`): Hälsodryck, Manadryck. Används med `useUsableSlotItem`/`clickUsableSlot`. UI-element: `invSlotUse0/1`.
- **Utrustning** (`inventory`, UI `invSlot0`–`invSlot6`): Heart of Love, Heart of Gold, Thorns, War Drums, Bad Vibes, Svinsköld, Paraply, Healing Ward.
- **Bara från kistor** (`chestItemPool` = `dropOnlyItemIds`): Svärd, Lyckosten, Stinky Pinky, Dead Man Walking, Divine Reaper, Mörk bok av kunduppgifter, Chill Pill.
- Föremål i nivåer: `leveledItemCost`, `leveledItemMult`, `itemLevelOf`, `leveledItemDisplayValue`, `warDrumsPct`, `itemSvinskoldFlat`, `itemParaplyBlockChance`.
- **Rarity** (`RARITIES`): common, uncommon, rare och epic, med färgkodning.
  - `rollRarity`, `rarityChances`, `rarityDef`, `itemRarityValue`.
  - Uppgradering kostar `RARITY_UPGRADE_COST` 1 000 / 5 000 / 10 000 g (`upgradeInventoryRarity`, `applyRarityUpgrade`).
- Hantering: sälj (`itemSellPrice`, `sellInventoryItem`), släpp på kartan (`dropInventoryItemToMap` → `mapItemDrops`, som kan plockas upp igen), dra mellan platser (`draggedInvSlot`), info-tooltip (`showItemInfo`).
- **Kistor** (`chests`, `spawnChest`, `drawChest`):
  - Kistan öppnas när man går fram till den (`openChest`, `triggerChestEvent`, `renderChest`). Man väljer ett av tre föremål (`rollChestChoices`, `chestTakeItem`) eller säljer direkt (`chestSellItem`).
  - Dropchans med pity (`lastChestDropTime`): ×2 efter 120 s utan kista, ×4 efter 180 s. Minst 60 s mellan kistor, utom från boss. Fläskragnar tappar alltid en kista.
  - Valen är låsta en kort stund (`armChestChoices`).

### Svintorn (fristående försvarstorn)
- Position `SVINTORN_POS` (x 612 y 348). Objektet heter `svintorn`. Funktioner: `updateSvintorn`, `svintornAttack`, `drawSvintorn`. Det byggs i Butiken för 200 g.
- Egen butik via den gula rutan bredvid tornet (`svintornEntryRect`, `inSvintornEntry`, T-tangenten): `openSvintornShop`, `renderSvintornShop`, `closeSvintornShop`.
  - Uppgraderingar: On point (`svintornBuyOnPoint`), BOOM och BOOM-radie, BBQ (brand, `applySvintornBurn`), Svinkallt (slow, `applySvintornSlow`), Sluta vara seg (snabbare), ny item-slot.
  - Föremål kan flyttas mellan hjälte och torn (`svintornMoveToTower`/`svintornMoveToHero`, `updateSvintornItems`).
  - Rarity och nivåer: `svintornUpgradeRarity`, `applySvintornRarityUpgrade`, `applySvintornUpgradeLeveled(h, slotIdx)`.
- **Multiplayer:** host-auktoritativt. Gästen skickar `svintornBuild` och köp- eller uppgraderingsförfrågningar. Hosten svarar `svintornUpdate {svintorn, gold, inventory}`, och `svintornPrompt` öppnar butiken hos gästen.

### Paus, modaler och HUD
- **Paus:** `togglePauseManual`, `paused`, `updatePauseBtn`.
  - Pausmenyn (`#pauseInfoOverlay`, `updatePauseInfoOverlay`) visar förmågorna i detalj, 📜 mina perks (`togglePauseMyPerks`) och 📖 Databasen.
  - Ge upp: `giveUpConfirmOpen`, `acceptGiveUp`.
- `updateUI()` är huvuduppdateringen av HUD: liv, mana, guld, XP, statistikpanel, förmågepanel (`applyAbilityPanelLabels`, `toggleAbDetail`, `abInfoExpanded`), inventory (`updateInvRowPosition`) och passiv-rutan.
- **Passiv-rutan** (`#passiveInfoBox`, uppe till vänster):
  - Visar som standard **en kompakt rad**: ikon, namn och ett aktuellt värde (`#passiveShort`), plus pil ▸/▾.
  - Tryck för att visa eller dölja hela beskrivningen (`#passiveDesc`): `togglePassiveInfo()`, `applyPassiveExpanded()`, `passiveExpanded`. Valet sparas i `kf_passive_open`.
  - Kortvärden: Kinguin "−20% skada tagen", Bågas "N% crit", Ont i Mage "X.X dps", Stoney "soldat / N HP", Bobby "🩸 N orbar".
  - Uppdateras med `setTextIfChanged(id, txt)`, som bara rör DOM:en vid ändring.
- Övrigt i HUD: banners (`showBanner`), FPS-räknare (`tickFpsCounter`), fiendetips första gången en specialfiende dyker upp (`showEnemyTip`, `showGolemTip` m.fl., länkar till databasen via `openDatabaseToEntry`).

### Databas, bestiarium och changelog
- `openDatabase`, `showDbTab`. Flikar: hjältar (`renderHeroDatabase`, `heroDbSummary`), föremål (`renderItemDatabase`), perks (`renderPerkDatabase`), fiender (`renderBestiary`, `BESTIARY`, animerad förhandsvisning i åldersstadier 1–5 via `bestiaryStageOverride`) och bossar (`renderBossDatabase`).
- Changelog: `const CHANGELOG` (senaste post **9 september 2026**), `openChangelog`, `renderChangelogList`, `showChangelogDetail`.

### Highscore och topplista
- `endGame()` visar slutskärmen. `submitHighscore()` gör följande:
  1. Loggar alltid försöket i `playtest_log` (fire-and-forget).
  2. **Solo:** varje namn och hjälte har ett personligt rekord. Rekordet skrivs bara över om det slås; annars visas "Slog inte ditt personliga rekord…".
  3. **Duo:** varje spel blir en ny rad.
  4. Faller tillbaka till färre kolumner om nyare kolumner saknas i databasen.
- `loadLeaderboard(targetListId)` (`'leaderboardListStart'` för startskärmen, standard är slutskärmen) hämtar:
  - `fetchHeroBoard` (topp 10 per hjälte i solo, `leaderboardHeroTypes`)
  - `fetchDuoBoard` (limit 6)
  - `fetchOverallTop3` (hämtas nu alltid, även på slutskärmen)
  - `fetchHonorableMentions(heroBoardResults)` ("Mest spelade namn", topp 6, utesluter namnet "creator").
  - Datan sparas i `lastLeaderboardData`, `lastDuoData`, `lastTop3Data` och `lastHonorableData`.
- **Dator (bredare än 800 px och högre än 500 px):**
  - Startskärmen: pallen med Topp 3 (`renderPodium`, `renderHeroAvatar`, utan HP-bar) med "Duo" och "Mest spelade namn" på var sin sida (`#duoColStart`, `#honorableColStart`, max 6 rader var).
  - Under pallen visas en kolumn per hjälte (`#leaderboardListStart`).
  - Inga scroll-boxar och ingen horisontell scroll.
  - Slutskärmen (`#leaderboardList`) har Duo, Mest spelade namn och hjältekolumnerna i rad.
- **Telefon (`max-width: 800px` eller `max-height: 500px`):** flikvy som visar en lista i taget.
  - Element: `.lb-mobile` (`#lbMobileStart`, `#lbMobileGameOver`). Funktioner: `renderMobileLb(rootId)`, `setMobileLbTab(rootId, tab)`, `mobileLbTab{}`, `mobileLbRow`, `MOBILE_LB_SHORT`.
  - Flikar: 🏆 Topp 3 (pall med avatarer), en per hjälte (Kinguin, Bågas, Mage, Stoney, Bobby), 🤝 Duo och 🎖️ Flitigast (= Mest spelade namn).
  - Raderna är stora, i två kolumner (en kolumn under 540 px), och man trycker på en rad för detaljer.
  - Datorvyn döljs med CSS (`.podium-row`, `#leaderboardListStart`, `#leaderboardList`). Topplistekortet har en ✕-knapp (`.modalCloseX` → `closeStartLeaderboard()`), och "← Tillbaka" döljs på telefon.
  - På slutskärmen öppnas fliken för hjälten man nyss spelade.
- Detaljvy: `renderRowDetail`, `showLbDetail`, `showDuoLbDetail`, `showTop3Detail` (perks, föremål, förmågor, skada).
- **Admin:**
  - `ADMIN_PASSWORD` = `'kinguin2026'` i klartext i källkoden. `toggleAdminMode` och `adminMode` visar 🗑️-knappar.
  - `deleteHighscoreRow(id)` raderar via den publika nyckeln, så det verkliga skyddet är Supabases RLS (se avsnitt 5).
- `isHiddenScore(row)` returnerar alltid `false` (platshållare).

### Tutorial (valfri övningsrunda, ny i konversation 11)
- Startas **bara** med knappen **🎓 Tutorial — ny här?** på startskärmen (`.tut-start-btn` → `startTutorial()`). Den poppar aldrig upp av sig själv.
  - Gäller bara solo. `startTutorial()` sätter `isMultiplayer = false`, `isHost = true` och `setGameMode('defense')`, och skapar alltid **Kinguin** vid (360, 480).
- State: `const tut = { active, freePlay, steps, idx, doneT, marker, total, usableCount, chestPos, lastText, lastProgress }`. `tutScripted()` = `tut.active && !tut.freePlay`.
- Medan tutorialen är skriptad (`tutScripted()`):
  - Det vanliga spawnschemat i `update()` körs inte.
  - Läckage ger inte game over.
  - `scaleMinutes()` returnerar 1.
  - `checkDifficultyAnnouncements()` hoppas över.
  - Ge upp-knappen döljs.
- Flöde: `startGame()` anropar `tutBegin()` när `tut.active` → `tutBuildSteps()` → `tutNext()` → `tutRenderPanel()`.
  - `updateTutorial(dt)` körs varje frame och kontrollerar stegets `done()`. När steget är klart visas "✅ Klart!" i 0,9 s och sedan följer nästa steg.
- Stegens fält:
  - `type`: `'info'` (har Nästa-knapp), `'task'` (klaras automatiskt) eller `'final'`.
  - `title`, `text` (sträng eller funktion), `short` (kompakt text).
  - `cam`: kameramål via `tutorialCameraTarget`.
  - `marker`: gul pulserande ring i världen (`drawTutorialMarker()`, ritas i `draw()` före `heroF`).
  - `dom`: element som pekaren pekar på. `ptr`: världsposition för pekaren.
  - `progress`: t.ex. "Dödade: 2/5". `enter`, `done`, `skip`.
- **De 20 stegen:**
  1. Välkommen.
  2. Portalen (kameran visar den).
  3. Var grisarna kommer ifrån.
  4. Gå till gula ringen (560, 640).
  5. Döda 3 grisar.
  6. Guld och XP.
  7. Nivå 2: välj förmåga (`tutGrantLevel`).
  8. Använd förmågan. 5 grisar spawnar. Valde man Plundring får man även Zombie Penguins (`tutEnsureActiveAbility`).
  9. Döda resten.
  10. Nivå 3: välj perk.
  11. Butiken (fyll på till 300 g, köp något och stäng).
  12. Föremålsbutiken (fyll på till 150 g, köp Hälsodryck).
  13. Använd drycken (hoppas över om man inte har någon).
  14. Öppna kistan (`spawnChest` bredvid hjälten, `life` 9999).
  15. Bygg Svintorn (fyll på till 200 g).
  16. Info om olika grisar.
  17. Stoppa vågen: 10 fiender på väg B, varav 2 skyttesvin och 1 Golem (`tutSpawnWave`).
  18. Pausa.
  19. Pausmenyn (tryck ▶️ Fortsätt).
  20. Klar: välj **🔁 Fortsätt öva** (`tutFreePlay()`) eller **🏠 Till startskärmen** (`tutQuitNow()` = `location.reload()`).
- Tutorialgrisar har `p.tut = true` och skapas med `tutSpawnEnemy(kind, path, dist, hp, dmg)`, som anropar `spawnPig()`/`spawnGolem()` och sedan skriver över värdena. Fler hjälpfunktioner: `tutSpawnNearHero`, `tutAlivePigs`, `tutPigCentroid`, `tutTopUpGold`, `tutShopMarker`/`tutItemShopMarker`, `tutUsableCount`, `tutUsableSlotId`, `tutActiveAbility`, `tutLevelupOpen`, `tutPauseMenuOpen`.
- **Panelen** `#tutPanel` (`#tutStepNum`, `#tutBarFill`, `#tutQuit`, `#tutTitle`, `#tutShort`, `#tutText`, `#tutProgress`, `#tutBtns`):
  - Dator: dockad till vänster (left 8px, top 96px).
  - Telefon (`max-height: 500px`): längst ner i mitten, mellan förmågorna och inventoryt.
  - När en butik, kista eller level-up är öppen blir panelen `.compact` (en rad överst).
  - `body.tut-on` döljer `#mobileHint`.
  - "Avsluta ✕" (`tutQuit()`) frågar med `confirm` och laddar sedan om sidan.
- **Pekaren** `#tutorialPointer` med `#tutPtrArrow` (`tutUpdatePointer`): när målet är utanför skärmen sitter pilen vid kanten och pekar ditåt.
- Texterna skiljer sig mellan touch och tangentbord (`TUT_TOUCH` = `(pointer: coarse)`).
- **Fortsätt öva:** `tut.freePlay = true` och sedan nollställs `gameTime`, `spawnTimer`, `leaked` och `pendingSpawns`. Vanliga vågor börjar från 0:00 med den hjälte man har byggt upp.
- Övningsrundor sparas **aldrig** på topplistan. Vid `endGame()` med `tut.active` döljs `#highscoreSubmit` och texten "Övningsrundor sparas inte i topplistan." visas.

### Multiplayer (host-auktoritativ P2P). Läs innan du ändrar något
- Hosten kör `update(dt)`. Gästen kör den **aldrig** (`if(isMultiplayer && !isHost) return;`). Gästen skickar input och förfrågningar och ritar snapshots.
- **Transport:** WebRTC DataChannels. Supabase Realtime används bara för lobby (Presence på `kg-lobby`) och signalering. Endast publik STUN (`ICE_SERVERS`), ingen TURN.
- Lobby och anslutning: `showLobbyPanel`, `subscribeLobbyBrowse`, `renderLobbyList`, `joinLobbyGame`, `hostFromLobby`, `announceInLobby`, `showHostPanel`, `genRoomCode`, `startHostPeerConnection`/`handleHostSignal`/`handleHostMessage`, `doJoin`/`startJoinerPeerConnection`/`handleJoinerSignal`/`handleJoinerMessage`. Flaggan `MULTIPLAYER_DISABLED` är `false`.
- **Kanaler:**
  - `dataChannel` (reliable, `sendToHost`/`sendToFriend`) för köp, level-ups, paus, kistval m.m.
  - `fastChannel` (unreliable, `sendFast`) för `state`-snapshots (~10/s, `NET_SEND_INTERVAL = 0.1`) och input (`INPUT_SEND_INTERVAL = 0.05`, `netInputLoop`).
  - 20/s testades men sänkte gästens FPS för lite vinst.
- `buildStateSnapshot()` / `applyNetworkState(s)` (`netSeq`, `lastAppliedSeq`). Storleken trimmas: `r` (Math.round), `r2` (2 decimaler), och timers med värdet noll utelämnas. **Varje array eller fält som en visuell effekt läser måste finnas med i snapshotet, annars ser gästen den aldrig.**
- **⚠️ Gyllene regeln:** gästen får **aldrig ändra delad state lokalt** (guld, inventarie, Svintorn, drops, paus). Gästen skickar en förfrågan till hosten, hosten utför och svarar.
  - Exempel Svintorn: gästen skickar `svintornBuild` eller köp/uppgradering, hosten kör logiken (t.ex. `applySvintornUpgradeLeveled(h, slotIdx)`) och svarar `svintornUpdate {svintorn, gold, inventory}`. `svintornPrompt` öppnar butiken hos gästen.
  - Samma princip gäller upplockning av föremål och paus (`togglePause` → host → `pauseState`).
- **Interpolation hos gästen (tidsbaserad):**
  - Grisar, minions och `heroF` lagrar `_prevX/_prevY` → `_targetX/_targetY` med `_netTime` och interpoleras över `NET_SEND_INTERVAL`. Matchningen sker via `id` (`oldById`-Map, `setupMinionInterp`).
  - Klient-tick-funktioner som bara körs hos gästen varje frame: `predictLocalMovement`, `smoothNetworkPositions`, `clientProjectileTick`, `clientPigTick`, `clientMinionTick` och `clientCosmeticTick`. Den sista räknar upp `gameTime` lokalt, så räkna inte dubbelt.
- **Paus:** hosten måste alltid köra `broadcastPauseState()` efter att `paused` ändrats. Gästen kör `resetPigNetTimers()` när spelet återupptas. Spelhastigheten 2x synkas också från hosten.
- **Level-up i MP:** `waitingForTeammateChoice` / `#waitingTeammateOverlay`.
- Balans i duo: grisarnas HP och skada ×1,2, XP ×0,65.
- Tutorialen och den gamla förstagångsfrågan används aldrig i multiplayer.

### Arena-läget (vilande)
- Rundbaserat läge med fri zon, butiker och läkning. Det är byggt men helt dolt: `const ARENA_ENABLED = false`, och `setGameMode` tvingar `'defense'`. Lägesväljaren och lobby-texten är borttagna.
- Koden finns kvar: `gameMode`, `arenaRound`, `arenaState`, `updateArena`, `startArenaRound`, `drawArenaGround`, `drawArenaFreeZone`, `ARENA_FREEZONE`, `ARENA_FOUNTAIN`, `arenaSpawn` m.fl.
- För att återinföra läget: sätt `true` och lägg tillbaka lägesväljaren i UI:t.

---

## 4. Viktiga beslut och regler (och varför)

- **Multiplayer-arkitektur:**
  - PeerJS övergavs först. Det laggade eftersom det byggde på en gratis, överbelastad TURN-relay.
  - Sedan användes Supabase Realtime broadcast, men det skickade hela game state varje tick och gav för mycket Supabase-egress.
  - **Nu:** P2P via WebRTC, med Supabase bara för lobby och signalering. TURN kan läggas till om direkta anslutningar misslyckas för ofta.
- **Host-auktoritet och gyllene regeln** (se ovan): gästen muterar aldrig delad state. Det infördes efter flera desync-buggar.
- **Stabila id:n** för grisar och minions, eftersom positionsinterpolationen hos gästen bygger på dem.
- **Ingen musik.** All musik och musikknappen är borttagna, eftersom användaren inte har rättigheter till musiken. Lägg inte till musik utan att användaren har rättigheter.
- **Arena-läget** är dolt "tills vidare" och kan komma tillbaka ("Kommer snart").
- **Paradiset och Domedagen** kan bara väljas en gång per spel totalt, av någon av spelarna.
- **Changelog** uppdateras bara på uttrycklig begäran. Användaren vill undvika att fylla den med justeringar som fortfarande testas.
- **Hosting:** GitHub Pages valdes för Google Play-lanseringen, eftersom Netlifys gratis-krediter inte räckte. Ikoner och andra filer ligger i rotmappen.
- **Google Play:**
  - Appen är **gratis**. En gratisapp kan aldrig bli betalapp senare.
  - Package ID `io.github.murwel1337.kinguin` kan aldrig ändras.
  - Signeringsnyckeln får inte försvinna eller delas.
  - `assetlinks.json` måste innehålla både den egna och Googles SHA-256.
  - Ändra inte `manifest.json`, ikoner eller appnamn utan att planera en ny PWABuilder-build.
- **Tutorial:**
  - Den får **inte** dyka upp vid varje spelstart. Den ska bara finnas som ett frivilligt alternativ på startskärmen, och därför togs den gamla "Spelar du för första gången?"-frågan bort.
  - Den ska vara mer genomgående än den gamla snabbgenomgången.
  - Den använder den vanliga kartan men styr själv vilka grisar som kommer och när. Det finns ingen separat bana.
  - Resultatet sparas aldrig på topplistan.
- **Passiv-rutan** ska ta lite plats. Den är en kompakt rad med ett aktuellt värde (t.ex. dps för Ont i Mage) och visar mer info vid tryck.
- **Topplistan på telefon** ska vara snygg och lätt att överblicka, med en lista i taget och stora rader. Datorvyn är oförändrad.
- **Paket-, nyckel- och adminuppgifter** i den här filen är inte hemliga i sig (SHA-256 är publika fingeravtryck, Supabase-nyckeln är publishable). Signeringsnyckeln (`signing.keystore`) får däremot **aldrig** läggas i repot.
- **När du redigerar:**
  1. Läs koden runt ändringen innan du gissar. Mycket är duplicerat, t.ex. de fyra ställen där en hjälte tar skada.
  2. Gör små, riktade ändringar mot unika ankare.
  3. Tänk alltid igenom multiplayer: syns ändringen för gästen (snapshot)? Muterar gästen delad state (det ska gå via hosten)? Har nya minions ett `id`? Behöver nya hero-fält läggas i `heroSnap`?
  4. Verifiera JS-syntaxen innan du committar. Skriv temporära filer i scratchpad-mappen, inte i repot:
     ```
     python3 -c "
     import re
     content = open('index.html', encoding='utf-8').read()
     m = re.search(r'<script>(.*)</script>', content, re.DOTALL)
     open('/tmp/extracted.js','w',encoding='utf-8').write(m.group(1))
     "
     node --check /tmp/extracted.js && echo OK
     ```
     (`extracted.js` får aldrig committas.)
  5. **Testa alltid i Playwright innan du pushar** (molnmiljön i Claude Code):
     - Chromium och Playwright är förinstallerade: `require('playwright')` fungerar direkt och `chromium.launch()` behöver inga argument. Kör **inte** `playwright install`.
     - Att starta en lokal webbserver kan vara blockerat. Öppna då `index.html` direkt via `file://`.
     - Mocka externa tjänster med `page.route`: ersätt Supabase-CDN:n med en fejkad `window.supabase` och avbryt alla andra externa anrop.
     - Starta spelet (`pickHero('kinguin'); chooseSolo();`), låt det gå några sekunder och kontrollera att `gameStarted` är true och att **konsolen är fri från fel** (`console`-fel och `pageerror`).
     - Fejka topplistedata genom att sätta `lastLeaderboardData`, `lastDuoData`, `lastTop3Data` och `lastHonorableData` och anropa `renderMobileLb('lbMobileStart')`. Kör tutorialen genom att klicka på knappen och anropa stegens åtgärder.
     - Testa både dator (t.ex. 1280×800) och telefon i liggande läge (t.ex. 800×380, `hasTouch: true`, `isMobile: true`) när ändringen rör UI.
     - Ett fungerande röktest (verifierat 2026-12-06, gav ren konsol). Spara det i scratchpad, inte i repot, och kör `node smoke.js /sökväg/till/index.html`:
       ```js
       const { chromium } = require('playwright');
       const path = require('path');
       (async () => {
         const file = 'file://' + path.resolve(process.argv[2] || 'index.html');
         const b = await chromium.launch();
         const p = await b.newPage({ viewport: { width: 1280, height: 800 } });
         const errs = [];
         p.on('console', m => { if (m.type() === 'error') errs.push(m.text()); });
         p.on('pageerror', e => errs.push('PAGEERROR: ' + e.message));
         await p.route(/^https?:\/\//, r => {
           if (r.request().url().includes('supabase-js')) {
             return r.fulfill({ contentType: 'application/javascript', body: `
               (function(){const q=()=>{const o={select:()=>o,insert:()=>o,update:()=>o,delete:()=>o,upsert:()=>o,eq:()=>o,neq:()=>o,order:()=>o,limit:()=>o,gte:()=>o,lte:()=>o,in:()=>o,single:()=>o,maybeSingle:()=>o,then:(res)=>Promise.resolve({data:[],error:null}).then(res)};return o;};
               const ch=()=>{const c={on:()=>c,subscribe:(cb)=>{cb&&cb('SUBSCRIBED');return c;},track:async()=>{},untrack:async()=>{},send:async()=>{},presenceState:()=>({}),unsubscribe:async()=>{}};return c;};
               window.supabase={createClient:()=>({from:q,channel:ch,removeChannel:async()=>{}})};})();` });
           }
           return r.abort();
         });
         await p.goto(file);
         await p.waitForTimeout(800);
         await p.evaluate(() => { pickHero('kinguin'); chooseSolo(); });
         await p.waitForTimeout(3000);
         console.log('STATE', JSON.stringify(await p.evaluate(() => ({ started: gameStarted, t: gameTime, pigs: pigs.length }))));
         console.log(errs.length ? 'ERRORS:\n' + errs.join('\n') : 'CONSOLE_CLEAN');
         await b.close();
       })();
       ```
  6. Committa direkt på `main` med CLAUDE.md uppdaterad i samma commit och pusha (`git push origin main`). Sajten uppdateras efter några minuter.

---

## 5. Kända buggar (ej lösta)

- **"Fantom-Bossvin":** gästen har rapporterat ett Bossvin som syns för gästen men inte finns. Orsaken är inte hittad, och användaren har ombetts ge mer detaljer.
- **Desync i lategame (~15 min):** förbättrad via mindre snapshots, men användaren har inte bekräftat att den är helt löst.
- **Packåsna nivå 2** ger 8 inventory-platser, men UI:t har bara 7 (`invSlot0`–`invSlot6`; grundinventoryt har 6). Inte fixat.
- Zombiepingvinernas och klonernas egna attack- och träffanimationer (`atkAnimT`, `hitFlash`, `atkTimer`) kan hacka för gästen. Åtgärda bara vid klagomål.
- **Säkerhet inför publik lansering:**
  - Admin-lösenordet `kinguin2026` (`ADMIN_PASSWORD`) syns i källkoden för alla.
  - Det riktiga skyddet är Supabases RLS. Om det finns en DELETE-policy för den publika nyckeln kan vem som helst radera topplistan via API:et. Det är inte kontrollerat.
- **Okontrollerat från konversation 11:** tutorialen, passiv-rutan och mobil-topplistan är bara testade i headless Chromium (dator 1280×800 och telefon 800×380 med touch). Topplistan testades med fejkad data, inte mot riktiga Supabase. Användaren har inte rapporterat hur det fungerar på riktig telefon.
- **Kodstädning (ofarligt):**
  - Rester av den gamla snabbgenomgången finns kvar som döda variabler: `tutorialMode`, `awaitingFirstTimeAnswer` (kontrolleras fortfarande i en input-hanterare men är alltid `false`), `tutorialPendingFirstPig`, `tutorialSteps` och `tutorialStepIndex` (alltid −1, kontrolleras i paus- och ge upp-logiken). Gammal CSS för `#tutorialPointer::before` finns också kvar. `tutorialCameraTarget` och `#tutorialPointer` återanvänds av den nya tutorialen.
  - `fetchHonorableMentions` är definierad **två gånger**. Den andra versionen (med `heroBoardResults`) är den som gäller.
  - `sw.js`-kommentaren nämner Netlify.

---

## 6. Påbörjat men inte klart

### Google Play-lansering (pausad 2026-10-25, användaren återkommer)
**Klart:**
- Spelet ligger på GitHub Pages som installerbar PWA.
- Utvecklarkonto för privatperson i Play Console är skapat, betalt och verifierat.
- Appen är byggd i PWABuilder (package ID `io.github.murwel1337.kinguin`, ny signeringsnyckel). AAB-filen heter `Kinguin's Defense.aab`.
- Appen är skapad i Play Console som spel och gratisapp. I Play Console heter den **"Kinguin's Defence"**.
- Intern testning:
  - Testarlista med användarens Gmail är skapad.
  - AAB:n är uppladdad.
  - Release-noten är `<sv-SE>Första testversionen av Kinguin's Försvar.</sv-SE>`.
  - Versionen är sparad och lanserad. Användaren sa "nu är det klart".
- `assetlinks.json` innehåller både den egna och Googles SHA-256 (2026-10-25) och syns på https://murwel1337.github.io/.well-known/assetlinks.json.

**Inte bekräftat:**
- Deklarationen om **annonserings-id**: Policy → Appinnehåll → Annonserings-id → svara **Nej**, eftersom spelet inte använder annonserings-id.
- **Installation via testlänken:** Testa och lansera → Testning → Internt test → fliken Testare → Kopiera länk → öppna på Android-telefonen med samma Gmail → Bli testare → installera. Kontrollera att **inget adressfält** syns. Om appen redan var installerad: avinstallera och installera om.

**Kvar att göra:**
1. Fyll i det Play Console kräver under **Slutför konfigureringen av spelet**:
   - Integritetspolicy, inloggningsuppgifter, annonser, innehållsklassificering, målgrupp, datasäkerhet, myndighetsappar, finansiella funktioner och hälsa.
   - Appkategori och kontaktuppgifter.
   - Butiksuppgifter: texter, ikon, skärmbilder och feature graphic.
2. Saker att svara ärligt på:
   - **Integritetspolicy och datasäkerhet:**
     - Spelet sparar valfritt namn och spelstatistik i Supabase (`highscores`, `playtest_log`).
     - Multiplayer går över WebRTC, så spelarnas IP-adresser exponeras för varandra och för Googles STUN-server.
     - Spelet laddar Supabase-biblioteket från jsDelivr.
     - Inga annonser och inget konto. Claude kan skriva integritetspolicyn, och den kan läggas som en egen sida i repot.
   - **Innehållsklassificering:** spelet innehåller tobak (svin som röker cigarett och cigarr), blod (Bobby, blodorbar) och tecknat våld. Multiplayer med främlingar och offentliga namn på topplistan räknas som att användare interagerar och delar innehåll.
3. **Sluten testning:** minst 12 testare i 14 dagar i följd. Tiden börjar räknas först när den slutna testningen startat.
4. Ansök om produktion (Översikt → Produktion → Ansök om åtkomst till produktionskanalen) och publicera.

**Navigering i Play Console (2026):**
- "App-integritet" har flyttat till **Skyddas med Play**. Googles SHA-256 finns under Skyddas med Play → Play Butik-skydd (pil ˅) → **Hantera appsignering via Play** → Certifikat för appsigneringsnyckel.
- Om en version saknar AAB: öppna Översikt → Förhandsgranska och bekräfta versionen → Tillbaka/Redigera, så syns rutan "Ladda upp AAB-arkiv".

**Att besluta:** appen har tre namn, se avsnitt 7.

**Ny ikon (2026-12-12):** ikonfilerna på sajten är utbytta. Android-appens ikon på hemskärmen och i Play Butik ändras **inte** förrän en ny build görs i PWABuilder (samma signeringsnyckel, högre versionsnummer) och laddas upp. Butiksikonen i Play Console laddas upp separat (512×512, kan använda `icon-512.png`).

### Övrigt påbörjat
- Säkerhetsåtgärd för topplistan (RLS/DELETE och admin-lösenord) bör göras före publik lansering.
- Fantom-Bossvin: väntar på detaljer från användaren.

---

## 7. Idéer och önskemål inför framtiden

- **Mobilförslag (2026-12-10, ej gjorda, användaren ska ta ställning):**
  - Större knappar uppe till höger på telefon (⏸️, 1x, Grafik, −/+ är 26 px; rekommenderat är ~40 px).
  - Dölj FPS och/eller grisstatistiken (🐷 hp · dmg) i toppraden på telefon, så att den inte blir trång.
  - Mer kompakt pausmeny på telefon (förmågebeskrivningarna är långa).
  - Fast joystick (alltid på samma ställe nere till vänster) som alternativ till dagens "dra var som helst".
  - Vibration (`navigator.vibrate`) när hjälten tar skada eller levlar.

- **Nästa steg (fråga mig först):** dela upp `index.html` i mindre filer, så att framtida ändringar kräver mindre läsning.
- Lansera på Google Play (se avsnitt 6).
- **Engelska:** helst automatisk språkväxling sv/en efter enhetens språk. Inte påbörjat, och användaren har inte bestämt sig. Om det införs måste även tutorialtexterna (`tutBuildSteps`), databasen och changelogen översättas.
- **Appnamn:** användaren har övervägt ett engelskt appnamn. I dag finns tre olika namn:
  - "Kinguin's Försvar" i `manifest.json`.
  - "Kinguin's Defense" som namn på AAB-filen från PWABuilder.
  - "Kinguin's Defence" i Play Console.
  - Användaren bör välja ett. Byte i manifestet eller i appen kräver en ny PWABuilder-build.
- Arena-läget kan komma tillbaka senare ("Kommer snart").
- TURN-server om spelare inte kan ansluta i multiplayer.
- "Mest spelade namn"-kolumnen ("Flitigast" på telefon, data från `playtest_log` och topplistan) kan tas bort senare. Den är markerad TILLFÄLLIG i koden.
- Uppdatera in-game-changelogen med ändringarna sedan 9 september 2026, men bara när användaren ber om det.

---

## 8. Ändringslogg

**2026-12-12: svärd, ikon och attackanimationer (ej i in-game-changelogen)**
- Kinguins svärd var bara ett streck som utgick från axeln. Nu ett riktigt svärd (blad med spets och blodränna, guldparerstång med rubin, lindat handtag, knapp) som hålls i fenans spets. Hugget går i en båge mot målet med ett ljust spår; isblått under Penguinbear.
- Ny ikon (`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`) med samma Kinguin och tydligt svärd. Appen i Google Play behöver ny build för att få den (se avsnitt 6).
- Översyn av attackanimationer: hjältarna vänds mot målet när de står still och vapnen siktar mot målet. Bågas: sträng som vibrerar och ny pil som läggs an; pilen startar vid bågen. Mage: staven i handen, lutas fram och kristallen blixtrar; klotet startar vid staven. Stoney: snabb stöt mot målet med dammpuff. Bobby: bakre armen slog bakåt, nu slår båda framåt.
- Snabbfacket: Q/E-etiketterna och "tryck Q"-tips i tooltip visas inte längre på pekskärm.
- Multiplayer: `atkAng` och `clawToggle` läggs i `heroSnap` så att gästen ser samma sikte.
- Testat i Playwright: alla fem hjältar på dator 1280×800 och mobil 800×380 (touch), konsolen ren; posebilder av alla attackfaser granskade. Inte testat på riktig telefon eller i multiplayer med två enheter.

**2026-12-10 (2): helskärm och kamerahål (ej i in-game-changelogen)**
- Användaren såg en svart, oanvänd rand överst när spelet körs som webbapp på mobil.
- `viewport-fit=cover` + safe-area-marginaler på HUD och overlays: spelplanen fyller ytan runt kameran, knapparna hamnar utanför kamerahålet.
- Tryck på startskärmen begär helskärm på pekskärm (döljer statusfältet), om man inte redan är i helskärm.
- Testat i Playwright med simulerat kamerahål (34 px vänster), utan hål (780×360 touch) och dator 1280×800: konsolen ren, oförändrat utseende utan hål. Inte testat på riktig telefon.
- Inför Google Play-builden: kontrollera att appen också fyller ytan runt kameran (PWABuilder: display mode fullscreen).

**2026-12-10: mobilanpassning (ej i in-game-changelogen)**
- Förmågeknapparna på telefon: sifferetiketten (1–4) dold. Den tog halva knappen (CSS-regeln `> div:not(.cd-overlay) { flex: 1 }` träffade även `.key`) så att namnen klipptes av. Namnen är nu något större.
- 🏳️ Ge upp på telefon flyttad till under XP-baren. Den täckte tidigare speltiden i toppraden.
- Tipset "Dra med fingret…" försvinner när man har gått första gången.
- Modaler på låga skärmar får mer plats (alla fyra förmågevalen vid level-up och alla butiksvaror syns utan scroll på 740×360).
- Namnfältet på slutskärmen och rumskodsfältet: 16px text på pekskärm, så att iOS inte zoomar in.
- `overscroll-behavior: none` (ingen dra-för-att-ladda-om i webbläsaren) och ingen textmarkering/långtrycksmeny i spel-UI:t.
- Testat i Playwright: 640×360, 740×360, 915×412 (touch) och dator 1280×800. Konsolen ren, datorvyn oförändrad.

**2026-12-06**
- **Flytt till Claude Code:** utvecklingen sker nu i Claude Code direkt mot repot, och ändringar pushas direkt till `main`. Den här CLAUDE.md skapades från kontextfilen (kontext-5 och konversation 11), med nya arbetsregler (avsnitt 0) och testinstruktioner för molnmiljön (file:// + Playwright med mockad Supabase). `index.html` kontrollerades mot kontextfilen: alla nyaste funktioner finns. Ingen ändring i spelet.
- `index.html` laddades upp på nytt (commit "Add files via upload" 18:29). Innehållet är identiskt med uppladdningen 2026-10-28, så ingen kodändring.

**2026-10-28 (konversation 11). Uppladdad till GitHub 17:56. Ej i in-game-changelogen.**
- **Topplistan på telefon:**
  - Ny flikvy (`.lb-mobile`, `renderMobileLb`) med en lista i taget: Topp 3 (pall med avatarer), varje hjälte, Duo och Flitigast.
  - Stora rader i två kolumner (en under 540 px). Tryck på en rad för detaljer.
  - ✕-knapp för att stänga. Slutskärmen öppnar fliken för hjälten man spelade.
  - Den tidigare mobila omordningen med CSS `order` (≤800 px) är borttagen och ersatt. Brytpunkten gäller nu även låga skärmar (`max-height: 500px`).
  - `fetchOverallTop3()` hämtas nu även på slutskärmen.
  - Datorvyn är oförändrad.
- **Passiv-rutan:** kompakt rad med ett aktuellt värde. Tryck för fullständig beskrivning (`togglePassiveInfo`, sparas i `kf_passive_open`). Ny hjälpfunktion `setTextIfChanged`.
- **Tutorial:**
  - Den gamla förstagångsfrågan (`#firstTimeModal`, `answerFirstTime`) och snabbgenomgången (`#tutorialOverlay`, `startTutorialSequence`, `showTutorialStep`, `advanceTutorial`, `endTutorialSequence`) är borttagna.
  - De ersätts av en valfri tutorial i 20 steg via knappen 🎓 på startskärmen. Den spelas med Kinguin på vanliga kartan med skriptade grisar.
  - Gul markeringsring, pekare och kantpil. Kompakt panel när en modal är öppen.
  - "Fortsätt öva" efteråt. Resultatet sparas inte.

**2026-10-25: Google Play**
- Googles SHA-256 för appsigneringsnyckeln är tillagd i `.well-known/assetlinks.json`.
- Första interna testversionen (`Kinguin's Defense.aab`) är uppladdad och lanserad i Play Console.

**Senast 2026-10-15 (konversation 10). Uppladdad till GitHub 2026-10-15. Ej i in-game-changelogen.**
- **Multiplayer-fixar:**
  - Minions och `heroF` hackade för gästen. Fixat med stabila id:n och tidsbaserad interpolation.
  - Desync i 2x-hastighet fixad. Lategame-desync (~15 min) förbättrad via mindre snapshots, men användaren har inte bekräftat att den är helt löst.
  - Svintorn syns, är delat och kan byggas, köpas och uppgraderas av gästen (host-auktoritativt).
  - Föremål som gästen har släppt kan plockas upp.
  - Gästens paus pausar och återupptar nu för båda.
  - Manahungrig syns i skadestatistiken.
  - Fläskragnar (zombiepingvin-variant `ragnar`) syns för gästen.
- **Gameplay och UI:**
  - Paradiset och Domedagen kan bara väljas en gång per spel totalt, av någon av spelarna (`paradisetActive`/`doomsdayActive` + filter i perk-erbjudandet).
  - Större text för level-up, perk och förmåga.
  - Snyggare väg- och gräsgrafik.
  - Topplistan (startskärmen):
    - HP-baren på pallbilderna är borttagen.
    - "Duo" och "Mest spelade namn" ligger bredvid Topp 3 (dator), max 6 rader var (`fetchDuoBoard` limit 6, honorable slice 0–6).
    - Inga scroll-boxar eller horisontell scroll.
    - (Mobilvyn med CSS `order` från den här versionen ersattes 2026-10-28.)
- **Borttaget:**
  - Arena-läget är dolt (`ARENA_ENABLED = false`, se avsnitt 3).
  - All musik och musikknappen.
- **PWA (för Google Play):**
  - I `<head>`: `<link rel="manifest" href="manifest.json">`, `theme-color #0a0c12` och ikonen `icon-192.png`.
  - I slutet av scriptet registreras `sw.js` (bara på https och localhost).
  - Repot på GitHub Pages sattes upp med `manifest.json`, `sw.js`, ikoner, `.nojekyll` och `assetlinks.json` (först bara den egna SHA-256).

**9 september 2026:** senaste posten i in-game-changelogen: "Multiplayer är tillbaka! Zombie Penguins omgjord, perk- och förmågejusteringar".
