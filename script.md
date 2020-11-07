# Voor installatie 

passen we picture.py aan om de opgenomen video's in de zelf verkozen map te krijgen dit moet door de lijn 
    camera.start_recording('/mnt/USBdrive/movie%s.h264' %dt_string)  
/mnt/USBdrive/ aan te passen naar een andere map die u zelf verkiest om de videos in te zetten.
om een eigen naam en wachtwoord te geven aan het gemaakte wifi netwerk kan u in de hostapd.conf door het gene dat achter ssid en wpa_passphrase staat aan te passen. 
dan voor u het besand oneklick.sh kan uitvoeren moeten we eerst deze de rechten geven met het volgende commando
    sudo chmod 755 oneklick.sh  
na dit te doen gewoon ./onklick.sh en dan word het bestand uitgevoerd 
# Na installatie 
moet u eerst terug met u pi verbinden (indien u ssh gebruikt) 