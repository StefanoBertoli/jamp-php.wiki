# PRE-REQUISITI
JAMP richiede la presenza di Apache versione 2 o IIS e di PHP versione 5 o superiore. Potremmo dire che la totalità delle difficoltà che si incontrano nell'installazione di JAMP dipendono in realtà dalla cattiva configurazione di Apache/PHP/Mysql. Le cause possono essere diverse e legate al sistema operativo e alla versione dei software, per questo motivo consigliamo, specialmente agli utenti poco esperti, di non procedere manualmente all'installazione dei singoli software ma di utilizzare comodi strumenti come ad esempio XAMPP che permette l'installazione di tutti i software necessari.

# INSTALLAZIONE
Scelta della modalità di installazione standard oppure multiutente. La definizione "multiutente" non deve trarre in inganno con essa non ci si riferisce alla possibilità di creare più applicazioni accessibili da più utenti, funzionalità già disponibile nella modalità standard, ma alla possibilità di installare in maniera indipendente più framework all'interno delle singole home/profili degli utenti, tale servizio è quindi molto utile per i provider che possono offrire JAMP come servizio.

Richiamare tramite browser la pagina di test admin/index.php. La pagina di test è sostanzialmente divisa in tre aree:
* Test della configurazione: verifica dei permessi, della versione e delle estenzioni PHP.
* Test delle Connessioni: effettua i test sulla connessioni esistente e permette di modificarle.
* Impostazione generali: visualizzazione e modifica delle costanti di sistema di JAMP.

## SICUREZZA ACCESSO WEB
La pagina di test permette la visualizzazione e la modifica di file riservati quali il file delle connessioniconn.inc.php ed il settaggio delle di sistema(setting.inc.php), per tale motivo è importante proteggere l'accesso web a tali files impostando una password, l'operazione è molto semplice infatti è sufficiente accedere alla pagina di test(conf/index.php) e cliccare sull'icona lucchetto in corrispondenza della prima connessione(conn1), l'utente e la password impostate verranno richieste al successivo accesso, ricordiamo inoltre che tale account verrà anche utilizzato per l'accesso alla GUI.

## INSTALLAZIONE STANDARD
Consiste nello scompattare il pacchetto all'interno della DocumetRoot di Apache o una sua sotto directory, in questo caso non saranno necessarie ulteriori configurazioni.

Per verificare la corretta installazione richiamare dal browser la pagina test.php, esempio http://localhost/jamp/conf/index.php.

## INSTALLAZIONE MULTIUTENTE
Editare il file _/etc/apache2/httpd.conf_ o _/etc/apache2/apache2.conf_ e aggiungere/scommentare la riga:

    `include /etc/apache2/mod_userdir.conf`

Si suppong, ora, di voler configurare gli utenti _user1_ e _user2_  
editare il file
_/etc/apache2/mod_userdir.conf_  
```
UserDir enabled user1 user2  
<Directory /home/*/public_html>
```

Scompattarare jamp nella home di ogni utente:
/home/user1/public_html e /home/user2/public_html

Editare i file class/system.class.php:
```  
<?php
$this->dir_real_web  = "/home/user/public_html";
$this->dir_web_jamp  = "/~user1/jamp/";
?>
```
e

```
<?php  
$this->dir_real_web  = "/home/user/public_html";   
$this->dir_web_jamp  = "/~user2/jamp/";  
?>
``` 

## TEST DI VERIFICA

http://localhost/~user1/jamp/conf/index.php

http://localhost/~user2/jamp/conf/index.php

## INSTALLAZIONE MULTIUTENTE SU PIATTAFORMA WINDOWS

Editare il file httpd.conf(se usate xampp C:\xampp\apache\) e aggiungere/scommentare la riga:  
_LoadModule userdir_module modules/mod_userdir.so_

Editare il file httpd-userdir.conf (se usate xampp C:\xampp\apache\conf\extra)

_UserDir "htdocs"_
_<Directory "C:/Documents and Settings/*/htdocs">_

Si suppone di voler configurare gli utenti user1 e user2:

Creare le directory htdocs sotto il profilo degli utenti e scompattarare jamp al loro interno:
C:/Documents and Settings/user1/htdocs e C:/Documents and Settings/user2/htdocs

Editare i file: _class/system.class.php_:
```
<?php
$this->dir_real_web  = "C:/Documents and Settings/user1/htdocs/jamp";
$this->dir_web_jamp  = "/~user1/jamp/";
?>
```
e
```
<?php
$this->dir_real_web  = "C:/Documents and Settings/user2/htdocs/jamp";
$this->dir_web_jamp  = "/~user2/jamp/";
?>
```
## TEST DI VERIFICA
http://localhost/~user1/jamp/conf/index.php  
http://localhost/~user2/jamp/conf/index.php

# CONFIGURAZIONE DEI FILE PREIMPOSTATI DI ESEMPI

Gli esempi descrivono in maniera facile ed intuitiva il funzionamento del framework essi vanno scaricati https://github.com/Giampiero77/jamp-examples e copiati sotto la directory examples di JAMP
Molti degli esempi proposti utilizzano degli oggetti datasouce per connettersi a strutture dati, i parametri di connessione sono definiti nel file _conf/conn.inc.php_. All'interno di questo file ogni riga rappresenta una connessione:  
```
<?php 
// name|engine|database@schema|user|password|port conn6|mysql|localhost@jamp|root|mysqlpassword|3306
?>
```
In questi casi potrebbe essere necessario procedere con una minima e facile opera di configurazione che richiede l'impostazione dei parametri di connessione nel file conf/conn.inc.php e/o l'importazione dei dati stessi. Per maggiore chiarezza possiamo classificare gli esempi in base al tipo di connessione utilizzata.
Connessioni a files: (xml, csv, record), sono già pronti all'uso perchè puntano a files contenuti all'interno della directory examples/resource.  

Connessione a filesystem: (ftp, ssh,filesystem), configurare solo la stringa connessione.  

Connessione a database: (mysql, mssql, pgsql, ldap, odbc), Le connessioni a database richiedono la configurazione della stringa di connessione e l'importazione dei dati.
Per la connessione a Mysql importare il file sql examples/resource/mysql.sql, esso creerà un database chiamato "jamp", per l'importazione delle tabelle SQL consigliamo di utilizzare l'applicazione jdbadmin disponibile con il framework nella directory frm.
Per connessione ad ldap si suppone di avere un rootdn="dc=jamp,dc=it" per importare le entry utilizzare il file examples/resource/jamp.ldif.
Conclusa l'importazione modificare il file delle connessioni inserendo i corretti parametri di connessione.

