![Goba](preview.png)
 
**Goba** je slovenska besedna igra po vzoru igre [Feetle](https://feetle.com). Začneš z naključno štiričrkovno besedo in jo korak za korakom spreminjaš, dokler ne prideš do besede **GOBA**.
 
▶️ **Igraj na [goba.pw](https://goba.pw)**
 
## Pravila
 
- Začneš z naključno slovensko besedo s štirimi črkami.
- V vsakem koraku zamenjaš **natanko eno črko**. Vrstnega reda črk ne smeš spreminjati.
- Vsaka vpisana beseda mora biti **veljavna slovenska beseda**. Dovoljene so tudi sklonske in druge pregibne oblike (npr. *roka → roke*).
- Črke, ki se že ujemajo z besedo GOBA na pravem mestu, se obarvajo **oranžno**.
- Cilj je priti do gobe v čim manj korakih.
**Primer:** `RAKA → ROKA → ROBA → GOBA`
 
### Upravljanje
 
| Dejanje | Zaslonska tipkovnica | Fizična tipkovnica |
|---|---|---|
| Vpis črke | klik na črko | tipka s črko (tudi Č, Š, Ž) |
| Brisanje | **BRIŠI** | Backspace |
| Potrditev besede | **POTRDI** | Enter |
 
## Tehnologije
 
Projekt je napisan v čistem HTML, CSS in JavaScriptu, brez ogrodij, knjižnic.
 
## Struktura projekta
 
```
goba-game/
├── index.html    # postavitev strani in okno s pravili
├── style.css     # oblikovanje (prilagojeno za mobilne naprave in namizje)
├── game.js       # logika igre: izbira začetne besede, preverjanje potez, zmaga
├── keyboard.js   # zaslonska tipkovnica s slovenskimi črkami in fizična tipkovnica
├── modal.js      # odpiranje in zapiranje okna s pravili
├── words.js      # seznam ~4300 dovoljenih štiričrkovnih besed
├── goba.png      # ikona
└── preview.png   # slika za predogled povezave (Open Graph)
```
 
## Kako deluje
 
1. `startGame()` iz seznama `words` izbere naključno začetno besedo (vedno različno od GOBA).
2. Ob potrditvi `checkCurrentWord()` preveri dvoje: ali je beseda na seznamu in ali se od prejšnje razlikuje v natanko eni črki.
3. `compareWords()` vrne indekse črk, ki se ujemajo z besedo GOBA. Te črke se obarvajo.
4. Ko igralec vpiše GOBA, se igra konča in prikaže se gumb za novo igro.
Vse besede na seznamu so izbrane tako, da je iz vsake mogoče priti do besede GOBA.
 
## Zagon lokalno
 
Igra je statična stran, zato je ni treba namestiti ali prevesti:
 
```bash
git clone https://github.com/blazturk/goba-game.git
cd goba-game
```
 
Nato odpri `index.html` v brskalniku ali zaženi preprost strežnik, na primer:
 
```bash
npx serve .
# ali
python3 -m http.server
```
 
## Načrti
 
- Seznam besed premakniti v bazo (Supabase / PostgreSQL), da se ne nalaga ves seznam naenkrat.
- Ena dnevna začetna beseda, enaka za vse igralce.
 