# Instalare si utilizare couchapp

## Introduction

Pentru sincronizarea codului din couchdb va invit sa folositi couchapp.
Aplicatia pentru Windows se gaseste la adresa:  <http://couchapp.org/page/installing>
si kitul de instalare la adresa: <https://github.com/downloads/couchapp/couchapp/couchapp-0.8.1-win.zip>

Descarcati kitul si rulati **couchapp-0.8.1.exe**
Pentru utilizare deschideti command prompt (Stat -> Run -> cmd) si tastati couchapp, daca obtineti informatiile de utilizare inseamna ca ati instalat cu succes couchapp.

## Mod de utilizare

couchapp trebuie folosit in directorul `C:\Program Files\Apache Software Foundation\Apache2.2\htdocs\signME\couchapp` sau unde aveti sursele de pe svn copiate pe serverul apache.

### clonarea unui view
Dupa ce ati dezvoltat cod in cadrul couchdb `_design` clonati codul pe svn. Comanda pentru clonarea codului din `_design/users` din couchdb este:
```
couchapp clone http://localhost:5984/signme/_design/users ./_design/users
```
sau in general:
```
couchapp clone http://localhost:5984/signme/[nume_view] ./[nume_view]
```

veti obtine un director `_design/users` cu subdirectorul views unde veti gasi subdirecotare cu numele view-urilor: `all` si `login`. In fiecare subdirector veti gasi un fisier js cu codul functiei map, pentru alte view-uri veti avea si functia reduce.
Dupa ce ati facut clone faceti svn commit pentru a urca codul pe svn si a fi disponibil pentru ceilalti membrii ai echipei.

### push pentru un view

Facei svn update pentru a obtine ultima versiune a codului din couchdb.
Dupa aceea folositi couchapp, din directorul **/signme/couchapp**, cu comanda push:
```
couchapp push ./_design/users http://localhost:5984/signme/
```
sau in general:
```
couchapp push ./[nume_view] http://localhost:5984/signme/
```

Felicitari, sunteti la zi cu noua dezvoltare!!!