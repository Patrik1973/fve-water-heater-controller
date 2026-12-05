# FVE Smart Water Heater Controller

*Inteligentní řízení ohřevu teplé užitkové vody s využitím fotovoltaické elektrárny, Home Assistantu, Node-RED a ESPHome.*

## 1. Představení projektu

Tento projekt vznikl s cílem efektivněji využívat energii vyrobenou domácí fotovoltaickou elektrárnou pro ohřev teplé užitkové vody.

Můj bojler je vybaven elektrickou topnou patronou o celkovém výkonu 6 kW, rozdělenou do tří samostatně ovládaných topných stupňů, každý o výkonu 2 kW. Tato konfigurace umožňuje řídit výkon ohřevu ve stupních 2, 4 a 6 kW v závislosti na aktuální výrobě fotovoltaické elektrárny, stavu nabití baterie a teplotě vody v bojleru.

Původní myšlenka byla poměrně jednoduchá – využít dostupnou energii z fotovoltaiky k ohřevu vody namísto jejího dodávání do distribuční sítě a současně zachovat dostatečnou energetickou rezervu v baterii pro spotřebu domácnosti.

Pro dlouhodobý a spolehlivý provoz zařízení s takto vysokým příkonem však nestačí pouze jednoduché spínání na základě několika naměřených hodnot. Je potřeba zohlednit proměnlivé povětrnostní podmínky, hospodaření s energií v baterii, výpadky komunikace, nedostupnost senzorů nebo situace, kdy zařízení nepotvrdí provedení požadovaného povelu.

Z původně jednoduché automatizace v Node-RED tak postupně vznikl komplexnější systém řízení ohřevu vody.

### Hlavní cíle projektu

Při návrhu regulátoru jsem se zaměřil především na následující oblasti:

- Maximální využití vlastní vyrobené elektrické energie.
- Zachování dostatečné energetické rezervy v baterii pro potřeby domácnosti.
- Přizpůsobení regulace sezónnímu nastavení fotovoltaické elektrárny.
- Omezení zbytečného a příliš častého spínání topných stupňů.
- Rovnoměrné rozložení provozních hodin a počtu sepnutí mezi jednotlivá relé.
- Detekci výpadků komunikace, neplatných a zastaralých vstupních dat.
- Kontrolu provedení řídicích povelů prostřednictvím zpětné vazby o stavu relé.
- Automatické obnovení provozu po dočasném výpadku komunikace za definovaných bezpečnostních podmínek.
- Zachování nezávislých ochranných mechanismů na úrovni samotného zařízení.

### Použité technologie

Celý systém je postaven na třech základních platformách:

- **Home Assistant** – integrace jednotlivých zařízení, získávání provozních dat, konfigurace a uživatelské rozhraní.
- **Node-RED** – centrální řídicí logika, rozhodovací algoritmy, správa povelů, bezpečnostní kontroly a diagnostika.
- **ESPHome** – lokální ovládání relé, měření teploty, evidence provozních statistik a nezávislý komunikační Watchdog.

### Základní filozofie návrhu

Jedním z hlavních principů celého projektu je, že pokud nelze zajistit spolehlivé řízení ohřevu, musí systém směřovat do bezpečného stavu, tedy k vypnutí všech topných stupňů.

Z tohoto důvodu je zařízení s ESPHome vybaveno vlastním Watchdogem, který umožňuje vypnout všechna relé nezávisle na dostupnosti Home Assistantu a Node-RED.

Současně zůstává zachován původní mechanický termostat bojleru, který představuje další nezávislou ochrannou vrstvu.

### Účel této dokumentace

Tento repozitář popisuje architekturu celého systému, logika řízení, bezpečnostní mechanismy, technickou implementaci a postupy testování.

Dokumentace slouží nejen jako záznam mého vlastního řešení, ale také jako inspirace a technický podklad pro ostatní uživatele, kteří uvažují o vytvoření podobného systému řízení ohřevu vody s využitím fotovoltaické elektrárny.

## 2. Hlavní funkce systému

Regulátor zajišťuje automatické řízení ohřevu vody s ohledem na aktuální výrobu fotovoltaické elektrárny, stav nabití baterie a teplotu vody v bojleru.

### Řízení ohřevu

- Třístupňové řízení výkonu – 2, 4 a 6 kW.
- Denní ohřev podle aktuální výroby FVE a stavu nabití baterie.
- Noční ohřev s využitím dostupné energie z baterie.
- Dynamické přizpůsobení nočního ohřevu letnímu a zimnímu nastavení minimálního SOC baterie.
- Hystereze a časové prodlevy omezující časté spínání topných stupňů.

