# Voor installatie 

eert moeten we er voor zorgen dat de camera module gebruikt mag worden door de pi dit doen we in de raspi-config (sudo reaspi-config) in interfacing options staat als eerst camera dit moet naar enabled gezet worden.

dan passen we picture.py aan om de opgenomen video's in de zelf verkozen map te krijgen dit moet door de lijn 

`    camera.start_recording('/mnt/USBdrive/movie%s.h264' %dt_string)  `

/mnt/USBdrive/ aan te passen naar een andere map die u zelf verkiest om de videos in te zetten.
om een eigen naam en wachtwoord te geven aan het gemaakte wifi netwerk kan u in de hostapd.conf door het gene dat achter ssid en wpa_passphrase staat aan te passen. 
dan voor u het besand oneklick.sh kan uitvoeren moeten we eerst deze de rechten geven met het volgende commando

`    sudo chmod 755 oneklick.sh  `

Na dit te doen gewoon ./onklick.sh en dan word het bestand uitgevoerd 
# Na installatie 
Mls het programma eenmaal is afgerond moet u eerst terug met u pi verbinden deze zal tussen de wifi netwerken staan als vogelhuis of de zelf ingestelde naam met dan als wachtwoord steenuiltje. 

Na verbinding te maken kan u in de internet browser zoeken naar de site 192.168.69.1 hier maakt u dan een account op aan dit zal even duren om aan te maken maar eenmaal dat het is aangmaakt. Kan u zich inloggen en komt u op het overzichtsscherm terecht hier in de rechter boven hoek staat de gekozen gebruikersnaam na hier op te klikken kan u naar instellingen navigeren. In instellingen klikt u op storage. Hier staat dan addstorage door hier op te klikken en local te selecteren kan u gekozen mappen vanop het systeem toevoegen door de path hier naartoe toe te voegen. 
![owncloud settings](https://github.com/PepsideMax/vogelkast/blob/main/Settings%20-%20ownCloud.png)