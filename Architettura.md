Il progetto JAMP nasce dall'idea di voler realizzare un sistema completo per la creazione di applicazioni WEB ovvero applicazioni in grado di gestire dati, creare report, visualizzare grafici. La struttura modulare di JAMP è permette future e facili integrazioni senza che esse alterino la sua architettura.  
Per capire meglio la sua struttura identifichiamo i tre macro blocchi:
* _Core_: E' il framework, costituito da un insieme di classi php e javascript.
* I _datasource_: Collezione di classi PHP create ognuna con lo scopo di gestire una determinata fonte di dati(mysql, xml, filesystem, ssh, ftp, record, csv, ecc). Ogni classe contiene i metodi ed eventi in grado di leggere, modificare, inserire ed eliminare dati.
* _Oggetto_: Gli oggetti sono gli elementi che compongono una pagina, essi si suddividono in "elementari" quando implementati attraverso semplici tag HTML ed oggetti "complessi" perchè tradotti in strutture maggiormente elaborate ossia più tag HTML, funzioni javascript, fogli di stile. I tag XML "elementari" si riconoscono facilmente perché chiamati con lo stesso nome del corrispettivo tag HTML. Gli oggetti vanno specificati all'interno del file sorgente XML tramite appositi tag./In alternativa è possibile istanziare gli oggetti direttamente dalla pagina sorgente PHP avendo così accesso alle proprietà e metodi pubblici della classe stessa. Ogni tag è identificato da un idtag univoco è da un attributo typeobj che identifica il tipo di oggetto

```<idtag typeobj="..." attr1="..." attr2="..." .... attrn="..." />```

## STRUTTURA PAGINA WEB

ogni pagina è composta da due files:
* Sorgente PHP: E' il file da richiamare in esso i riferimenti minimi necessari al funzionamento del framework e l'inclusione del file XML contenete la struttura della pagina, in essa può essere inserito anche l'eventuale codice aggiuntivo PHP o javascript necessario per personalizzare il funzionamento dell'applicazione.
``` 
    <?php
    require_once("./../../class/system.class.php");
    $system = new ClsSystem(true);
    $xml   = new ClsXML("source.xml");
    $event = new ClsEvent($xml);
    $event->managerRequest();
    ?>
``` 
* Sorgente XML: Contiene la struttura della pagina intesa come l'insieme degli oggetti da instanziare, gli oggetti si suddividono in "semplici" perchè implementetati attraverso semplici tag HTML con uguali proprietà ed eventi e oggetti "complessi" perchè tradotti in strutture maggiormente elaborate ossia più tag HTML, funzioni javascript, PHP, fogli di stile.
``` 
    <?xml version="1.0" encoding="utf-8"?>
    <jamp>
    <page typeobj="page" loaddata="true">
    ....
    ....
    </page>
    </jamp>
```

## GENERAZIONE DELLA PAGINA WEB NEL BROWSER
La creazione di una pagina avviene in due fasi:

1. Fase) Il framework istanzia la classe ClsXML la quale ha il compito di leggere la struttura DOM del file sorgente XML e tradurla in un equivalente struttura formata dalle istanze delle relative classi. Successivamente verranno richiamati i metodi necessari a generare il codice di uscita(HTML o PDF o TXT o ecc).

2. Fase) JAMP effettua una richiesta asincrona per il recupero dei dati, il compito di interfacciamento con le fonti di dati e restituizione dei dati in un formato XML standard è svolto dai datasource.