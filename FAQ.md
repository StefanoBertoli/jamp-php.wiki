D: Quando cerco di aprire la pagina di test viene visualizzata una pagina bianca
R: Questo problema può dipendere da diversi fattori:
* Accettarsi che non ci siano problemi nella configurazione dei servizi Apache e PHP.
* In ambiente UNIX consigliamo di verificare le permissions della directory jamp e del suo contenuto.
* In ambiente windows potrebbe dipendere da qualche libreria PHP non caricata correttamente. 
In generale consigliamo di leggere i log di errore del servizio Apache. Un errore molto comune è ad esempio:

    > Unable to load dynamic library C:\php\ext\php_mysql.dll - the specified module could not be found.

Il messaggio di errore in realtà è forviante perché dovuto al fallimento nel caricamento di un'altra libreria libmysql.dll, tale libreria va copiata all'interno della directory system32. 

***

D: La connessione a MYSQL in timeout
R: Il problema di timeout può dipendere dalla configurazione del servizio MYSQL ad esempio su Windows 7: http://php.net/manual/en/function.mysql-connect.php

 Bruce Kirkpatrick
 28-Oct-2009 05:48
 On Windows Vista or above, an entry in the Windows/System32/drivers/etc/hosts file causes mysql_connect() connections to "localhost" to timeout and never connect. This happens on php 5.3 and above since it now uses mysql native driver which has changed it connection behavior compared to libmysql.dll in previous versions. It is not a PHP bug, but definitely a configuration issue for users on new windows systems.
         
         To get around this, you must remove the entry like this:
         ::1 localhost
        
        and make sure you still have:
         127.0.0.1 localhost
         
         Also, you could change the code to connect to the ip instead, but that is inconvenient if you have many web sites.
        
        This issue occurs on Windows Vista, Windows 7 and Windows Server 2008.