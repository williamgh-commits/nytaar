# connieHeinz nytårsoverlay 2026/2027

## GitHub Pages
1. Opret et **public** repository, fx `nytaar`.
2. Add file → Upload files: træk indholdet af mappen ind (`index.html` skal ligge i roden).
3. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
4. Efter et par minutter: `https://BRUGERNAVN.github.io/nytaar/`

## Vælg en hemmelig nøgle
Find på en lang, tilfældig tekst (mindst 16 tegn), fx `ch-` efterfulgt af 20 tilfældige tegn. Læg den **aldrig** i repoet.

- Connies link: `https://BRUGERNAVN.github.io/nytaar/?key=DIN-NØGLE`
- Dit panel: `https://BRUGERNAVN.github.io/nytaar/control.html?key=DIN-NØGLE`

## OBS (Connie)
Kilder → + → Browser. Indsæt linket, bredde 1920, højde 1080. Lad "Shutdown source when not visible" og "Refresh browser when scene becomes active" være slået fra. Behold standard-CSS.

Chatten kan kun læses. Den vises ikke, hvis filen åbnes lokalt (Twitch kræver HTTPS-domæne).

## Live-ændringer
- **Straks:** kontrolpanelet. Beskeder går gennem den gratis tjeneste ntfy.sh. Alle med nøglen kan styre overlayet. Beskeder gemmes typisk i 12 timer, så de overlever en genindlæsning. Tjenesten har daglige grænser, så send ikke i ét væk.
- **Permanent:** ret `config.json` på GitHub og commit. Slår igennem efter typisk 1-10 minutter uden genindlæsning.
- Live-ændringer ligger oven på `config.json`. Tryk "Nulstil" for at bruge filen igen.
- Ændringer i `.html`/`.js` kræver, at browserkilden genindlæses.

## config.json
| Nøgle | Styrer |
|---|---|
| name, tagline, statuses | Tekster |
| countdown.target | Tidspunkt (`+01:00` = dansk vintertid) |
| countdown.x, y, scale, visible | Placering og størrelse |
| finale.* | Nytårstekst og finalens længde i sekunder |
| theme.* | Farver. `transparent: true` fjerner baggrunden |
| fonts.display, body | Navne fra Google Fonts |
| chat.* | Kanal, placering, størrelse, synlighed. `blend` gør mørk baggrund næsten gennemsigtig. `cropBottom` skjuler skrivefeltet |
| effects.* | Til/fra, intensitet, interval, hastighed, fps (sænk til 30 ved lag) |
| pollSeconds | Hvor ofte filen tjekkes (min. 30) |

## Egne billeder og GIF'er
Upload til `media/`, og tilføj i `config.json`:
```json
"media": [{ "src": "media/logo.png", "x": 940, "y": 130, "width": 200, "opacity": 1 }]
```

## Test
Tilføj `?test=15` til adressen: nytår om 15 sekunder. **Fjern det igen før streamen.**