### Správa relé

- Výběr relé podle počtu sepnutí a provozních hodin.
- Evidence provozních statistik přímo v ESPHome s jejich uchováním po restartu.
- Postupné spínání jednotlivých topných stupňů.
- Zpětná vazba o skutečném stavu relé a kontrola provedení povelů.

### Bezpečnost a spolehlivost

- Kontrola platnosti a stáří vstupních dat.
- Ochrana proti překročení maximální teploty vody.
- Tři vzájemně se doplňující mechanismy Watchdog.
- Opakování nepotvrzených vypínacích povelů.
- Blokace ohřevu při zjištěné poruše ovládání relé.
- Automatické zotavení po výpadku komunikace s ochrannou časovou prodlevou.
- Nezávislý mechanický termostat bojleru.

### Ovládání a diagnostika

- Centrální ovládání prostřednictvím Home Assistantu.
- Ruční povolení nebo zakázání automatického ohřevu.
- Přepínání letního a zimního režimu.
- Zobrazení provozních statistik jednotlivých relé.
- Podrobná diagnostika aktuálního stavu regulátoru v Node-RED, včetně důvodů blokace ohřevu.

## 3. Hardware

Pro realizaci projektu jsem využil stávající fotovoltaickou elektrárnu a bojler, které jsem doplnil o vlastní řídicí jednotku s ESPHome.

### Použité komponenty

| Komponenta | Popis |
|---|---|
| Fotovoltaická elektrárna | SolaX s bateriovým úložištěm |
| Topná patrona | Dražice TJ 6/4", 6 kW (3 × 2 kW) |
| Řídicí jednotka | ESP8266 – D1 mini |
| Ovládací relé | 3 samostatně ovládaná relé |
| Výkonové stykače | Spínání jednotlivých topných stupňů |
| Teplotní senzor | DS18B20 |
| Mechanický termostat | Nezávislé omezení teploty vody |
| Home Assistant server | Raspberry Pi 5 |

Řídicí jednotka D1 mini společně s ovládacími relé je umístěna v krabičce na DIN liště přímo v silovém rozvaděči.

Hardwarové řešení je v provozu již několik let. Současný projekt se zaměřuje především na rozšíření logiky řízení, diagnostiky a ochranných mechanismů bez nutnosti zásadních změn stávajícího hardwaru.

### Řízení topné patrony

Topná patrona je rozdělena do tří samostatně ovládaných topných stupňů, každý o jmenovitém výkonu 2 kW.

Řídicí jednotka D1 mini ovládá prostřednictvím relé výkonové stykače, které spínají jednotlivé topné stupně. Relé řídicí jednotky tedy nespínají přímo výkonovou zátěž topné patrony.

Podle počtu sepnutých stupňů lze využít následující výkon:

| Počet aktivních stupňů | Jmenovitý výkon |
|---:|---:|
| 0 | 0 kW |
| 1 | 2 kW |
| 2 | 4 kW |
| 3 | 6 kW |

### Měření teploty a nezávislá ochrana

Pro měření teploty vody v bojleru je použit digitální teplotní senzor DS18B20 připojený přímo k řídicí jednotce.

Původní mechanický termostat zůstává funkční a může přerušit ohřev nezávisle na stavu řídicích relé, Home Assistantu nebo Node-RED.

Evidované provozní hodiny relé proto představují dobu jejich sepnutí, nikoliv skutečnou dobu odběru elektrické energie topnou patronou. Regulátor pracuje s jmenovitým výkonem jednotlivých topných stupňů, nikoliv s přímo měřeným příkonem.

## 4. Softwarové prostředí

Celý systém využívá tři vzájemně propojené platformy – Home Assistant, Node-RED a ESPHome. Každá z nich má v systému vlastní úlohu.

### Použité technologie

| Software | Úloha v systému |
|---|---|
| Home Assistant OS | Centrální platforma domácí automatizace |
| Node-RED | Logika řízení ohřevu a diagnostika |
| ESPHome | Firmware řídicí jednotky D1 mini |
| SolaX integrace | Získávání provozních dat z fotovoltaické elektrárny |
| Node-RED Companion | Propojení Node-RED s Home Assistantem |

### Home Assistant

Home Assistant slouží jako centrální integrační a vizualizační platforma. Poskytuje regulátoru potřebná provozní data a současně umožňuje uživateli sledovat a ovládat celý systém.

