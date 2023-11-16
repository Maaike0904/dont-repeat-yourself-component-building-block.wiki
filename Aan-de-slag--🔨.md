## Componenten
We hadden de code al in componenten verdeeld in de library. Dit heb ik precies zo overgenomen in mijn code.
<img width="835" alt="Scherm­afbeelding 2023-11-16 om 20 45 43" src="https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/8224575c-9537-4119-a9af-92987b603412"> 
<br>Bij een component zit alle markup, styling en logica van een component op één plek.


## Oude code verbeteren
Ik heb de oude code van onze SPATwater 2.0 website gekopieerd en in deze deeltaak geplakt.
Voor mijn contactformulier heb ik de oude code van SPATwater 2.0 van het "contact" component gebruikt.

<br>Dit is de _**oude**_ (HTML) code van het contact component
```<section class="contact section" id="experience">
  <div class="contact-container container grid">
    <div class="contact-data">
      <div class="contact-text">
        <h2>We houden van korte lijntjes, jij toch ook?</h2>
        <h2>Kom met ons in gesprek!</h2>
        <span class="send-us">Stuur ons een mail</span>
      </div>
      <p class="mail-text"><strong>info@spatwater.nl</strong></p>
    </div>
  </div>
</section>

```
Dit heb ik verbeterd door onnodige classes aan te passen en een form element toe te voegen. Dit heb ik namelijk nodig voor het contactformulier. Dit is de _**nieuwe**_ code:
```<section class="contact section" id="experience">
  <h2>Contact<h2>
  <p>Voel je vrij om contact met ons op te nemen</p>

<div class="main-container">
  <div class="child-container">

<form action="#" method="post">
        <label for="name">Naam</label>
        <input type="text" id="name" name="name" required placeholder="Jan dekkers">

        <label for="email">E-mail</label>
        <input type="email" id="email" name="email" required placeholder="Jandekkers@hotmail.com">

        <label for="message">Notitie</label>
        <textarea id="message" name="message" rows="2" required placeholder="Opmerking..."></textarea>
        <button type="submit">Verstuur</button>
    </form>
  <img src="assets/tree.png">
</div>
</div>
</section>
```
## Progressive enhancement


## Toegankelijkheid
In de context van websites en digitale technologieën verwijst toegankelijkheid vaak naar het creëren van online inhoud die begrijpelijk en bedienbaar is voor alle gebruikers, inclusief mensen met beperkingen zoals visuele, auditieve, motorische of cognitieve beperkingen.

1. Leesbaarheid en begrijpelijkheid
<br>_Het zorgen voor duidelijke en begrijpelijke taal en inhoud op websites._

2. Navigeerbaarheid
<br>_Het ontwerpen van intuïtieve en gemakkelijk te navigeren gebruikersinterfaces, zodat gebruikers snel en efficiënt door de inhoud kunnen bewegen._

3. Samengang met hulpmiddelen
<br>_Het waarborgen dat websites en applicaties in verbinding staan met hulpmiddelen zoals schermlezers, brailleleesregels en andere technologische ondersteuningen die mensen met beperkingen gebruiken._

4. Contrast en visuele elementen
<br>_Het bieden van voldoende contrast tussen tekst en achtergrond, evenals het gebruik van alternatieve tekst voor afbeeldingen, om ervoor te zorgen dat de inhoud begrijpelijk is voor mensen met visuele beperkingen._

5. Interactie zonder muis
<br>_Het mogelijk maken van interactie met websites zonder het gebruik van een muis, waardoor mensen met motorische beperkingen ook effectief kunnen navigeren._


## Responsive design
Responsive design is een aanpak voor het ontwerpen en ontwikkelen van websites en webapplicaties die reageren op de grootte van het scherm waarop ze worden bekeken. Het hoofddoel van responsive design is om een optimale gebruikerservaring te bieden, of de gebruiker de website bekijkt op een desktopcomputer, een tablet, een smartphone of een ander apparaat.

![Ontwerp zonder titel (2)](https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/751f4c00-280f-41b7-a66a-3ceee52bbf19)

## Performance

# Inspirerende quote 
"Frontend is een ambacht"