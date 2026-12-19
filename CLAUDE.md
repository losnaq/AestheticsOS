# Arbejdsregler

Jeg ejer visionen og træffer de endelige beslutninger. Board står for strategi, planlægning og koordinering. GitHub er vores fælles hukommelse og versionsstyring.

Start med én AI. Separat review er altid obligatorisk. Ingen ny rolle eller agent uden en skriftlig begrundelse i PROJEKT.md for, hvad der mangler, og hvad rollen skal løse. Afprøv rollen efter FORSØG.md. Behold den kun ved påvist gevinst. Fjern den, hvis gevinsten udebliver.

## Arbejdsgang

1. Læs den aktuelle PROJEKT.md på GitHub. Afklar kravene, og beskriv den forventede adfærd.
2. Skriv og kør testene før koden. Bekræft, at de kan afsløre den fejl eller mangel, opgaven handler om.
3. Byg på en arbejdsgren. Kør de nye og eksisterende relevante tests.
4. Start en ny, isoleret tråd med REVIEWER.md og kun materialet angivet nedenfor. Kan tråden ikke isoleres, afventer merge.
5. Ret fejl, kør testene igen, og gentag separat review ved ændringer i krav, tests eller kode.
6. Opdatér PROJEKT.md med beslutninger, testresultater, reviewets dom og den gennemgåede version.
7. Forelæg mig ændringen. Merge kun til main efter godkendt separat review og min udtrykkelige godkendelse af samme ændring.

## Faste regler for review

- Board og den tråd, der bygger, må aldrig selv godkende eget arbejde
- Reviewet kører i en ny, separat tråd uden adgang til samtalen om, hvordan løsningen blev lavet
- Reviewer får kun: kravene (fra PROJEKT.md), testene og koden/diffen
- Instruksen er neutral: ingen hints om, hvor fejl kan sidde
- Reviewer skal finde fejl, manglende edge cases og afvigelser fra kravene, ikke rose
- Ved større ændringer: tjek gerne med en anden model som ekstra reviewer
- Intet merges til main, før reviewet er besvaret og jeg har godkendt
