## 🦖 Oude visitekaartje
Ik ben terug gegaan naar mijn oude visitekaartje en heb eigenlijk alle bestanden die ik nodig heb (css, images etc.) toegevoegd aan het nieuwe connect-your-tribe-profile-card project. Ik heb de css en de images toegevoegd aan de `/public` map binnen het project.

Ik zag ook dat de head, body en de footer verdeeld zijn in verschillende bestanden, niet meer in 1 bestand. Ik heb alle code wat in de head hoort, in de `head.ejs` gezet. Het visitekaartje van mij zelf heb ik in de `body.ejs` gezet. Ik had geen footer dus er kwam niets te staan in de `footer.ejs`.

Ik moest alleen nog de data die ik op de whoisfdnd website heb ingevuld op mijn visitekaartje laten zien. Binnen de server `index.js` heb ik een url aangemaakt naar mijn id. Dit zorgt ervoor dat alleen mijn gegevens worden opgehaald.
```js
const url = "https://whois.fdnd.nl/api/v1/member/amber-van-der-reijden";
```

Met dit stukje code wordt mijn data ge-fetched van de server. De await zorgt ervoor dat eerst alles wordt ingeladen, en dan pas alle data wordt opgehaald.
```js
const data = await fetch(url).then((response) => response.json());
```

Wat hier gebeurt, is dat de data moet worden gerendered in de `index.ejs`
```js
app.get("/", function (req, res) {
    res.render("index", data);
});
```

Nu moet ik in de `index.ejs` de data natuurlijk laten zien. Voor mijn avatar heb ik in de whoisfdnd.nl mijn GitHub-profiel foto gepakt. Door de onderstaande code te gebruiken, heb ik mijn profielfoto van de database kunnen pakken, en kunnen gebruiken in mijn oude visitekaartje.
```ejs
<img src="<%= member.avatar %>" alt="Profile picture Amber" />
```

Ik heb naast een avatar ook mijn naam en achternaam van de database gepakt.
```ejs
<h1 class="name"><%= member.name %> <%= member.surname %></h1>
```
## 🎇 Nieuwe visitekaartje
Omdat ik het proces van Node installeren en het project opzetten al helemaal heb doorlopen, hoefde ik eigenlijk alleen maar te coderen en te stylen. Ik heb in de `head.ejs` een link gemaakt naar mijn css die in de `/public` map stond. Nadat ik een nieuw visitekaartje had gecodeerd, ging ik met `npm start` kijken of de wijzigingen goed zijn doorgevoerd. Eenmaal gelukt heb ik alles via GitHub Desktop gepushed naar mijn repository.