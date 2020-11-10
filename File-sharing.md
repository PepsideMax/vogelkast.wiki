
OwnCloud is gemaakt om serveronafhankelijke online opslagruimte aan te bieden, wat in ons geval zeer goed van pas komt aangezien we geen internet verbinding hebben op onze pi eenmaal deze geïnstalleerd is in het bos. Om owncloud apart te installeren kan je het volgende bestand gebruiken [link](https://github.com/PepsideMax/owncloud).

***

# voor installatie
Voor u dit kan uitvoeren moet u eerst in het bestand config.php het nummer op lijn 8 (10.32.4.103) aanpassen naar uw eigen ip adres (`hostname -I`). Onthoud dit ip adres voor later. Voor u dan het bestand kan uitvoeren, moet u nog `sudo chmod 755 owncloud.sh` doen. Hierna voeren we dan het bestand uit (om het uit te voeren `./owncloud.sh`).

***
# na installatie 
Na installatie moet u met een ander toestel op hetzelfde netwerk naar het ip adres surfen dat u daarnet ingesteld hebt en zult u op de owncloud pagina terechtkomen. hier maakt u dan een account op aan. Dit zal even duren, maar eenmaal dat het is aangemaakt, kan u zich inloggen en komt u op het overzichtsscherm terecht. Hier in de rechterbovenhoek staat de gekozen gebruikersnaam, na hier op te klikken kan u naar instellingen navigeren. In instellingen klikt u op storage. Hier staat dan addstorage. Door hier op te klikken en local te selecteren, kan u gekozen mappen vanop het systeem toevoegen door de path hier naartoe toe te voegen. 
![owncloud settings](https://github.com/PepsideMax/vogelkast/blob/main/Settings%20-%20ownCloud.png)