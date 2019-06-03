Welcome to the APPLICAZIONEESAME wiki!

RunAppNapoli e' un app sviluppata da Matteo Caiazzo,Riccardo Bracale e Francesca Costantino avente lo scopo di fornire informazioni utili agli appassionati di Running della citta di Napoli.

L'app e' composta di 6 activity e 3 classi utilizzate come supporto per le suddette activity.

**ACTIVITY MAIN**

La main activity dell'app e' composta da una classe MainActivity che ha due compiti principali:

1)Gestire i dati necessari alla visualizzazione dei dati metereologici (Temperatura,Umidita' e Pressione).

*I dati vengono ottenuti effettuando una richiesta HTTP al sito OPEN WEATHER MAP che, previa creazione di una API KEY ad hoc, ci fornisce aggiornamenti orari sulle condizioni meteo della citta' scelta.Per creare una socket con OPEN WEATHER MAP e' stato necessario includere nel MANIFEST dell'applicazione l'abilitazione dei permessi "INTERNET" e "ACCESS_NETWORK_STATE".Dopo aver selezionato la citta' di cui si vuole conoscere le condizioni meteo (La citta' predefinita e' Napoli), la classe DownloadWeather effettua una GET verso l'url "http://api.openweathermap.org/data/2.5/weather?q=" + args[0] + "&units=metric&appid="+ OPEN_WEATHER_MAP_API). Se la richiesta va a buon fine, viene creato un file JSON contenente le informazioni richieste. I campi del file JSON vengono poi elaborati e visualizzati dai metodi SetText

2)Passare all'activity Home attraverso il button START.Il passaggio all'activity Home viene effettuato utilizzando un listener relativo al bottone start e sfruttando il meccanismo degli Intent

