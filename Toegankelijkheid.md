In de context van websites en digitale technologieën verwijst toegankelijkheid vaak naar het creëren van online inhoud die begrijpelijk en bedienbaar is voor alle gebruikers, inclusief mensen met beperkingen zoals visuele, auditieve, motorische of cognitieve beperkingen.
<br><img width="700" alt="Scherm­afbeelding 2023-11-16 om 21 54 41" src="https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/9ee0d42e-4d0e-4453-9373-9e22726c3240">

> 1. Leesbaarheid en begrijpelijkheid
<br>_Het zorgen voor duidelijke en begrijpelijke taal en inhoud op websites._

Ik heb weinig, maar wel duidelijke taal gebruikt voor het contactformulier. Hierdoor weet je precies wat je moet invullen, en de verstuur button is duidelijk in beeld
<br><img width="315" alt="Scherm­afbeelding 2023-11-16 om 21 57 40" src="https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/78d41271-cfea-44e2-b604-40fcbadfc713">

> 2. Navigeerbaarheid
<br>_Het ontwerpen van intuïtieve en gemakkelijk te navigeren gebruikersinterfaces, zodat gebruikers snel en efficiënt door de inhoud kunnen bewegen._

Doordat de invoervelden onder elkaar staan word je er makkelijk doorheen genavigeerd.

> 3. Contrast en visuele elementen
<br>_Het bieden van voldoende contrast tussen tekst en achtergrond, evenals het gebruik van alternatieve tekst voor afbeeldingen, om ervoor te zorgen dat de inhoud begrijpelijk is voor mensen met visuele beperkingen._

Door de active state met een donkere rand te maken kun je duidelijk zien waar je je bevind.

Bij de accessibility check kwam er uit de test dat voornamelijk de titels en de buttons niet genoeg contrast hebben met de achtergrond.`
<br><img width="652" alt="Scherm­afbeelding 2023-11-16 om 21 55 44" src="https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/6d22b373-3a12-43a5-8476-d28b6ab4a36b">
<br><img width="653" alt="Scherm­afbeelding 2023-11-16 om 21 56 49" src="https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/17262160-524d-4753-bd42-136000b0f243">

Ik heb op [WebAIM](https://webaim.org/resources/contrastchecker/) een contrast checker uitgevoerd van de h2's en de kleur van de buttons tegen de achtergrond.
Dit is de contrast ratio van de kopjes:
<br><img width="607" alt="Scherm­afbeelding 2023-11-16 om 22 22 16" src="https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/ec670ffc-3546-47cb-bee9-9a98d6523955">

Dit is de contrast ratio van de buttons:
<br><img width="586" alt="Scherm­afbeelding 2023-11-16 om 22 25 13" src="https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/4098bc69-6cbf-42a5-9b15-227549a2bbb9">

Hierna heb ik gekeken wat voor kleuren er nodig zijn om wel te slagen voor de test. Dit heb ik gedaan door aan de "Lightness" hendel te trekken.
Dit is voor de kopjes deze kleur:
<br><img width="733" alt="Scherm­afbeelding 2023-11-16 om 22 30 05" src="https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/d7661fd2-96ec-4555-a360-bb40b125806b">

En voor de buttons deze kleur:
<br><img width="724" alt="Scherm­afbeelding 2023-11-16 om 22 31 51" src="https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/81d5b695-7cc8-4388-b5ab-861688d860b3">

Dit heb ik in mijn code in de root aangepast. Dit zorgt wel voor een hele andere uitstraling van de website, maar het is wel beter voor de toegankelijkheid.
<br><img width="444" alt="Scherm­afbeelding 2023-11-16 om 22 34 24" src="https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/ead75b25-dbfd-4a5e-aa1e-e2d856b7fbaf">

```:root {
    --spat: #335566;
    --lg-bg: #fafafa;
    --green: #258330;
    --darkblue: #384b61;
  }
```

> 4. Interactie zonder muis
<br>_Het mogelijk maken van interactie met websites zonder het gebruik van een muis, waardoor mensen met motorische beperkingen ook effectief kunnen navigeren._

In onderstaande video en foto is goed te zien dat je met de tab door het contactformulier kunt gaan en dat je door middel van de enter nop op de verstuur button het formulier kunt versturen.
<br>https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/041ad981-d7a2-41c1-b7a7-80fe3e0b6da5
<br> <img width="581" alt="Scherm­afbeelding 2023-11-16 om 22 06 56" src="https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/d3ab647a-c96e-4430-a277-f757f198d844">

* Test alleen contact sectie
<img width="518" alt="Scherm­afbeelding 2023-11-28 om 22 21 50" src="https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/42ee1098-afa4-48e7-b989-8637b320e904">