- Získávání aktuálního výkonu FVE a stavu nabití baterie (SOC).
- Získávání teploty vody a stavů jednotlivých relé.
- Nastavení minimálního SOC baterie.
- Přepínání letního a zimního režimu.
- Povolení nebo zakázání automatického ohřevu.
- Vizualizace provozních hodnot a statistik.

### Node-RED

Node-RED je provozován jako doplněk Home Assistantu a zajišťuje hlavní logiku řízení ohřevu.

Zpracovává vstupní data, vyhodnocuje provozní podmínky, rozhoduje o požadovaném výkonu ohřevu a vybírá jednotlivá relé. Současně zajišťuje kontrolu provedení povelů, bezpečnostní kontroly a diagnostiku.

Rozdělení logiky do samostatných funkčních bloků usnadňuje její údržbu, testování a případné další rozšiřování.

### ESPHome

ESPHome zajišťuje přímé ovládání hardwaru řídicí jednotky D1 mini.

- Ovládání tří relé.
- Měření teploty pomocí senzoru DS18B20.
- Poskytování zpětné vazby o stavu relé.
- Evidence provozních hodin a počtu sepnutí.
- Uchovávání provozních statistik v paměti zařízení.
- Lokální Watchdog pro případ ztráty komunikace s nadřazeným systémem.

Důležitou vlastností tohoto řešení je, že základní ochranná funkce ESPHome není závislá na dostupnosti Home Assistantu ani Node-RED. Při ztrátě pravidelného signálu (Heartbeat) dokáže řídicí jednotka samostatně vypnout všechna tři relé a zablokovat jejich další sepnutí do obnovení komunikace.

## 5. Architektura systému

Architektura systému je rozdělena do tří vrstev – integrační, řídicí a hardwarové. Toto rozdělení umožňuje oddělit logiku řízení od samotného ovládání topné patrony.

### Blokové schéma

<p align="center">
  <img src="images/system-architecture.png" width="650" alt="Architektura systému">
</p>

### Datové toky

| Zdroj | Cíl | Přenášené informace |
|---|---|---|
| SolaX | Home Assistant | Výkon FVE, SOC a minimální SOC baterie |
| Home Assistant | SolaX | Nastavení minimálního SOC baterie |
| Home Assistant | Node-RED | Provozní data, nastavení a stavy zařízení |
| Node-RED | Home Assistant | Řídicí povely a Heartbeat |
| Home Assistant | ESPHome | Povely ON/OFF a Heartbeat |
| ESPHome | Home Assistant | Teplota, stavy relé, provozní statistiky a stav Watchdogu |

### Princip komunikace

Node-RED nekomunikuje s řídicí jednotkou ESPHome přímo, ale prostřednictvím Home Assistantu. Ten zajišťuje předávání provozních dat, řídicích povelů a zpětné vazby.

Pro potvrzení provedení povelu regulátor využívá hlášený stav jednotlivých relé. Nejedná se však o nezávislé měření stavu výkonových stykačů nebo skutečného odběru topné patrony.

Při výpadku komunikace s nadřazeným systémem zajišťuje vypnutí relé lokální Watchdog v ESPHome. Mechanický termostat zůstává nezávislý na celé softwarové části systému.

## 6. Node-RED Flow

Node-RED představuje hlavní řídicí část celého systému. Flow je rozděleno do několika funkčních bloků, které zajišťují sběr vstupních dat, kontrolu jejich platnosti, vyhodnocení provozních podmínek a samotné ovládání relé.

### Celkový přehled flow

<p align="center">
  <img src="images/node-red-flow.png" width="650" alt="Celkové flow">
</p>


### Hlavní funkční bloky

| Funkční blok | Popis |
|---|---|
| Vstupní data | Získávání provozních hodnot a stavů entit z Home Assistantu. |
| Freshness Check | Kontrola aktuálnosti zdrojových dat v Home Assistantu. |
| Správa vstupů | Sjednocení vstupních dat a kontrola jejich platnosti a dostupnosti. |
| Safety Controller | Vyhodnocení základních bezpečnostních podmínek a případný požadavek na okamžité vypnutí ohřevu. |
| Správa stavů relé | Sledování hlášeného stavu jednotlivých relé, jejich dostupnosti a doby sepnutí či vypnutí. |
| Statistiky relé | Zpracování provozních hodin a počtu sepnutí jednotlivých relé. |
| Output Controller | Hlavní logika řízení ohřevu, výběr relé, správa povelů a zotavení po výpadku komunikace. |
| Command Router | Směrování řídicích povelů na jednotlivá relé prostřednictvím Home Assistantu. |
| Heartbeat Controller | Pravidelné odesílání signálu do ESPHome při splnění bezpečnostních podmínek. |

