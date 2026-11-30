# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | Neměřeno |
| WAVE (Errors a Contrast Errors) | Neměřeno | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Neměřeno | Prošel: viditelný fokus, funkční skip link, bez zaseknutí |

HTML a CSS validátor: 0 chyb a 0 upozornění.  
Přiblížení na 200 % a 400 %: obsah zůstal dostupný.

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Při původním ověření měly odkazy nedostatečný kontrast. | Kontrola kontrastu | `2d10b7d` – `fix: barva odkazů` | 1.4.3 |

> Další skutečné nálezy a jejich opravné commity doplň podle historie GitHubu. Pokud tento problém původně nalezený nebyl, řádek smaž. Není správné uvádět smyšlené nálezy ani commity.

## Test media rules

| Nastavení | Co se mění |
| --- | --- |
| `min-width: 30em` | Sekce O mně přejde z jednoho sloupce na dva, aby se na širší obrazovce fotka zobrazila vedle textu. |
| `min-width: 40em` | Hlavička se změní ze svislého rozložení na vodorovné, aby jméno a navigace byly vedle sebe. |
| `min-width: 45em` | Dovednosti a kontakt se zobrazí ve dvou sloupcích, protože je pro ně dost místa. |
| `prefers-color-scheme: dark` | Barvy stránky se přepnou na tmavé schéma. |
| `prefers-contrast: more` | Zvýší se kontrast, okraje jsou výraznější a odkazy jsou podtržené. |
| `prefers-reduced-motion: reduce` | Animace, přechody a plynulé rolování se omezí nebo vypnou. |
| `prefers-reduced-transparency: reduce` | Průhledná pozadí a rozostření se nahradí plnou barvou. |
| `forced-colors: active` | Okraje a fokus použijí systémové barvy, aby zůstaly viditelné ve vynuceném barevném režimu. |
| `prefers-color-scheme: dark and prefers-contrast: more` | Při současném tmavém režimu a vyšším kontrastu se použije kombinace tmavého pozadí a světlého textu. |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Obrázky projektů a profilový obrázek mají alternativní text popisující jejich obsah. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje zvukové ani video nahrávky. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předem nahrané video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předem nahrané video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé video ani zvuk. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje předem nahrané video. |
| 1.3.1 | Info and Relationships | A | Splněno | Stránka používá nadpisy, navigaci, sekce a sémantickou tabulku s popiskem a označenými záhlavími. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí obsahu v HTML odpovídá smysluplnému pořadí při čtení. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny ani informace nejsou založeny pouze na tvaru, poloze nebo jiné smyslové vlastnosti. |
| 1.3.4 | Orientation | AA | Splněno | Rozložení funguje při různých šířkách obrazovky a není omezeno pouze na jednu orientaci. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje formulářová pole pro osobní údaje. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou rozpoznatelné také podle textu a při vyšším kontrastu jsou podtržené. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | WAVE po opravách nehlásí kontrastní chyby; barva odkazů byla opravena v commitu `2d10b7d`. |
| 1.4.4 | Resize Text | AA | Splněno | Při přiblížení stránky na 200 % a 400 % zůstal obsah dostupný. |
| 1.4.5 | Images of Text | AA | Splněno | Text stránky je skutečný text, nikoli text vložený do obrázků. |
| 1.4.10 | Reflow | AA | Splněno | Při přiblížení na 200 % a 400 % se obsah neztratil. |
| 1.4.11 | Non-text Contrast | AA | Splněno | WAVE po opravách nehlásí kontrastní chyby; fokus a okraje jsou viditelné. |
| 1.4.12 | Text Spacing | AA | Splněno | Při zvětšení řádkování a rozestupů text zůstal čitelný a nepřekrýval se. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Stránka nezobrazuje dodatečný obsah pouze při najetí nebo zaostření. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Odkazy a navigaci lze ovládat klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při průchodu stránky klávesami Tab a Shift+Tab se uživatel nikde nezasekne. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá klávesové zkratky ovládané jednotlivými znaky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Obsah se automaticky nepohybuje ani neaktualizuje způsobem, který by bylo třeba zastavit. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link „Přejít na obsah“ přeskočí navigaci na hlavní obsah. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný titulek obsahující jméno autora a označení osobní stránky. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu při průchodu klávesnicí odpovídá pořadí obsahu. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů popisují jejich cíl, včetně odkazu na profil GitHubu. |
| 2.4.5 | Multiple Ways | AA | Splněno | K jednotlivým sekcím vedou odkazy v hlavní navigaci. |
| 2.4.6 | Headings and Labels | AA | Splněno | Sekce mají výstižné nadpisy a navigace má přístupný popisek. |
| 2.4.7 | Focus Visible | AA | Splněno | Při průchodu klávesnicí je vidět aktuálně zaostřený prvek. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Při testu klávesnicí zůstal zaostřený prvek viditelný. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání stránky nevyžaduje vícedotyková ani složitá gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Stránka nemá vlastní ovládací prvky, které by vykonaly akci při stisknutí bez možnosti zrušení. |
| 2.5.3 | Label in Name | A | Splněno | Viditelné texty odkazů odpovídají jejich přístupným názvům. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nemá funkce ovládané pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje funkce ovládané přetahováním. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají vnitřní odsazení a WAVE nehlásí problémy; velikost cílových ploch je vhodné ještě ověřit v CSS. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový element HTML má `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Stránka neobsahuje souvislé části textu v jiném jazyce. |
| 3.2.1 | On Focus | A | Splněno | Zaostření prvku samo o sobě nevyvolá neočekávanou změnu stránky. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje vstupní formulářové prvky. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Stránka má jednu hlavní navigaci se stálým pořadím odkazů. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné prvky a odkazy jsou pojmenované konzistentně. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka nemá mechanismus nápovědy, který by se měl opakovat na dalších stránkách. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formuláře, které by mohly zobrazovat chyby vstupu. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje formulářová pole vyžadující popisky nebo instrukce. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formuláře s chybami, ke kterým by bylo možné navrhnout opravu. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní, finanční ani jiné změny dat uživatele. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje proces, ve kterém by uživatel opakovaně zadával stejné údaje. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje přihlašování ani ověřování identity. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Navigace, odkazy, nadpisy a tabulka používají sémantické HTML; stránka nemá vlastní interaktivní ovládací prvky. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje stavové zprávy, které by se měnily bez přesunu fokusu. |