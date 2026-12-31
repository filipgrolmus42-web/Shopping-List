# Nákupní seznam

Webová aplikace pro iPhone, která se učí, jak rychle se doma co spotřebuje, a sama
dá položku na seznam, když má brzy dojít. Bez přihlášení, data se ukládají v iPhonu.

Aplikace je česky i anglicky (*Shopping list that learns how fast you use things up, in Czech and English*). Jazyk se napoprvé vybere podle jazyka iPhonu a přepíná se v Nastavení.

## Instalace na iPhone
1. Otevři adresu aplikace v **Safari**.
2. **Sdílet → Přidat na plochu.**
3. Spouštěj ji ikonou z plochy (tím se data drží trvale).

## Používání
- **Seznam**: co koupit. Kolečkem odškrtneš nákup a zadáš množství.
- **Recepty**: nahoře napiš název receptu a přidej suroviny (volitelně s množstvím). Tlačítko *Na seznam* přidá suroviny na nákupní seznam; co podle odhadu doma máš, je předem odškrtnuté. Nové suroviny se ukládají jako „Bez předpovědi“.
- **Zásoby**: odhad u každé položky, tlačítka *Koupeno* a *Došlo*. Klepnutím na položku je detail s historií.
- **Bez předpovědi**: pro věci, které kupuješ jen občas (baterie, svíčky…). V detailu položky zaškrtni „Bez předpovědi“: na seznam se pak dostane jen ručně a nepočítá se pro ni odhad.
- **Kategorie**: seznam i zásoby jsou rozdělené podle sekcí v pořadí, jak jdou v obchodě. Nová položka se zařadí sama podle názvu, změnit jde v detailu položky.
- **Nastavení**: kategorie (přidat, přejmenovat, seřadit šipkami, smazat), kolik dní předem dávat položky na seznam, záloha (zkopírovat a vložit jako text), ukázková data.

## Jak funguje odhad
Z historie se spočítá, kolik dní vydrží jedna jednotka: buď z doby od nákupu do „Došlo“,
nebo z intervalu mezi nákupy. „Došlo“ zapisovat nemusíš, nový nákup se bere tak, že předchozí zásoba došla. Obojí jde kombinovat. Novější záznamy váží víc,
od 4 záznamů se ignorují výkyvy. Z poslední koupené zásoby pak vyjde datum, kdy dojde,
s rozptylem ± dní a spolehlivostí. První odhad je po druhém nákupu.

## Data
Data jsou jen v tomto iPhonu (localStorage). Občas si zkopíruj zálohu, třeba do Poznámek.

Celá aplikace je jeden soubor `index.html`, bez serveru a bez závislostí.