### Zpracování vstupních dat

Vstupní data jsou získávána kombinací pravidelného dotazování (polling) a reakce na změny stavů entit (event-driven).

Tento přístup umožňuje rychle reagovat na důležité změny a současně pravidelně ověřovat dostupnost provozních dat i v situacích, kdy se jejich hodnoty delší dobu nemění.

### Oddělení řízení a ochranných mechanismů

Při návrhu flow jsem se snažil oddělit běžnou logiku řízení ohřevu od kontroly bezpečnostních podmínek a samotného provádění povelů.

Output Controller rozhoduje o požadovaném počtu aktivních topných stupňů a výběru konkrétních relé. Současně vyhodnocuje zpětnou vazbu a kontroluje potvrzení odeslaných povelů.

Command Router následně předává jednotlivé povely do Home Assistantu.

### Diagnostika

Důležité funkční bloky jsou doplněny diagnostickými výstupy a stavovými informacemi přímo v prostředí Node-RED.

Diagnostika umožňuje sledovat zejména:

- Platnost a aktuálnost vstupních dat.
- Aktuální provozní režim regulátoru.
- Požadovaný a aktivní počet topných stupňů.
- Stav a dostupnost jednotlivých relé.
- Důvody blokace ohřevu.
- Stav ochranných mechanismů a zotavení po výpadku komunikace.

Toto rozdělení usnadňuje hledání případných problémů, testování jednotlivých částí flow a jeho další rozšiřování.

## 7. Logika řízení ohřevu

Řízení ohřevu je rozděleno do dvou základních režimů – denního a nočního. Každý režim má vlastní podmínky pro zahájení a ukončení ohřevu.

### Denní ohřev

Denní ohřev využívá aktuální výrobu fotovoltaické elektrárny v kombinaci se stavem nabití baterie (SOC).

S rostoucí výrobou FVE a stavem nabití baterie regulátor postupně zvyšuje požadovaný výkon ohřevu.

| Topný stupeň | Celkový výkon | SOC pro zapnutí | SOC pro vypnutí | Výkon FVE pro zapnutí |
|---|---:|---:|---:|---:|
| 1 | 2 kW | > 70 % | 65 % | > 1 250 W |
| 2 | 4 kW | > 75 % | 70 % | > 1 700 W |
| 3 | 6 kW | > 80 % | 75 % | > 2 000 W |

Rozdílné hodnoty SOC pro zapnutí a vypnutí vytvářejí hysterezi, která omezuje opakované spínání při malých změnách stavu nabití baterie.

Hranice výkonu FVE byly nastaveny na základě předchozích provozních zkušeností. Regulátor nepracuje výhradně s přebytky dodávanými do distribuční sítě, ale využívá také dostupnou energii z baterie.

Jednotlivé topné stupně představují požadovaný výkon ohřevu, nikoliv pevné přiřazení konkrétních relé L1, L2 a L3.

### Noční ohřev

Noční ohřev je určen pro situace, kdy během dne nedošlo k dostatečnému ohřátí vody, ale v baterii stále zbývá dostatek energie.

V tomto režimu jsou požadovány všechny tři topné stupně bez ohledu na aktuální výrobu FVE.

| Parametr | Hodnota |
|---|---:|
| Časové období | 19:00–07:00 |
| Teplota pro zahájení ohřevu | < 50 °C |
| Cílová teplota vody | 55 °C |
| Základní SOC pro zahájení ohřevu | > 65 % |
| Základní SOC pro ukončení ohřevu | ≤ 55 % |
| Požadovaný výkon ohřevu | 6 kW |

Hranice SOC se dynamicky přizpůsobují aktuálnímu nastavení minimálního SOC baterie ve střídači SolaX. Tím je zohledněn rozdílný způsob hospodaření s energií v letním a zimním období.

Podrobněji je tento mechanismus popsán v následující kapitole.

### Časové ochrany a hystereze

Pro omezení zbytečného spínání relé a krátkodobých výkyvů výkonu FVE jsou použity následující časové intervaly:

| Parametr | Hodnota |
|---|---:|
| Minimální doba sepnutí při poklesu výroby FVE | 20 minut |
| Minimální doba vypnutí relé před dalším sepnutím | 5 minut |
| Doba trvání nízkého výkonu FVE před snížením výkonu ohřevu | 10 minut |
| Prodleva mezi sepnutím jednotlivých relé | 30 sekund |

