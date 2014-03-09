# How to configure reverse proxy for Apache server.

## Introduction

Pentru a accesa direct baza de date couchdb trebuie configurat un reverse proxy pe apache, un url va accesa portul 5984.

## Details

Problema apare atunci cand este apelata baza de date din aplicatie, fiind un alt port, apelul este tratat ca fiind cross-domain (de la `localhost:80` la `localhost:5984`) de catre extjs si nu se executa corect. Solutia este ca aplelurile catre baza de date sa se faca tot pe baza unui url de genul `http://localhost/couch/` cu redirectare catre portul 5984 a apelului.

Solutia propusa este sa creem un reverse proxy.

In fisierul **httpd.config** (situat in `C:\Program Files\Apache Software Foundation\Apache2.2\conf`) trebuie activate liniile:

```apache
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_http_module modules/mod_proxy_http.so
LoadModule unique_id_module modules/mod_unique_id.so

Include conf/extra/httpd-vhosts.conf
```

In fisierul **httpd-vhosts.conf** (din directorul `C:\Program Files\Apache Software Foundation\Apache2.2\conf\extra`) singura inregistrare arata asa:

```apache
<VirtualHost *:80>
    ServerAdmin webmaster@dummy-host.localhost
    DocumentRoot "C:/Program Files/Apache Software Foundation/Apache2.2/htdocs"
    ServerName localhost
    ServerAlias localhost
    ErrorLog "logs/couch.localhost-error.log"
    CustomLog "logs/couch.localhost-access.log" common
	ProxyRequests Off
	ProxyVia Off
	ProxyPass /couch/ http://127.0.0.1:5984/
	ProxyPassReverse /couch/ http://127.0.0.1:5984/
</VirtualHost>
```

Restartati serverul apache pentru a incarca noua configuratie.

Testati urmatorul url: `http://localhost/couch/`
Ar trebui sa va afiseze:

```json
{
couchdb: "Welcome",
version: "1.2.0"
}
```