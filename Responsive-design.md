Responsive design is een aanpak voor het ontwerpen en ontwikkelen van websites en webapplicaties die reageren op de grootte van het scherm waarop ze worden bekeken. Het hoofddoel van responsive design is om een optimale gebruikerservaring te bieden, ongeacht of de gebruiker de website bekijkt op een desktopcomputer, een tablet, een smartphone of een ander apparaat.

Door gebruik te maken van container queries heb ik het formulier en de afbeelding naast elkaar gezet:
```CSS
.main-container {
  container: card / inline-size;
}

.child-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
}

@container (max-width: 500px) {
.child-container {
  display: grid;
  grid-template-columns: 1fr;
}
img{
  display: none;
}
}
```

Daarnaast heb ik door mediaqueries te gebruiken de invoervelden kleiner gemaakt en de padding aan de linkerkant aangepast naar het formaat van het scherm:
```CSS
@media (max-width: 500px){
.contact {
  padding: 4rem 2rem;
  height: auto;
  background-color: var(--lg-bg);
}

input, textarea {
  width: 400px;
}
}
```

![Ontwerp zonder titel (2)](https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/53b20702-3173-4708-ad19-46729d6e2e78)

### Mobiel test
![WhatsApp Image 2023-11-28 at 22 51 53](https://github.com/Maaike0904/dont-repeat-yourself-component-building-block/assets/112861144/b1a6c4c4-3348-44ac-9d5f-5d861ecd33d3)