Díky těmto intervalům regulátor nereaguje okamžitě na každý krátkodobý pokles výroby, například při přechodu oblačnosti.

Postupné spínání jednotlivých relé současně omezuje skokové změny zatížení elektrické sítě a baterie.

### Priorita ochranných podmínek

Běžná logika řízení je podřízena ochranným mechanismům systému.

Při dosažení maximální teploty vody 65 °C, vypnutí hlavního vypínače automatického ohřevu nebo zjištění kritické poruchy je požadováno vypnutí všech topných stupňů bez ohledu na minimální dobu sepnutí.

Ochranné podmínky mají vždy přednost před požadavkem na ohřev.

## 8. Sezónní řízení baterie

V průběhu roku se mění způsob hospodaření s energií z fotovoltaické elektrárny. Zatímco v létě lze baterii více vybíjet, v zimním období preferuji zachování vyšší energetické rezervy.

### Letní a zimní režim

Přepínání sezónního režimu je řešeno pomocí přepínače v Home Assistantu a samostatného flow v Node-RED, které nastavuje minimální SOC baterie (MinSOC) ve střídači SolaX.

<p align="center">
  <img src="images/seasonal-battery-flow.png" width="650" alt="Sezónní přepínání min. SOC">
</p>

Aktuální hodnotu MinSOC lze kdykoliv ručně změnit podle potřeb domácnosti.

### Dynamické řízení nočního ohřevu

Regulátor pravidelně načítá aktuální hodnotu MinSOC a podle ní upravuje hranice pro zahájení a ukončení nočního ohřevu.

- **Zapnutí:** vyšší z hodnot 65 % nebo MinSOC + 12 procentních bodů.
- **Vypnutí:** vyšší z hodnot 55 % nebo MinSOC + 2 procentní body.

| Parametr | Letní režim | Zimní režim |
|---|---:|---:|
| Výchozí MinSOC baterie | 30 % | 60 % |
| SOC pro zahájení ohřevu | > 65 % | > 72 % |
| SOC pro ukončení ohřevu | ≤ 55 % | ≤ 62 % |

Při změně minimálního SOC baterie není potřeba upravovat logiku řízení ohřevu. Regulátor se automaticky přizpůsobí novému nastavení.

Dynamické hranice SOC se uplatňují pouze při nočním ohřevu. Podmínky denního ohřevu zůstávají nezměněné.

Pokud není hodnota MinSOC dostupná nebo je neplatná, regulátor noční ohřev nepovolí.

### Ovládání v Home Assistantu

Přepínač na dashboardu umožňuje změnit sezónní režim a současně zobrazuje aktuální hodnotu MinSOC baterie.

<p align="center">
  <img src="images/seasonal-battery-dashboard.png" width="350" alt="Sezónní přepínání min. SOC - dashboard">
</p>

## 9. Vyvažování zatížení relé

Při původním způsobu řízení bylo první relé využíváno výrazně častěji než ostatní. Třetí relé se spínalo pouze při dostatečně vysoké výrobě FVE a vysokém stavu nabití baterie.

Proto jsem do regulátoru doplnil dynamický výběr relé s cílem rovnoměrně rozložit jejich opotřebení a opotřebení výkonových stykačů.

### Provozní statistiky

Řídicí jednotka ESPHome eviduje pro každé relé dvě hodnoty:

- Celkový počet sepnutí.
- Celkovou dobu sepnutí (motohodiny).

Tyto hodnoty jsou pravidelně ukládány do paměti zařízení, takže zůstávají zachovány i po restartu řídicí jednotky.

### Princip výběru relé

Při požadavku na zvýšení výkonu ohřevu regulátor vybírá dostupné relé podle následujících priorit:

1. Nejnižší počet sepnutí.
2. Nejnižší počet motohodin při shodném počtu sepnutí.
3. Pevné pořadí L1, L2, L3 při shodě obou hodnot.

Při snižování výkonu je naopak upřednostněno vypnutí více využívaného relé.

### Příklad výběru

| Relé | Počet sepnutí | Motohodiny | Priorita sepnutí |
|---|---:|---:|---:|
| L1 | 150 | 120 h | 3 |
| L2 | 142 | 115 h | 2 |
| L3 | 142 | 108 h | 1 |

V tomto příkladu bude jako první upřednostněno relé L3, následně L2 a nakonec L1.

### Provozní podmínky

Regulátor nevyměňuje již sepnutá relé pouze za účelem vyrovnání provozních statistik. Výběr probíhá při změně požadovaného výkonu ohřevu a respektuje nastavené časové ochrany.

