# Ishod2_1

Kloniranje repozitorija lokalno:
git clone https://github.com/lberkovic/Ishod2_1.git

Kreiranje Quasar projekta (u terminalu):
npm install -g @quasar/cli
npm init quasar 
cd quasar-project
quasar dev

Kreiranje nove stranice:
quasar new page UnosKorisnikaPage

Poveznica na stranicu unosa korisnika:
http://localhost:9000/#/unos

Instaliranje Node.js paketa:
npm install express
npm install cors
npm install body-parser

URL poslan Postman-u:
PUT - http://localhost:3000/korisnik 
POST - http://localhost:3000/korisnik

Podaci koji su poslani:
POST:
{
    "ime": "Lana",
    "prezime": "Berković"
}

PUT:
{
    "ime": "Lana",
    "prezime": "Berković",
    "id": 3
}

Rezultati vraćeni klijentu:
POST:
Lana Berković

PUT:

Prebacivanje na github:
git config --local user.name "Lana"
git config --local user.email "lanaberkovic2806@gmail.com"
