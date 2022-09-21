REM REM-sanalla aloitetaan komentojonossa kommenttirivi
REM Komentojonot ovat bat- tai cmd-päätteisiä tiedostoja

REM Logon scriptit sijaitsevar Domain Controller-koneilla
REM NetLogon jaossa (\\KoneennimiTaiIp\netlogon)
REM Oikea hakemisto kiintolevylle on
REM c:\windows\sysvol\sysvol\"domain"\scrpits

REM Katkaisee kaikki olemassa olevat
REM yhteydet verkkoresursseihin

net use * /D /Y

REM Luo käyttäjälle verkoasemat p, k, n, x
REM %username% muuttuja, korvautuu käyttäjätunnuksella
REM Verkkoasemat sijaitsevat palvelimilla dc0 ja srv0
REM aseman kohteen syntaksi \\palvelin\jako\hakemisto



REM Liittää koneen paikallisen lpt1-portin verkkojakoon (tulostin)

net use lpt1: \\dc0\hplaserj

REM Avaa käyttäjälle muistion ja siihen palvelimelta
REM viesti.txt-tiedoston

notepad \\dc0\netlogon\viesti.txt

REM Lisää käyttäjälle tulostimen

rundll32 printui.dll,PrintUIEntry /in /n \\telesrv00\hplaserj

REM Tekee edellä lisätystä tulostimesta käyttäjän oletus tulostimen

rundll32 printui.dll,PrintUIEntry /y /n \\telesrv00\hplaserj

REM Kopioi c:\hakemisto -kansion sisällön palvelimelle dc0
REM varmistus-jaon alle kone1-kansioon alihakemistoineen

xcopy c:\hakemisto \\dc0\varmistus\kone1 /S /E

REM Muuten sama, mutta kopioidaan vain muuttuneet tiedostot
xcopy c:\hakemisto \\dc0\varmistus\kone1 /S /E /M


REM Sama Robocopy-komennolla (/MIR hakemistot "peilataan", sisältö identtinen
REM kopioinnin jälkeen

robocopy c:\hakemisto \\dc0\varmistus\kone1 /MIR

REM Kopiointia yritetään max 3 kertaa, uusi yritys 10 sekunnin välein
robocopy c:\hakemisto \\dc0\varmistus\kone1 /MIR /R:3 /W:10

REM Kopioidaan alihakemistoineen, ei peilata (poistettuja tiedostoja ei poisteta kohteesta)
robocopy c:\hakemisto \\dc0\varmistus\kone1 /S /E


REM Lisää käyttäjän rekisteriasetuksiin selain.reg-tiedostoon tallennetut asetukset
REM /s tarkoittaa silent (hiljaista) lisäystä, josta käyttäjälle ei tule ilmoitusta

regedit /s \\dc0\netlogon\selain.reg

REM Pysäytetään komentojonon ajo, jää odottamaan näppäimen painallusta


net use p: \\dc0\palkat
net use k: \\srv0\koti\%username%
net use m: \\dc0\mallipohjat
net use y: \\srv0\asiakirjat
net use X: \\10.10.10.10\asiakirjat
net use z: \\srv0.firma.intra\asiakirjat

REM Muuttujia
REM Muuttujien arvon saa näkyviin komentokehoitteessa
REM seuraavasti: echo %username%

%username%	Tunnus jolla koneelle kirjaudutaan / ollaan kirjauduttu
%computername%  Koneen nimi, jolla käyttäjä on / joka on käynnissä
%systemdrive%	Asema, jonne Windows asennettu
%windir%	asema:\Hakemisto jonne Windows asennettu
%userprofile%	Käyttäjän profiilin kansio