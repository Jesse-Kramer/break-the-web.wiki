## Reddit.com
### Performance test & Internet snelheid

### Afbeeldingen

### Custom fonts/Icon fonts

### Kleur & kleurenblindheid

### Muis/Trackpad

### JavaScript (volledig) (Jesse)
Hoe kan ik dit testen: Via de inspect settings in Chrome kun je JavaScript uitzetten.

**Problemen:**
- Header werkt niet
- Images laden niet
- Eigenlijk alles werkt niet

**Oplossingen:**
- Reddit draait voor een heel groot deel op JavaScript. Hierdoor zie je nu dat dit gewoon niet werkt. Ze hadden de website via Progressive Enhancement moeten bouwen.

### Content/Ad blockers (Jesse)
Hoe kan ik dit testen: Installeer een ad blocker en content blocker.

**Problemen:**
- Ik ervaar eigenlijk geen problemen, naast dat de advertenties weg zijn.

**Oplossingen:**
- x

## Medium
### Performance test & Internet snelheid

### Afbeeldingen

### Custom fonts/Icon fonts

### Kleur & kleurenblindheid

### Muis/Trackpad

### JavaScript (volledig) (Jesse)
Hoe kan ik dit testen: Via de inspect settings in Chrome kun je JavaScript uitzetten.

**Problemen:**
- De buttons "Get started" & "Start reading" werken niet.
- Alle micro-interacties zoals liken, saven etc. werken niet.

**Oplossingen:**
- Leuk dat de buttons normaal een popup effect geven maar laat dit eerst werken met normale HTML/css en voeg daarna JavaScript toe als de gebruiker dit aan heeft staan.
- Micro-interacties hadden ook PE gemaakt moeten worden.

### Content/Ad blockers (Jesse)
Hoe kan ik dit testen: Installeer een ad blocker.

**Problemen:**
-  Ik ervaar geen problemen.

**Oplossingen:**
- x

## Nos.nl
### Performance test & Internet snelheid
**Desktop**
> Lighthouse & Performance
<img width='418' alt='Lighthouse test on Desktop' src='https://github.com/Jesse-Kramer/break-the-web/assets/91184609/570d5cdf-d7bc-4371-9efd-ed8e7ec78302'>

> Metric
<img width='418' alt='Metric on Mobile' src='https://github.com/Jesse-Kramer/break-the-web/assets/91184609/d7e48544-dac9-4a95-ade4-4c55cb814943'>

> Diagnostics
<img width='418' alt='Diagnostics test on Mobile' src='https://github.com/Jesse-Kramer/break-the-web/assets/91184609/3da766d5-c646-438f-9f8c-2a201e0643c0'>

#### Kansen en Diagnostiek:
- **Ongebruikte JavaScript verminderen**: Er kan 781 KiB worden bespaard. Minder ongebruikte code betekent een snellere laadtijd.
- **Afbeeldingen in modernere formaten serveren**: Mogelijke besparingen van 1,358 KiB. Bijvoorbeeld door minder grootte afbeeldingen te gebruiken. 
- **Vermijd een te grote DOM**: 2,303 elementen lijken te veel te zijn. Je kan minder elementen gebruiken.
- **Hoofdthread werk minimaliseren**: 2.3 s is veel. Minder werk voor de hoofdthread betekent een snellere interactie.
- **Vermijd enorme netwerkbelasting**: De totale grootte was 3,644 KiB. Minder grootte bronnen en afbeeldingen gebruiken.

**Mobile**
> Lighthouse
<img width='418' alt='Lighthouse test on Mobile' src='https://github.com/Jesse-Kramer/break-the-web/assets/91184609/dabee2b6-9718-4ef2-a7a2-7a661ff9c6bb'>

> Metric
<img width='418' alt='Metric on Mobile' src='https://github.com/Jesse-Kramer/break-the-web/assets/91184609/c26d49fa-c5bc-4966-b5e3-9ec339d1769a'>

> Diagnostics
<img width='418' alt='Diagnostics test on Mobile' src='https://github.com/Jesse-Kramer/break-the-web/assets/91184609/dc91c40d-5658-47fa-8da7-4dada1bdb54a'>

#### Kansen en Diagnostiek:
- Veel van dezelfde punten als desktop, zoals het verminderen van ongebruikte JavaScript en het verminderen afbeeldingen.
- Mobiel heeft wel hogere waarden voor laadtijden en blokkeringstijden, wat kan worden verbeterd door de algemene prestatieproblemen aan te pakken.

### Afbeeldingen

### Custom fonts/Icon fonts

### Kleur & kleurenblindheid

### Muis/Trackpad

### JavaScript (volledig) (Jesse)
Hoe kan ik dit testen: Via de inspect settings in Chrome kun je JavaScript uitzetten.

**Problemen:**
- Het dropdown menu van de header werkt niet meer.
- De 3 puntjes in het menu werkt niet meer.

Voor de rest lijkt alles wel te werken.

**Oplossingen:**
- Er is door die dropdown geen werkende navigatie. Eventueel een pagina waar je de opties nogsteeds kan zien maar dan dus apart op een pagina.
- Het zelfde geldt eigenlijk voor de 3 puntjes in het menu. Als JavaScript uit zet link dan naar een aparte pagina.

### Content/Ad blockers (Jesse)
Hoe kan ik dit testen: Installeer een ad blocker en content blocker

**Problemen:**
- Ik ervaar geen problemen.

**Oplossingen:**
- x