Pokud nejsou provozní statistiky dostupné nebo platné, regulátor využívá pevné pořadí relé. Samotný ohřev tak není závislý na dostupnosti těchto statistik.

Cílem není dosáhnout naprosto shodných provozních hodnot, ale dlouhodobě omezit nerovnoměrné opotřebení jednotlivých spínacích prvků.

## 10. Ochranné mechanismy

<p align="center">
  <img src="images/safety-mechanisms.png" width="650" alt="Ochranné mechanismy systému">
</p>

Při návrhu regulátoru jsem se snažil minimalizovat riziko nekontrolovaného ohřevu při výpadku komunikace, nedostupnosti provozních dat nebo poruše řídicího systému.

Ochrana je rozdělena do několika vrstev, od kontroly vstupních dat v Node-RED až po lokální Watchdog v ESPHome a mechanický termostat bojleru.

### Kontrola vstupních dat

Regulátor nekontroluje pouze platnost naměřených hodnot, ale také jejich aktuálnost. Samotná dostupnost entity v Home Assistantu totiž ještě neznamená, že její hodnota odpovídá skutečnému stavu zařízení.

| Vstupní hodnota | Maximální stáří dat |
|---|---:|
| Teplota vody v bojleru | 5 minut |
| Stav nabití baterie (SOC) | 2 minuty |
| Výkon FVE | 2 minuty |

Při překročení těchto intervalů nebo při zjištění neplatné hodnoty je požadováno vypnutí ohřevu.

### Safety Controller

Safety Controller vyhodnocuje základní ochranné podmínky nezávisle na běžných požadavcích na výkon ohřevu.

Důvody pro vypnutí všech topných stupňů:

- Dosažení maximální teploty vody 65 °C.
- Neplatná nebo zastaralá vstupní data.
- Vypnutí hlavního vypínače automatického ohřevu.

Tyto podmínky mají přednost před běžnou logikou řízení a minimální dobou sepnutí relé.

### Watchdog mechanismy

Systém využívá tři vzájemně se doplňující Watchdogy.

| Watchdog | Interval | Funkce |
|---|---:|---|
| Input Watchdog | 30 sekund | Pravidelná kontrola dostupnosti, platnosti a aktuálnosti vstupních dat. |
| Command Watchdog | 5 sekund | Kontrola nepotvrzených povelů, komunikačních časových limitů a stavu regulátoru. |
| ESPHome Watchdog | 5 minut bez Heartbeatu | Lokální vypnutí všech relé a blokace jejich dalšího sepnutí. |

První dva Watchdogy jsou součástí Node-RED. Třetí je implementován přímo v řídicí jednotce ESPHome a funguje nezávisle na dostupnosti nadřazeného systému.

### Heartbeat

Node-RED odesílá prostřednictvím Home Assistantu každých 30 sekund signál Heartbeat do řídicí jednotky ESPHome, pokud jsou splněny požadované ochranné podmínky.

Pokud ESPHome neobdrží Heartbeat po dobu 5 minut:

- Vypne všechna tři relé.
- Zablokuje jejich další sepnutí.
- Čeká na obnovení Heartbeatu.

Po obnovení Heartbeatu se blokace uvolní, ale relé se automaticky nezapnou. O dalším ohřevu rozhoduje nadřazený regulátor.

Po restartu řídicí jednotky jsou všechna relé vypnutá a jejich sepnutí je blokováno do přijetí platného Heartbeatu.

### Mechanický termostat

Poslední ochrannou vrstvu představuje původní mechanický termostat bojleru, který může přerušit ohřev nezávisle na všech softwarových komponentách.

Softwarové ochrany tedy nenahrazují standardní elektrické a tepelné ochrany zařízení.

## 11. Správa povelů a zotavení po poruše

Odeslání povelu k sepnutí nebo vypnutí relé ještě neznamená, že byl povel skutečně proveden. Proto regulátor využívá zpětnou vazbu z ESPHome a kontroluje hlášený stav jednotlivých relé.

### Kontrola provedení povelů

Po odeslání povelu regulátor čeká na potvrzení požadovaného stavu relé.

| Parametr | Hodnota |
|---|---:|
| Časový limit pro potvrzení povelu | 45 sekund |
| Interval opakování nepotvrzeného vypínacího povelu | 5 sekund |
| Interval kontroly povelů (Command Watchdog) | 5 sekund |

Pokud při dostupné zpětné vazbě nedojde k potvrzení povelu ve stanoveném časovém limitu, regulátor vyhodnotí poruchu ovládání, požaduje vypnutí všech relé a zablokuje další ohřev.

