## _Projekt do značkovacích jazyků - Převod DTD na XML schema_
***

### Zadání:
Cílem projektu je vygenerovat odpovídající XML schema k existujícímu DTD. Výsledný nástroj bude schopen konvertovat existující XML soubory, které obsahují reference DTD (jak inline tak externí DTD) na ekvivalenty, které jsou validování pomocí XSD. To znamená, že uživatel jako vstup pro vaši konzolovou aplikaci zadá název XML souboru. Váš nástroj nalezne příslušné DTD, převede ho na XSD, následně nahradí v XML souboru DTD referenci za referenci na XSD. Pro řešení využíjte výhradně JDK. Předpokládejte, že vstupní DTD je vždy validní a správné. Projekt musí být jednotkově testován.

### Vývojáři:
* Markéta Umlaufová - práce se soubory, wiki administrátor
* Patrik Novák - parsování DTD, team leader
* Jan Křenek - tvorba XML Schematu
* Martin Golomb - unit testing


### Vedoucí projektu:
RNDr. Filip Nguyen

### Návrh aplikace:
![](http://i.imgur.com/Gg5dtZR.png)