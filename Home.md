#  XML SEARCH WEATHER
### STRUMENTI UTLIZZATI:
* **NetBeans:** ambiente di sviluppo del programma.
* **URL reading:** utilizzato per la lettura di un' indirizzo URL.
* **XPath:** utilizzato per estrarre informazioni dal documento XML. Principalmente latitudine, longitudine, temperature.
* **XML:** ricevimento di dati da * parte del web di questo tipo.

### SERVIZI UTILIZZATI:
* **Google GeoCode:** utilizzato per ricavare le coordinate e l'indirizzo scelto.
* **OpenWeatherMap:** utilizzato per scaricare le informazioni inerenti alle previsioni del tempo.

### COME FUNZIONA IL PROGRAMMA?
Una volta stabilita la connessione via proxy, verifico d essermi collegato correttamente al servizio GeoCode di Google tramte la URL reading. Stabilita questa connessione creo l' XPath in modo da scorrere il documento XML ricevuto dal servizio, con compito di estrarre le coordinate che mi saranno utili successivamente.
Avendo ricevuto la latitudine e la longitudine posso richiedere un secondo collegamento ad un'altro servizio, OpenWeatherMap, il quale mi permette di ricevere, sempre in formato XML, le informazioni inerenti alle previsioni del tempo. Dopo aver ricavato tutte queste informazioni, nel main, bisognerà semplicemente creare una connessione, successivamente creare un oggetto di tipo luogo dove andrà ad interrogare il GeoCode, ed infine un altro oggetto di tipo meteo dove andrà ad interrogare il OpenWeather.

### PROBLEMI RISCONTRATI:
* Problemi rispetto alla connessione con il proxy
* Corretta connessione ai servizi


