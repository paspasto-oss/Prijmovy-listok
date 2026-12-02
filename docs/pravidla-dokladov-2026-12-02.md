# Pravidlá dokladov Spektrainstall – overenie k 2. 12. 2026

Východiskový kód: main, commit 41ee956. Zmeny sú pripravené na samostatnej vetve, bez nasadenia.

## Rozlíšenie podľa skutočného prípadu

| Prípad | Správny postup |
| --- | --- |
| Zákazník odovzdá hotovosť na úhradu vydanej faktúry | PPD s číslom faktúry a skutočne prijatou sumou; pri tržbe podliehajúcej evidencii aj eKasa v režime úhrady faktúry. |
| Preúčtovanie, odpis alebo iná vnútorná operácia bez pohybu hotovosti | ID s obsahom prípadu, účastníkmi a podkladom. |
| Pôžička spoločníka prijatá do firemnej pokladnice | PPD a zmluvný podklad; označenie „interný“ nemení hotovostný charakter operácie. |
| Priamy predaj, servis alebo preddavok prijatý v hotovosti | eKasa podľa zákona a prípadný samostatný daňový doklad. Aplikácia pripraví len potvrdenie príjmu. |
| Faktúra uhradená bankovým prevodom mimo predajného miesta | Bankový doklad a spárovanie s faktúrou; nevystavovať PPD na neexistujúci príjem hotovosti. |

Interný doklad a PPD sú druhy účtovných dokladov. Povinné údaje podľa § 10 zákona č. 431/2002 Z. z. sú slovné a číselné označenie, obsah prípadu a účastníci, suma (alebo jednotková cena a množstvo), dátum vyhotovenia, odlišný dátum prípadu a podpisový záznam zodpovednej osoby, pokiaľ overenie nezabezpečuje zákonná alternatíva. Pečiatka ani suma slovom nie sú povinnými náležitosťami. Formulár ponecháva sumu slovom ako pomôcku.

## Čísla, podpisy a archív

Samostatné rady PPD/2026/0001 a ID/2026/0001 sú odporúčanie pre prehľadnosť, nie predpísaný formát. Význam radov a zodpovednosti treba zachytiť v internej smernici. Číslo sa pridelí až pri úspešnom uložení podľa roku dátumu vyhotovenia. Jedna transakcia IndexedDB zabráni duplicite medzi kartami toho istého prehliadača.

Dve kolónky zostávajú: pri PPD „Hotovosť odovzdal“ a „Hotovosť prijal / zodpovedná osoba“, pri ID „Overil / schválil“ a „Zodpovedná osoba“. Druhá interná kontrolná kolónka je organizačné rozhodnutie. Podpis zákazníka nie je univerzálnou požiadavkou § 10, má však dôkazný význam pri odovzdaní hotovosti. Pevné „Vystavil: Pastorek“ zostáva; vytlačené meno samo nie je podpis. Kresba podpisu na displeji sama nezaručuje identifikáciu podľa § 32; pre účtovníctvo zabezpečiť podpísaný papier alebo preukázateľný kontrolný postup. Uloženie a tlač sú možné aj pred podpisom na papieri.

Staré záznamy sa nemigrujú ani neprečíslujú; nemení sa názov databázy, verzia ani kľúč záznamu. Zachováva sa pôvodný rozpis DPH, čísla a rozloženie podpisov. Nové záznamy majú schemaVersion 3. Opravu uloženého dokladu riešiť nadväzujúcim opravným dokladom s odkazom na pôvodný, dátumom, osobou a preukázateľným stavom pred/po oprave podľa § 34; aplikácia taký opravný pracovný postup nezavádza.

Archív je iba v konkrétnom prehliadači na pôvodnej doméne. Nevzniká synchronizácia medzi zariadeniami, centrálne číslovanie ani automatická záloha. Pre viac pracovísk musí čísla prideľovať spoločný systém (napr. Pohoda) alebo sa musia zaviesť oddelené rady. Doklady za rok 2026 treba bežne uchovať do konca roku 2036; PDF a súvisiace podklady pravidelne odovzdávať do firemného účtovného archívu.

## DPH a eKasa

Pri úhrade bežnej už zaúčtovanej faktúry PPD dokazuje platbu, nevytvára druhé dodanie ani druhý odpočet DPH. Napríklad faktúra na 1 230 € so základom 1 000 € a daňou 230 € môže byť čiastočne uhradená 500 €: PPD potvrdí 500 € a číslo faktúry, bez nového výpočtu dane. Typické účtovanie dodávateľa v podvojnom účtovníctve je MD 211 / D 311; konkrétny účet závisí od povahy prípadu. Osobitný režim platenia dane na základe prijatia platby podľa § 68d alebo prijatie preddavku treba riešiť v účtovníctve podľa príslušných pravidiel. Úhrada proformy nie je úhradou už vyúčtovaného dodania.

