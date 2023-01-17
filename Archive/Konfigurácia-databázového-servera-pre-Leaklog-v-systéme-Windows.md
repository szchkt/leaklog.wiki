> ### Tento dokument je archivovaný. Namiesto vlastného databázového servera odporúčame použiť službu [leaklog.org](https://leaklog.org).

Komu je tento dokument určený
-----------------------------

Tento dokument je určený predovšetkým firmám, ktoré majú k dispozícii server
a majú záujem využiť ho ako centrálnu databázu pre Leaklog, ktorú budú môcť cez
internet používať aj viacerí zamestnanci naraz.

Inštrukcie v tomto dokumente sú určené pre skúsených používateľov, resp. správcov
firemného servera.
V prípade, že vaša firma má k dispozícii server, ale potrebujete s nasadením
databázy pomoc, kontaktujte zväz na adrese <web@szchkt.org>.

Tento dokument opisuje postup presunu klasickej databázy programu Leaklog
na server PostgreSQL v systéme Windows, postup je však podobný aj pre iné OS
s grafickým rozhraním a programom pgAdmin (súčasť PostgreSQL inštalácie).

Databázový softvér
------------------

Leaklog podporuje databázový server [PostgreSQL], ktorý je voľne dostupný na
neobmedzené použitie.
Odporúčame inštaláciu aktuálnej verzie.
PostgreSQL je možné nainštalovať na rôzne operačné systémy, či už Unix-based alebo
Microsoft Windows.

[PostgreSQL]: http://www.postgresql.org/

Pri konfigurácii PostgreSQL odporúčame ponechať port 5432.

Postup
------

Vašu existujúcu databázu otvorte v nástroji [SQLite Database Browser], kde v menu *File › Export* kliknite na *Database to SQL file*.

[SQLite Database Browser]: http://sourceforge.net/projects/sqlitebrowser/

[[/images/04-sqlitedbb.png]]

Po nainštalovaní databázy PostgreSQL spustite program pgAdmin a pripojte sa k databáze.

[[/images/01-pgadmin-connect.png]]

Následne vytvorte novú databázu.

[[/images/02-pgadmin-newdb.png]]

Pomenujte ju napr. *leaklog* a ako kódovanie zvoľte *UTF8*.

[[/images/03-pgadmin-newdbdlg.png]]

Po otvorení novej databázy kliknite na ikonu *Query Tool* (lupa s nápisom SQL), potom na ikonu *Open File*. Vyberte SQL súbor, ktorý ste exportovali z programu SQLite Database Browser.

[[/images/05-pgadmin-sql.png]]

Kliknite na zelené tlačidlo *Execute Query*.

[[/images/06-pgadmin-exec.png]]

Následne je potrebné databázu sprístupniť iným počítačom. Z menu *Tools › Server Configuration* vyberte položku *pg_hba.conf*.

[[/images/08-pg_hba.png]]

Dvakrát kliknite na položku *host all all 127.0.0.1/32 md5*.

[[/images/09-pg_hba-edit.png]]

IP adresu zmeňte na *0.0.0.0/0*.

[[/images/10-pg_hba-dlg.png]]

Zmeny uložte a reštartujte server.

[[/images/11-pg_hba-confirm.png]]

Pripojte sa k databáze z programu Leaklog.

[[/images/07-leaklog.png]]

Nastavenie zabezpečeného prístupu do databázy
---------------------------------------------

Nastavenie zabezpečeného prístupu pomocou SSL realizujte nasledovne (podľa
oficiálnej [dokumentácie][SSL]):

`cd C:\pgsql\data` (umiestnenie priečinka `data` môže byť rôzne)  
`openssl req -new -text -out server.req`  
`openssl rsa -in privkey.pem -out server.key`  
`del privkey.pem`  
`openssl req -x509 -in server.req -text -key server.key -out server.crt`  

[SSL]: http://www.postgresql.org/docs/9.1/static/ssl-tcp.html

V uvedenom priečinku `data` v súbore `postgresql.conf` je potrebné zmeniť riadok
`#ssl = off` na `ssl = on`.
