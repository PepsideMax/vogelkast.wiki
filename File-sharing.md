
ownCloud is gemaakt om serveronafhankelijke online opslagruimte aan te bieden wat in ons geval zeer goed van pas komt aangezien we geen internet verbinding hebben op onze pi eenmaal deze geïnstalleerd is in het bos. om owncloud te installeren kan je of het volgende bestand gebruiken **link**.

***

# voor installatie
voor u dit kan uitvoeren moet u wel eerst in het bestand config.php het nummer op lijn 8 (10.32.4.103) aanpassen naar u eigen ip adres (`hostname -I`)(schrijf dit ook ergens op). Voor u dan het bestand kan uitvoeren moet u nog `sudo chmod 755 owncloud.sh` doen en dan wachter tot het geïnstalleerd is. (om het uit te voeren `./owncloud.sh`).

***
# na installatie 
Dan moet u met een ander toestel op hetzelfde netwerk naar het ip adres surfen dat u daar net ingesteld heb en zult u op de owncloud pagina terecht komen. hier maakt u dan een account op aan dit zal even duren om aan te maken maar eenmaal dat het is aangmaakt. Kan u zich inloggen en komt u op het overzichtsscherm terecht hier in de rechter boven hoek staat de gekozen gebruikersnaam na hier op te klikken kan u naar instellingen navigeren. In instellingen klikt u op storage. Hier staat dan addstorage door hier op te klikken en local te selecteren kan u gekozen mappen vanop het systeem toevoegen door de path hier naartoe toe te voegen. 
![owncloud settings](https://github.com/PepsideMax/vogelkast/blob/main/Settings%20-%20ownCloud.png)