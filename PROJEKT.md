# Aesthetic OS

> Foreløbig (19. december 2026). Visionen for dashboardet er ikke på plads endnu, så både mål, krav og selve strukturen her kan ændre sig.

## Mål

Et personligt værktøj, der hjælper mig med at træffe den beslutning, jeg står med lige nu: hvad dagens session eller den næste blok skal prioritere for at flytte mig mod den fysik, jeg arbejder hen imod. Det skal bygge på mine egne data, ikke på generiske råd.

## Vision

Det overordnede billede som i inspirationen nedenfor: en samlet oversigt over, hvordan min krop og træning udvikler sig, med det samme udtryk og den samme følelse. Men det er bygget til æstetik og fysik i stedet for udholdenhed. Lige nu er Hevy den eneste kilde, jeg kan tracke efter, så første version bygger kun på styrketræning. Strukturen skal have plads til, at cardio, kost og andre kilder kan kobles på senere, uden at noget skal bygges om.

## Brugere

Kun mig, før, under og efter træning.

## Datakilder

- **Hevy:** kilden til træningsdata.
- **Træningsloggen:** mine egne observationer og tanker efter træning, ét kapitel pr. måned.
- **Brain:** indsigter, jeg har filtreret ud af loggen.

## Nuværende version

Artefaktet "Aesthetic OS" på claude.ai (https://claude.ai/artifact/F9wVj9LErL8tuw7GKHPwv3). En kopi af siden ligger i `artefakt/index.html` som backup. Artefaktet er det, der kører; kopien opdateres, når siden ændres. Oprindeligt med visningerne Today, Lifts, Volume, Physique og Fuel. Det viser næste session i den faste rotation, dage siden hver muskelgruppe, anker-løft fra Hevy, physique-mål, morgenvægt og en månedsplan for 2027.

## Visuel inspiration

> Fra en skærmoptagelse, jeg delte 19. december 2026 (35 sek., filmet med telefon af en laptopskærm i et mørkt rum, skrå vinkel). Lyden er transskriberet lokalt: det er en engelsk motivations-voiceover om disciplin ("90% of it is just showing up"), ikke mine egne kommentarer. Det er inspiration, ikke krav. Eksemplet er bygget til en triatlet, så indholdet skal oversættes til mine egne data.

Det, jeg tager med:

- **Overskriften er en dom med et tal.** Hver visning åbner med én sætning, der svarer på spørgsmålet, fx "Recovery is on track. Readiness is 57." eller "Protein hit. 217 of 195 g." Under den står en lille linje med kilde og kontekst.
- **Én stor ring til det vigtigste tal**, med de rækker, der forklarer det, lige nedenunder.
- **En kildeside.** Hver kilde har sit kort med seneste synk og hvad den er autoritet for, plus dækning de sidste 30 dage. Det passer med, at dækning og fremgang holdes adskilt.
- **Planvisning.** Blokken som en tidslinje med en "nu"-markør, ugen som syv kolonner med dagen i dag fremhævet, og testede tal ved siden af.
- **Brain-visning.** Noterne som et vidensnetværk, et panel med det, systemet husker (mål, regler, krop, kilder), og et felt, hvor jeg kan spørge.
- **Træningsliste.** Seneste sessioner med kilde pr. session og en blok med udviklingen i anker-løftene.
- **Kost.** Log med fri tekst, makroring og målbjælker.
- **Udtryk.** Glaskort over et bjergfoto, smal ikonmenu til venstre og en temavælger (Glass, Calm, Editorial, Night, Kinetic).

Det, jeg ikke tager med uden data til det: løbe- og cykelmål (FTP, race predictor, zoner) og søvn, HRV og stress, som kræver et ur, jeg ikke har koblet på.

## Krav

_Udfyldes, når visionen er afklaret. Hvert krav skal kunne forstås og testes uden resten af dokumentet._

| ID | Situation eller handling | Forventet resultat |
|---|---|---|
| | | |

## Beslutninger

| Dato | Beslutning | Begrundelse |
|---|---|---|
| 2026-12-19 | Alt i OS'et udledes af mine egne data (Hevy, loggen, Brain). | Ellers overtager jeg et mål fra en guide uden at opdage det. |
| 2026-12-19 | Manglende data er ukendt, ikke nul. | En finisher efter bendage bliver ikke logget i Hevy, men den kan godt være lavet. |
| 2026-12-19 | Ét tal pr. spørgsmål. | "Er jeg på sporet i denne blok?" og "hvor langt er jeg mod målet?" er to forskellige spørgsmål. |
| 2026-12-19 | Dækning og fremgang holdes adskilt. | En score må ikke stige, bare fordi der kommer flere data ind. |
| 2026-12-19 | Godkendte beslutninger om struktur og datamodel skrives her og låses. | Så de ikke bliver diskuteret forfra. |
| 2026-12-19 | Før der bygges videre, testes OS'et mod to rigtige uger fra Hevy, hvor jeg ved, hvad der skete. | Hvis det ikke ville have sagt det samme som mig, er modellen forkert. |
| 2026-12-19 | Styringsfilerne er slanket til ét værktøj og ét menneske. FORSØG.md er fjernet, og separat review bruges kun ved større ændringer. | Opsætningen med flere agenter og board var for tung til et personligt dashboard. Kan ændres igen, hvis projektet kræver det. |
| 2026-12-19 | Projektet hedder Aesthetic OS, ikke Athlete OS. | Målet er æstetik og fysik, ikke en atlet-præstation. |
| 2026-12-19 | Hevy er den eneste datakilde, der trackes efter i første version. | Det er det eneste, jeg har data fra nu. Visningerne skal vise ukendt frem for at gætte, hvor data mangler. |
| 2026-12-19 | Datamodellen bygges med kilder som moduler, så cardio og kost kan tilføjes senere. | Inspirationen kræver mange kilder. Jeg vil kunne vokse ind i det uden at bygge om. |
| 2026-12-19 | Today åbner med en ring: direkte arbejdssæt de sidste 7 dage, målt mod mit eget gennemsnit af de tre uger før. | Et tal, der kommer fra mine egne data og ikke fra et generisk mål. Finishers står som ukendt, fordi de ikke logges. |
| 2026-12-19 | Ny Sources-visning: hver kilde er et modul med status og dækning (dage med data de sidste 30). Cardio og kost står som ikke forbundet. | Dækning er ikke fremgang. Nye kilder kan sættes på uden at bygge om. |
| 2026-12-19 | Today får et Training partner-kort: hvad der skal prioriteres på næste dag og hvorfor, ud fra mine data. Knappen "Ask your partner" sender mine sidste 4 ugers Hevy-sessioner med noter, muskelstatistik og Brain-indsigter til Claude med krav om kun egne øvelser og ingen generiske råd. | Første prioritet i kommentar V21 (docs/feedback/kommentar-v21.md). Det er en assistent, ikke et program. |
| 2026-12-19 | Dips og incline-pres tæller ½ sæt for front delts. | Datastrømmen skal være korrekt (V21, 2:12). |
| 2026-12-19 | "Bagud" måles mod min egen normale pause pr. muskel (28 dage). Uden kendt pause er rytmen ukendt, ikke bagud. Snit for tidligere uger tæller kun uger, som dataene dækker. S-tier vises fra 75 % af normal pause, andre fra 100 %. Hvilke muskler der hører til pull, push og legs, udledes af mine egne sessioner. | Fund fra separat review. Ingen faste antagelser udefra. |
| 2026-12-19 | Physique- og 2027-siden er fjernet. Prioritetslisten er flyttet til Volume. | Physique var kun mine egne mål. Jeg planlægger ikke fremad, jeg reassesser løbende (kommentar v3). |
| 2026-12-19 | Ingen inputfelter eller knapper, der kræves. Vægt logges i chatten og skrives til artefaktets database (collection "weights", weights/ÅÅÅÅ-MM-DD {d, kg, at}). | Jeg skal kun få information og anbefalinger. AI'en kører selv. |
| 2026-12-19 | Partneren svarer kort: øvelse, sæt og intensitet pr. linje, plus hvorfor og forventede sæt ud fra mit eget snit pr. session. Kører selv, når der kommer en ny Hevy-session, og kan foldes sammen. | Kommentar v3. |
| 2026-12-19 | Today er dommen, partneren, kropsfigur for 7 dage og kalender for 5 uger. Ring, rotationskort og regler er væk fra Today. | Jeg kiggede ikke på dem. Overblik og det visuelle først. |
| 2026-12-19 | Volume er en rapport: data, analyse, diskussion og konklusion. Diskussion og konklusion skrives automatisk af Claude og gemmes, til der kommer nye data. | Som en eksamensrapport. Konklusionen er anbefalingerne. |
| 2026-12-19 | Lifts viser linjegrafer pr. løft. Udvikling måles kun på samme øvelse (ikke på tværs af maskiner), og overskriften kræver mindst 3 sessioner. | Forskellige lægøvelser blev sammenlignet og gav et falsk "40 → 110 kg på 9 dage". |
| 2026-12-19 | Brain finder selv nøglefund. Ingen Distil-knapper. | For svært at arbejde med selv. |
| 2026-12-19 | Kropsfiguren tegnes med muskelformer og navn plus antal sæt ved hver muskel. Tryk eller hover på en muskel fremhæver den samme muskel i figuren og i listen. | Klumpede ovaler uden navne var svære at aflæse, især på mobil. |
| 2026-12-19 | UX-gennemgang (frie hænder): mobil først. Tekst skal kunne læses over baggrunden, temaknapper ligger under Sources på mobil, partnerens svar står øverst på mobil med korte begrundelseslinjer, kropsfiguren står uden dobbeltliste, kalenderen viser Pull/Push/Legs og tryk viser øvelserne, løft med én session står som en kort liste, bilaget i Volume er små fliser, Brain viser fund før kortet på mobil. | Siden skal være til at bruge på iPhone, og kun indhold der giver mening med ~4 ugers data får plads. |
| 2026-12-20 | Baggrunden er et ægte foto af Kilimanjaro (Wikimedia Commons, GFDL 1.2, kreditering i artefakt/KREDIT.md og på siden), dæmpet i CSS af hensyn til læsbarhed. Tegningen er fjernet. | Jeg ville have ægte Kilimanjaro, ikke en tegning. |
| 2026-12-20 | Partnerkortet viser kun næste session: én linje pr. øvelse (navn · sæt · intensitet), og hvorfor vises først ved tryk. Muskelbegrundelsen ligger foldet under "Why these muscles". Partneren skriver på engelsk som resten af appen. Det gættede rutinenavn ("Pull 2 · RDL") er fjernet fra Today. | "Alt for uoverskueligt": dobbelt dom, lange begrundelser, to sprog og et rutinenavn, der ikke passede. |
| 2026-12-21 | Under kropsfiguren vises alle muskler i deres egen rytme: Due now (forbi egen normale pause, S fra 75 %), Next 1-2 days, Recently trained og No rhythm yet, med dage siden direkte arbejde / normal pause. Ingen top-3-liste, så intet ser ud til at blive udelukket. Ben-muskler uden sæt markeres som ukendt. Første versioner sammenlignede 7-dages vinduer (talte forkert ved to pull-dage i ét vindue) og viste kun 3 muskler. | "Hvorfor 6 sæt i stedet for 9?" og "Den udelukker andre muskelgrupper, som om jeg kun skal træne de fremviste." |
| 2026-12-21 | Partneren bruger en progressionsmotor pr. øvelse: sidste topsæt, bedste reps ved den vægt, toppen af mit rep-interval tæt på vægten, mindste spring jeg selv har brugt, trend og mit antal sæt pr. session. Den giver et rep-PR-bud og et kg-PR-bud. Partneren stiller sig selv spørgsmål (rep eller kg PR i dag, trend, noter om smerter, mål, rytme) og viser ét bud pr. øvelse plus højst ét alternativ. Ukendt interval eller spring er ukendt: så kommer der kun rep-PR-bud. Kropsvægt og ekstra vægt er hver sit spor. | "Training partner burde vise et eller to bud og bruge en smart algoritme. Skal jeg gå efter rep PR eller kg PR i dag?" |
| 2026-12-21 | Partnerens bud vises altid med reps: motorens bud (fx 16 kg × 5, rep PR) vises med det samme ud fra sidste session af samme type, og partneren forfiner dem bagefter. Et gemt svar vises kun, hvis det hører til dagens data og nøgle (v5); et gammelt svar uden reps vises aldrig. Fejler partneren, står årsagen på kortet, og motorens bud bliver stående. | i tråden |
| 2026-12-21 | Physique-billeder bliver en kilde: Claude læser hvert billede og gemmer det i db "physique" (p-YYYYMMDD-NN: dato, vinkel, afstand, lys, pump, flex, notVisible og pr. synlig muskel et gap 0-3 med en note). Kun synlige muskler får et gap; resten er ukendt, ikke nul. Vægt pr. læsning: 1 i 30 dage, derefter halveret hver 30. dag. Vises som "What the photos say" på Volume ved siden af min egen liste. Min liste er stadig beslutningen; billederne er en second opinion og påvirker ikke partneren eller scorer endnu. | i tråden |
| 2026-12-21 | Lifts sammenligner kg og reps samlet, ikke topvægt alene. Et sæt slår et andet kun, hvis det har mindst samme kg og mindst samme reps (det ene strengt mere). Et lettere sæt med flere reps er en byttehandel, ikke en tilbagegang. "Under din bedste" kun ved samme belastning, og reps i reserve logges ikke, så de er ukendte. Grafen er et kg/reps-kort med min tidligere bedste kant stiplet. Kropsvægt og ekstra vægt er hver sit spor. | i tråden |
| 2026-12-21 | Referencebilleder ("hvordan jeg kan se ud") gemmes i "physique" med ref: true og uden gaps. De vises under billedlæsningen med optageforhold og tæller ikke med i rangeringen. Første: sommer 2022 (3. aug), hård sol, solbrun, efter en kur uden at cutte. | i tråden |
| 2026-12-21 | Overordnet plan: bulk og prio-muskler til midt i april, derefter recomp i stedet for cut, ned til sommerklar. Står øverst på Fuel og i Brain. | i tråden |
| 2026-12-23 | Today tilpasser sig min træning. Appen læser selv et split ud af mine seneste sessioner (korteste cyklus på 2-6 pas, gentaget mindst to runder og mindst 4 pas i træk inden for 5 uger). Ét brud er tilladt, ved andet brud træner jeg frit, og så går Today efter det, der er klar. Afløser den faste rotation. | Jeg vil kunne følge et split eller træne frit, og appen skal selv se mønstret. |
| 2026-12-23 | "Klar" = min egen normale pause for musklen er gået (median af de seneste 9 dage med direkte sæt, mindst to pauser, ellers ukendt; S-tier fra 75 %). Hver muskel vises med den øvelse, jeg selv bruger mest til den, og et bud i vægt × reps. | Træn det, der er klar, men skift ikke øvelser for meget. |
| 2026-12-23 | Pastypen (push, pull, legs, upper, full) udledes af sættene på de store muskler, ikke af navnet på passet. | Navnene i Hevy er tilfældige ("Pushy", "Løg"). |
| 2026-12-23 | Samlet belastning pr. løft = kg × reps over arbejdssæt, altid delt i kg pr. rep, sæt og reps pr. sæt. Kropsvægt (nærmeste morgenvægt inden for 14 dage) tæller med i dips og chin-ups; uden vægt er tallet ukendt. Incline håndvægte tæller begge hænder. Ingen samlet total på tværs af øvelser. | Den skal stige, fordi stangen bliver tungere, ikke fordi jeg laver flere sæt. En total på tværs ville skifte med øvelsesvalget. |
| 2026-12-23 | Langsom eksentrisk og pauser kendes kun fra mine Hevy-noter og vises som et forbehold ved tallet, aldrig omregnet til kg. | Samme kg over 4 sekunder er hårdere end over 1. |
| 2026-12-23 | Mine Hevy-noter vises ved øvelsen på Today og Lifts, og passets note går til partneren og rapporten. Skriver jeg, at tallene er et gæt, sætter de ingen rekord. | Noterne er mine tanker sagt højt under træningen. |
| 2026-12-23 | Fjernet som junk: rytmelisten under kropsfiguren, kropsfiguren på Volume, "Targets you named". Appendiks på Volume er foldet sammen. | De gentog tal, der stod et andet sted. |
| 2026-12-23 | Hele Hevy-historikken hentes (op til 200 pas). | Mønstre over måneder kræver mere end de seneste 30. |
| 2026-12-23 | Kalenderen viser under push, pull og legs de muskelgrupper, jeg faktisk trænede, udledt af øvelserne. En gruppe vises ved mindst ét direkte sæt, eller når den hjalp til i mindst 4 sæt. Flest sæt står øverst. Et pas uden store muskler hedder Arms, når mindst halvdelen af sættene er arme. | Navnet på dagen siger ikke, hvad jeg trænede. |
| 2026-12-19 | Claude merger selv. Jeg godkender ikke noget i GitHub. | GitHub er dokumentation og backup, så intet går tabt, hvis en samtale løber løbsk. Beslutningerne træffes i samtalen. |

## Åbne spørgsmål

- Hvilke visioner fra inspirationen kan laves med Hevy alene, og hvad venter på nye kilder?
- Hvad betyder "fremgang" konkret for mig, og hvordan skal det måles?
- Hvilke to Hevy-uger skal bruges til modeksempel-testen?
- Skal koden flyttes fra artefaktet ind i dette repo, eller skal repoet kun være beslutningsgrundlaget?
- Hvor meget Hevy-historik skal OS'et bruge? I dag henter siden de 30 nyeste sessioner live (3 sider à 10) oven på et indbygget udtræk fra 27. november. Det giver kun få uger at sammenligne med, og kropsfiguren og "dit normale" bliver først gode med mere data. Mulighed: hente flere sider bagud én gang og gemme historikken i artefaktets database. (19. dec: "Idéen er her, den skal bare have langt mere data, før den virker rigtig godt.")

## Separat review

| Dato | Gennemgået version | Dom | Link til svar |
|---|---|---|---|
| 2026-12-19 | Partner, front delts, rytme (artefakt-version 1797705774) | ikke godkendt ved første review: fast 7-dages fallback, S-tier altid med, snit delt med 3 uanset dækning, hardcodet dag-muskler, for brede regex, forældet svar. Alle rettet før udgivelse | i tråden |
| 2026-12-21 | Progressionsmotor (artefakt-version 1797851010) | ikke godkendt ved første review: generiske standardværdier for interval og spring, interval målt på tværs af vægte, kropsvægt blandet med ekstra vægt, samme øvelse to gange samme dag, ugyldige kg, LLM-bud uden kontrol, hardcodede 2 sæt og Frank Zane i prompten. Alle rettet i 1797851120 | i tråden |
| 2026-12-21 | Billedlæsninger (physique) | ikke godkendt ved første review: ugyldig dato eller gap gav NaN, tredje kopi af prioritetslisten, gamle læsninger uden dato, ældre læsning vist selvom musklen ikke ses i nyeste, typer ikke valideret, fremtidige datoer, flere vinkler samme dag talt som flere billeder, db-fejl vist som tom. Alle rettet før merge | i tråden |
| 2026-12-21 | Lifts: kg og reps samlet | ikke godkendt ved første review: gentaget sæt talte som fremgang, lettere sæt brugt som målestok for tilbagegang, kropsvægt blandet med ekstra vægt, ingen kant ved én tidligere session, overskrift uden tidsvindue, float-sammenligning, navn ikke escaped. Rettet før merge. Topsættet pr. session er stadig det tungeste (eksisterede før) | i tråden |
| 2026-12-23 | Tilpasset Today, samlet belastning og Hevy-sider | ikke godkendt ved første review (12 fund): én afvigende dag slettede mønstret, forældet partnersvar kunne vinde, partneren læste kun side 1, dubletter mellem Hevy-sider, ukendt rytme vist som "inden for pausen", pause målt forkert efter et ophold, vægttab lignede svagere dips, gættede tal uden forbehold m.fl. Alle rettet før udgivelse og efterprøvet med enhedstest; ikke sendt til review igen. | i tråden |