### Obnovení provozu

Po restartu regulátoru nebo obnovení komunikace se systém nevrací okamžitě do běžného provozu.

Nejprve proběhne následující postup:

1. Ověření dostupnosti potřebných vstupních dat a zpětné vazby.
2. Odeslání vypínacích povelů všem třem relé.
3. Potvrzení vypnutého stavu všech relé.
4. Ochranná prodleva 5 minut.
5. Návrat do běžného režimu řízení.

Pokud během ochranné prodlevy dojde k dalšímu výpadku komunikace nebo je některé relé hlášeno jako sepnuté, proces potvrzení vypnutého stavu se zahájí znovu.

### Ruční reset poruchy

Na rozdíl od běžného výpadku komunikace vyžaduje zjištěná porucha ovládání relé ruční zásah.

Pro tento účel je v Node-RED připraven samostatný uzel **FVE – Reset Command Fault**.

Reset je umožněn pouze při potvrzeném vypnutém stavu všech relé a bez čekajících povelů. Následně regulátor znovu provede standardní postup obnovení provozu.

Cílem je zabránit nekontrolovanému opakovanému spínání při přetrvávající poruše zařízení.

## 12. Ovládání a vizualizace v Home Assistantu

Pro běžné ovládání ohřevu vody využívám jednoduchý dashboard v Home Assistantu, který zobrazuje pouze nejdůležitější provozní informace.

- Aktuální teplotu vody v bojleru.
- Stav jednotlivých topných relé L1, L2 a L3.
- Možnost vypnutí všech topných stupňů.
- Aktuální sezónní režim a nastavený minimální SOC baterie.
- Přepínač AutoZAP pro povolení nebo zakázání automatického ohřevu.
- Graf průběhu teploty vody v bojleru.

Součástí dashboardu je také ovládání oběhového čerpadla teplé užitkové vody, které však není součástí tohoto regulátoru.

## 13. Instalace a konfigurace

Řešení je navrženo pro prostředí Home Assistant, Node-RED a ESPHome. Před nasazením je nutné přizpůsobit konfiguraci konkrétnímu hardwaru, fotovoltaické elektrárně a názvům entit v Home Assistantu.

### Zdrojové soubory

| Soubor | Popis |
|---|---|
| `node-red/flow.example.json` | Hlavní flow regulátoru ohřevu vody |
| `node-red/seasonal-battery.json` | Samostatné flow pro přepínání letního a zimního režimu |
| `esphome/water-tank-relay.yaml` | Konfigurace řídicí jednotky ESPHome |

### Konfigurace ESPHome

Zveřejněná konfigurace ESPHome neobsahuje skutečné přístupové údaje ani IP adresu zařízení. Před první kompilací je nutné doplnit parametry odpovídající vlastní instalaci.

| Sekce YAML | Parametr | Popis |
|---|---|---|
| `wifi` | `ssid` | Název Wi-Fi sítě |
| `wifi` | `password` | Heslo Wi-Fi sítě |
| `wifi` | `use_address` | IP adresa nebo hostname zařízení (volitelné) |
| `ap` | `password` | Heslo záložního přístupového bodu |
| `api → encryption` | `key` | Šifrovací klíč API |
| `web_server → auth` | `username` | Uživatelské jméno webového rozhraní |
| `web_server → auth` | `password` | Heslo webového rozhraní |
| `dallas_temp` | `address` | Hardwarová adresa teplotního čidla DS18B20 |

Místa vyžadující uživatelskou konfiguraci jsou v YAML označena komentáři `# your file`, `# your IP` a `# your address`.

Přístupové údaje a šifrovací klíče ukládejte do samostatného souboru `secrets.yaml` v konfiguračním adresáři ESPHome. V konfiguraci zařízení na ně následně odkazujte pomocí `!secret` a názvu příslušného klíče.

Soubor `secrets.yaml` nesmí být součástí veřejného repozitáře.

### Zabezpečení ESPHome

Konfigurace využívá následující bezpečnostní nastavení:

- Minimální zabezpečení Wi-Fi pomocí WPA2.
- Šifrovanou komunikaci s Home Assistantem.
- Šifrované nativní OTA aktualizace.
- Webové rozhraní s Digest autentizací.
- Zakázané OTA aktualizace prostřednictvím webového rozhraní.
- Záložní Wi-Fi přístupový bod chráněný heslem.

Webové rozhraní využívá nešifrovaný protokol HTTP, proto je doporučeno omezit přístup pouze na důvěryhodnou lokální síť.

### Požadované entity v Home Assistantu

