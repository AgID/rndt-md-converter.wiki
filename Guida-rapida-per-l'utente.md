**RNDT metadata converter** consente di interrogare un catalogo CSW ed estrarre i metadati trasformati da un profilo di metadati ad un altro, purchè basati entrambi sullo Standard ISO TS 19139.

In Italia, dal profilo precedente definito con il Decreto 10/11/2011 al nuovo profilo dei metadati RNDT 2.0.

La trasformazione permette ad una PA di ottenere i propri metadati conformi alle nuove regole e, nel caso di qualche informazione mancante, valutare le ulteriori modifiche necessarie da apportare per adeguarli al nuovo profilo.

## Uso dell'applicazione

L'applicazione presenta la seguente pagina iniziale:

<p align="center">
  <img width="633" height="618" alt="rndt-md-converter-homepage" src="https://github.com/AgID/rndt-md-converter/blob/master/images/converter-homepage.png">
</p>

I 3 campi di input sono tutti obbligatori e vanno così compilati:

- _Organizzazione_: il nome della PA di cui si vogliono estrarre i metadati.
- _Numero record richiesti_: numero dei record che si vogliono trasformare. Il numero massimo è 100.
- _Numero primo record_: il record da cui partire per l'interrogazione. Ad esempio, per avere i record dal 101 al 150, si possono richiedere 50 record a partire dal numero 101.

Una volta impostati i parametri si può cliccare sul bottone **TRASFORMA**.

Appare quindi la seguente schermata:


<p align="center">
  <img width="786" height="129" alt="rndt-md-converter-output" src="https://github.com/AgID/rndt-md-converter/blob/master/images/converter-output.png">
</p>

Cliccando su **NUOVA RICHIESTA** si ritorna alla pagina iniziale per inserire una nuova richiesta.

Cliccando su **DOWNLOAD** viene richiesto di scaricare un file zip con nome

_&lt;data&gt; &lt;ora&gt;\_&lt;nome amministrazione&gt;.zip_

Il file zip, che rappresenta l'output della trasformazione, contiene i seguenti files:

- _ReadMe.txt_: un file di testo riassuntivo del contenuto dello zip;
- _CSWResponseOLD.xml_: la risposta CSW basata sui parametri della richiesta (amministrazione responsabile, numero record iniziale e numero record totali) secondo il profilo RNDT di cui al Decreto 2011 / INSPIRE v.1.3;
- _CSWResponseNEW.xml_: la risposta CSW basata sul nuovo profilo (ovvero la risposta CSW CSWResponseOLD.xml trasformata attraverso lo script XSLT);
- _MetadataRecords.zip_: un file zip che contiene i singoli record trasformati e salvati separatamente. I record sono identificati con un numero progressivo.