„Bez rozpisu DPH“ neznamená neplatiteľstvo ani oslobodenie. Nový PPD nerozpisuje daň; ID umožní pomocný rozpis 23/19/5 % podľa uvedeného podkladu. Zmiešané sadzby, samozdanenie a iné daňové operácie spracovať v Pohode. Pri montážach Spektry medzi tuzemskými platiteľmi preveriť podmienky prenesenia daňovej povinnosti pri prácach sekcie F (§ 69 ods. 12 písm. j)); samotná voľba bez rozpisu tento režim neurčuje.

Podľa zákona č. 384/2025 Z. z. eKasa eviduje tržbu a odovzdáva zákazníkovi predpísaný doklad. § 8 ods. 2 pri úhrade faktúry vyžaduje jej číslo a zakazuje údaje o položkách a rozpis dane uvedené v písm. k) až o). Toto pravidlo je priamo pravidlom eKasy; rovnaké potlačenie rozpisu v našom PPD je návrh predchádzajúci dvojitému zaúčtovaniu. PPD nemá fiskálne identifikátory a neodosiela údaje finančnej správe, preto eKasu nenahrádza. Platí to aj pri hotovostnom inkase u zákazníka a pri firemnom odberateľovi, ak nejde o zákonnú výnimku.

Riadny predajný doklad eKasa do 400 € vrátane dane môže spĺňať podmienky zjednodušenej faktúry podľa § 74 ods. 3 písm. b). Doklad eKasa o úhrade faktúry nie je ďalšou faktúrou. Samotné doplnenie 23 % do PPD z neho nerobí úplnú faktúru: tá potrebuje aj identifikáciu odberateľa, rozsah/druh plnenia a ďalšie údaje podľa § 74. Všeobecná možnosť zjednodušenej faktúry do 100 € podľa písm. a) neodstraňuje povinnosť eKasy.

Hotovostné ceny sa zaokrúhľujú na 5 centov bez zmeny dane. Zadáva sa už skutočne prijatá suma; rozdiel oproti faktúre spracuje účtovníctvo. Pri inom finančnom príjme sa cenové zaokrúhľovanie automaticky neuplatní. Formulár nepodporuje príjem nad 5 000 €. Pri zákonnom limite sa posudzuje celý právny vzťah, nie iba jednotlivá splátka; taký súčet aplikácia nevie overiť.

## Overenie a prevzatie

Regresné testy: otvoriť `tests/browser.html` cez statický HTTP server z koreňa repozitára. Používajú náhodne pomenovanú testovaciu databázu a dva dokumenty aplikácie, bez zásahu do produkčného archívu. Overujú validáciu, režimy DPH, referencie, súbežné číslovanie, chybu zápisu, nový rok, staré záznamy, tlač a podpisové role. Tlačové testy kontrolujú geometriu cez rovnaké CSS aktivované na obrazovke; výsledné PDF z konkrétnej tlačiarne treba skontrolovať pri prevzatí. Pred nasadením zachovať pôvodnú doménu aplikácie a zálohovať účtovné výstupy.

## Oficiálne podklady

- [Zákon o účtovníctve, znenie účinné 1. 6. – 31. 12. 2026, § 10, 32, 34, 35](https://static.slov-lex.sk/static/SK/ZZ/2002/431/20260601.html)
- [Finančná správa: náležitosti a číslovanie účtovných dokladov](https://podpora.financnasprava.sk/029497-Účtovný-doklad-obsah-vyhotovenie)
- [Zákon o DPH, znenie na rok 2026, § 19, 68d, 69, 74](https://static.slov-lex.sk/static/SK/ZZ/2004/222/20260101.html)
- [Zákon o evidencii tržieb, aktuálne znenie od 28. 2. 2026, § 2, 3, 8, 9](https://static.slov-lex.sk/static/SK/ZZ/2025/384/20260228.html)
- [Finančná správa: aktuálne otázky evidencie tržieb](https://www.financnasprava.sk/sk/aktualne-dan-clo/faq/zakon-o-evidencii-trzieb)
- [Finančná správa: obmedzenie hotovostných platieb od 1. 1. 2026](https://www.financnasprava.sk/sk/podnikatelia/dane/platby-v-hotovosti)
- [MF SR: zaokrúhľovanie hotovosti, najmä otázky 15–16](https://www.mfsr.sk/sk/media/tlacove-spravy/zaokruhlovanie-minci-od-1-7-2022.html?forceBrowserDetector=blind)
