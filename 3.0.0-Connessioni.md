# CONNESSIONI DATASOURCE
JAMP può interagire con diversi tipi di strutture dati come database, filesystem, file xml, tracciati record, LDAP e altre che verranno sviluppate. Indipendetemente dal tipo di connessione i parametri si impostano all'interno del file _conf/conf.inc.php  _
Il file è così composto:
```
<?php
die();  
// name|dsengine|dshost[@schema]|dsuser|dspwd|port
?>
```
La prima riga non deve essere rimossa e serve ad evitare che il file venga visualizzato richiamando la pagina dal browser.
Ogni riga del file rappresenta una connessione ed è composta da 6 campi separati dal "|":
* name: Identificativo della connessione da associare al tag ds(data source) tramite attributo conn
* dsengine: tipologia di connessione(mysql, pgsql, mssql, odbc, ldap, filesystem, ssh, xml, ftp, record e csv)
* dshost: nome macchina o indirizzo IP del server a cui connettersi.
* dsuser: l'utente da utilizzare per la connessione
* dspwd: la password da utilizzare per la connessione
* port: la porta su cui è in ascolto il servizio, fanno eccezione le connessioni a tracciati record e file csv nelle quali questo campo rappresenta la modalità di apertura file 

I primi tre campi(nome, tipo e server) devono essere necessariamente specificati perché indispensabili per il funzionamento del sistema, gli altri potrebbero anche essere impostati al valore none, in questo caso JAMP utilizzerà i valori di default, ad esempio per una connessione di tipo SSH verrà utilizzata la porta 22.

## MODALITA' IN SOLA LETTURA

Chiamando la connessione "demoXX" (demo,demo1,democlienti...), si forzano tutti i datasource al funzionamento in sola lettura.

## CONNESSIONI A DATABASE

Per le connessioni a database è possibile indicare assieme all'indirizzo IP del server anche il nome dello schema utilizzando il carattere separatore(@), in questo modo non si avrà l'onere di dover specificare in ogni oggetto ds l'attributo dsdefault con il nome dello schema:
```
<?php
db|mysql|localhost@jfatture|jamp|admin|3306
?>
```
## CONNESSIONI DINAMICHE

1. Metodo (connessione custom)

A volte può essere necessario istanziare dinamicamente un datasource. Per far ciò è possibile utilizzare le connessioni di tipo custom. Basta impostare la proprietà “conn” a “custom”:
<ds1 typeobj="ds" conn="custom"/>

Tale metodo consente di specificare con una riga di codice la connessione per tutti gli eventi dell'oggetto ds (Selezione, inserimento, salvataggio...). I dati di connessione dovranno essere specificati nel file php nell'array: $DS_CONN["id_ds"]
```
<?php
require_once("./../class/system.class.php");
$system = new ClsSystem(true);
$DS_CONN["ds1"] = "mysql|localhost@jfatture|jamp|admin|3306";
$xml  = new ClsXML("filexml");
$event = new ClsEvent($xml);
$event->managerRequest();
?>
```
2. Metodo diretto)

E' possibile settare e/o alterare le proprietà con il metodo diretto. Tale metodo viene utilizzato quando è necessario variare le proprietà di connessione in base all'evento del ds. In questo caso bisogna manipolare l'oggetto ds nell'evento desiderato e corretto.
```
<?php
function data_after()
{
    global $xml;
    $ds = $xml->getObjById("ds1");
    $ds->setProperty("dshost", costante1);
    $ds->setProperty("dsuser", costante2);
    $ds->setProperty("dspwd", costante3);
}
?>
```

## TIPOLOGIE DI CONNESSIONI

Di seguito sono riportale alcuni esempi di connessioni previste per il salvataggio e la lattura dei dati di JAMP:

Connessione a MYSQL

```
db1|mysql|localhost[@schema]|user|password|3306
```

Connessione a PostgreSQL
```
db1|pgsql|localhost[@schema]|user|password|5432
```

Connessione a MSSQL
```
db1|mssql|localhost[@schema]|user|password|1433
```

Connessione odbc a database tipo Access
```
db1|odbc|Driver={Microsoft Access Driver (*.mdb)};Dbq=@database.mdb|user|password|none
```
(se user e password non settati lasciare i campi vuoti)
```
db1|odbc|Driver={Microsoft Access Driver (*.mdb)};Dbq=@database.mdb||none
```

Connessione odbc a database tipo Excel
```
db1|odbc|Driver={Microsoft Excel Driver (*.xls)};DriverId=790;Dbq=filename.xls;DefaultDir=filename.xls||none
```

Per maggiori dettagli sulla sintassi relativa alla stringa di connessione odbc

Connessione a LDAP
```
ldap1|ldap|192.168.1.234|cn=admin,dc=jamp,dc=com|password|389
```

Connessione SSH. La connessione SSH supporta anche l'autenticazione con chiave pubblica e privata, è sufficiente specificare negli attributi dell'oggetto ds privkeyfile e pubkeyfile i rispettivi percorsi dei files relativi alle chiavi.
```
ssh1|ssh|localhost|user|pwd|22
```

Connessione a record il valore 1020 rappresenta la lunghezza del singolo record
```
record1|record|nomefile|1020|none|r
```

Connessione ad un file XML
```
xml1|xml|database.xml|none|none|none
```

Connessione ad un filesystem
```
filesystem1|filesystem|none|none|none|none
```

Connessione ftp
```
ftp1|ftp|localhost|user|pwd|21
```

Connessione csv(disponibile dalla versione beta 3.2)
```
csv1|csv|nomefile|none|none|r
```
