# WCAG analyse van Gaiazoo Kerkrade
> 24 oktober 2022

Voor het thema toegankelijk gingen we aan de slag met de vinden van slecht scorende websites. Na het zoeken van tientallen websites met een score tussen de 65 & 100% vond ik de website van Gaiazoo in Kerkrade. Met een score van 54% was dit de laagste van het rijtje.<br>
Dit zijn de drie grootste fouten:<br>

<img width="1440" alt="Schermafbeelding 2022-10-24 om 12 08 29" src="https://user-images.githubusercontent.com/89298385/200198495-03ed8e8b-6a37-4a05-8e6c-07961f8b4804.png"><br>
Alle favicons met tabbladen van alle 30 webistes die ik onderzocht op toegankelijkheid.<br><br>

<img width="1440" alt="Schermafbeelding 2022-10-24 om 10 45 22" src="https://user-images.githubusercontent.com/89298385/197499393-6f753f10-bdb0-4c18-bc40-bcc0825ca81f.png">
<br><br>

## Foutmeldingen

### Namen & labels
Nadat ik de website had geanalyseerd, onderzocht ik de foutmeldingen.<br>
De eerste bug was het feit dat alle social media buttons geen alternatieve tekst hebben. Ook bevat de website in de HTML code geen semantiek. Een vrij essentieel onderdeel binnen het frontend development van nu.
<br><br>
<img width="120" alt="Schermafbeelding 2022-10-24 om 12 30 20" src="https://user-images.githubusercontent.com/89298385/197507142-8969702c-eb3f-4f95-9746-f8cdfe1d951f.png">
<img width="540" alt="Schermafbeelding 2022-10-24 om 13 24 19" src="https://user-images.githubusercontent.com/89298385/197515133-b44d3508-9200-48ea-bc31-2152bc8b43dd.png">
<br><br>
Ook gaf Lighthouse aan dat de formulierelementen geen bijbehorende labels hebben.
Labels zorgen ervoor dat formulieropties juist worden aangekondigd door hulptechnologieën, zoals schermlezers. Aldus Lighthouse.<br>
<img width="240" alt="Schermafbeelding 2022-10-24 om 13 34 21" src="https://user-images.githubusercontent.com/89298385/197517050-100d19fc-a457-4676-8d76-1156d808f02b.png">


### Contrast
Contrast is een cruciaal onderdeel voor de toegankelijkheid van webpagina's. Om het voor iedereen goed te laten weergeven, moet het contrast tussen twee elementen groot genoeg zijn om op te vallen. Bij de website van Gaiazoo ontbreekt die contrast kloof en word dat in Lighthouse aangegeven.<br>
<img width="240" alt="Schermafbeelding 2022-10-24 om 14 14 31" src="https://user-images.githubusercontent.com/89298385/197523474-76fb2438-3cdb-4de6-9ed3-35e0cc4c9aa0.png">


### Internationalisering & Lokalisatie
Voor een website als Gaiazoo op de grens met Duitsland en met het bezit van vier sitemaps in het Engels, Duits en Frans zou men denken dat de HTML en de taal daarop staat ingesteld. Niets is minder waar. De html bevat geen `lang` waardoor de website niet gelokaliseerd kan worden.<br>
<img width="240" alt="Schermafbeelding 2022-10-24 om 14 12 54" src="https://user-images.githubusercontent.com/89298385/197522862-217433b2-69b8-4018-9547-aa712d4e8169.png">

## Besturing
Om door de website heen te bewegen besloot ik door middel van mijn toetsenbord de tab knop te gebruiken.
Midden op de pagina staan drie hoofdcatergorieën om te navigeren. Wanneer ik doormiddel van tab bewoog was ik op een gegeven moment mijn cursor kwijt. Het bleek dat die in een dropdown menu verstopt zat. 
<br><br>
<img width="960" alt="Schermafbeelding 2022-10-26 om 10 25 09" src="https://user-images.githubusercontent.com/89298385/197975271-91640a3a-81f8-4eae-be5c-4f16a3fc34a8.png"><br>
<img width="960" alt="Schermafbeelding 2022-10-26 om 10 25 26" src="https://user-images.githubusercontent.com/89298385/197975290-02f41c7c-d315-4f31-a643-09cc5b50d160.png">

## Bron 
[2022_10_24-lighthouse-rapport-gaiazoo.pdf](https://github.com/Stefan-Espant/all-human-wcag-audit/files/9851080/2022_10_24-lighthouse-rapport-gaiazoo.pdf)




