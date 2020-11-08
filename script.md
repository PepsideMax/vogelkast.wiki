# Voor installatie 

Eerst moeten we ervoor zorgen dat de cameramodule gebruikt mag worden door de pi. Dit doen we in de raspi-config (sudo raspi-config). In interfacing options staat als eerste camera. Dit moet naar enabled gezet worden.

Dan passen we picture.py aan om de opgenomen video's in de zelfverkozen map te krijgen. Dit doen we door de lijn 

`    camera.start_recording('/mnt/USBdrive/movie%s.h264' %dt_string)  `

/mnt/USBdrive/ aan te passen naar een andere map naar keuze.
Om een eigen naam en wachtwoord te geven aan het gemaakte wifi netwerk kan u in de hostapd.conf door hetgene dat achter ssid en wpa_passphrase staat, aan te passen. 
Vooraleer u het bestand oneklick.sh kan uitvoeren, moeten we het eerst de rechten geven met het volgende commando

`    sudo chmod 755 oneklick.sh  `

Na dit te doen gewoon ./onklick.sh en dan wordt het bestand uitgevoerd. 

# Na installatie 
Eenmaal het programma is afgerond, moet u eerst terug met uw pi verbinden. Deze zal tussen de wifinetwerken staan als 'vogelhuis' of met de zelf ingestelde naam met als wachtwoord 'steenuiltje' of een zelfgekozen wachtwoord. 

Na verbinding te maken kan u in de internetbrowser zoeken naar de site 192.168.69.1. Hier maakt u dan een account op aan. Dit zal even duren maar eenmaal dat het is aangemaakt, kan u zich inloggen en komt u op het overzichtsscherm terecht. Hier in de rechterbovenhoek staat de gekozen gebruikersnaam. Nadat u hier op geklikt heeft, kan u naar instellingen navigeren. In instellingen klikt u op storage. Hier staat dan addstorage. Door hier op te klikken en local te selecteren kan u gekozen mappen vanop het systeem toevoegen door de path hier naartoe toe te voegen. 
![owncloud settings](https://github.com/PepsideMax/vogelkast/blob/main/Settings%20-%20ownCloud.png)