| Entita | Typ |
|---|---|
| Teplota vody v bojleru | Sensor |
| Aktuální výkon FVE | Sensor |
| Stav nabití baterie (SOC) | Sensor |
| Minimální SOC baterie | Number |
| Hlavní vypínač automatického ohřevu | Input Boolean |
| Přepínač letního a zimního režimu | Input Boolean |
| Relé L1, L2 a L3 | Switch |
| Motohodiny jednotlivých relé | Sensor |
| Počet sepnutí jednotlivých relé | Sensor |
| Stav ESPHome Watchdogu | Binary Sensor |

### Postup nasazení

1. Přizpůsobit konfiguraci ESPHome použitému hardwaru a zapojení GPIO.
2. Nahrát firmware do řídicí jednotky a připojit ji k Home Assistantu.
3. Ověřit dostupnost všech potřebných entit.
4. Vytvořit pomocné entity (Helpers) v Home Assistantu.
5. Importovat hlavní flow do Node-RED.
6. Upravit názvy entit a nastavení připojení k Home Assistantu.
7. Importovat a nakonfigurovat samostatné flow pro sezónní řízení baterie.
8. Přizpůsobit provozní parametry regulátoru vlastní instalaci.
9. Ověřit funkčnost ovládání relé a ochranných mechanismů před povolením automatického ohřevu.

### Přizpůsobení provozních parametrů

Hlavní parametry regulátoru jsou soustředěny v konfigurační části funkčního uzlu Output Controller.

Jedná se především o:

- Hranice SOC a výkonu FVE pro jednotlivé topné stupně.
- Teplotní hranice a časové období nočního ohřevu.
- Časové prodlevy a hystereze.
- Časové limity pro potvrzování povelů a zotavení po výpadku komunikace.

Při změně ochranných parametrů je nutné zohlednit také nastavení Safety Controlleru, kontroly vstupních dat a lokálního Watchdogu v ESPHome.

Výchozí hodnoty vycházejí z provozních zkušeností s mojí fotovoltaickou elektrárnou a nemusí být optimální pro každou instalaci.

### Bezpečnost při instalaci

Před zahájením automatického provozu doporučuji ověřit jednotlivé funkce nejprve bez připojené výkonové zátěže.

Zapojení výkonové části musí odpovídat platným elektrotechnickým předpisům a musí být provedeno osobou s odpovídající odbornou způsobilostí. Softwarové ochrany nenahrazují standardní elektrické a tepelné ochrany bojleru.


<p align="center">
  <img src="images/seasonal-battery-dashboard.png" width="350" alt="Dashboard">
</p>

Podrobná diagnostika regulátoru a servisní funkce jsou dostupné přímo v prostředí Node-RED.

## 14. Testování a provozní zkušenosti

Hardwarová část regulátoru je v provozu již několik let. Na základě získaných zkušeností a praktických experimentů byla postupně optimalizována logika řízení ohřevu vody s ohledem na výrobu fotovoltaické elektrárny a využití bateriového úložiště. Součástí řešení jsou také bezpečnostní mechanismy, kontrola spolehlivosti komunikace a vlastní provozní diagnostika.

### Provozní zkušenosti

Výchozí provozní parametry byly stanoveny empiricky na základě dlouhodobého pozorování a praktického testování.

Každá instalace však vyžaduje individuální odladění s ohledem na:

- Instalovaný výkon fotovoltaické elektrárny.
- Kapacitu a provozní parametry bateriového úložiště.
- Výkon jednotlivých topných stupňů.
- Objem bojleru a spotřebu teplé vody.
- Běžnou spotřebu elektrické energie v domácnosti.

Výchozí hodnoty regulátoru proto doporučuji použít jako výchozí bod a následně je postupně optimalizovat podle skutečného chování vlastní instalace.

### Testování

Jednotlivé funkční bloky byly ověřovány kombinací simulací a praktických testů v reálném prostředí. Zvýšená pozornost byla věnována zejména ochranným mechanismům, reakci na ztrátu komunikace, bezpečnému stavu relé a inicializaci systému po restartu.

Regulátor je nasazen do reálného prostředí, kde nadále probíhá dlouhodobé ověřování automatického řízení a jeho spolehlivosti.

### Možnosti dalšího rozvoje

- Dlouhodobé vyhodnocení rovnoměrného zatížení relé.
- Optimalizace provozních parametrů na základě sezónních zkušeností.
- Rozšíření vizualizace provozních statistik v Home Assistantu.
- Případné doplnění měření skutečné spotřeby elektrické energie při ohřevu vody.
