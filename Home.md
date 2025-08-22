# Django-sovelluksen tuotantoympäristö Debianille

Django-sovelluksen tuotantoympäristö poikeaa sovelluskehityksen aikaisesta ympäristöstä, jossa ei ole riittävää suojausta vihamielistä käyttäjää ajatellen. Seuraavassa kuvassa on periaatekaavio tuotantoympäristössä käytettävistä palvelimista ja palveluista:

![Django-sovelluksen tuatantoympäristö](https://github.com/HeikkiMaki/Django-Debian/blob/main/docs/Pictures/Django%20j%C3%A4rjestelm%C3%A4kaavio.drawio.png)

**NGINX** on web-palvelu, joka toimii edustapalvelimena ja näkyy sekä internet-käyttäjille, että lähiverkon ja langattoman verkon käyttäjille. Djnago-sovelluksen tietokanta on **PostgreSQL**-tietokantapalvelu, jossa säilytetään sovelluksen muuttuvia tietoja. **Gunicorn** on web-palvelu, joka luo WebSocket-yhteyden Django-sovellukseen. Käyttäjät muodostavat yhteyden NGINX-palvelimeen, joka ohjaa liikenteen Gunicorn:lle. Tarvittaessa edustapalvelimella voidaan ottaa käyttöön HTTPS-protokolla, jolloin liikenne työasemien ja palvelimen välillä saadaan salattua. Gunicorn-Django-PostgreSQL-liikenne voidaan jätää salaamatta, koska se tapahtuu ainoastaan koneen sisäisenä liikenteenä.

## NGINX
NGINX (Engine X) on Web- ja välityspalvelin (reverse proxy), jolla voidaan suojata varsinaisia web-palvelimia hyökkäyksiltä tai tehdä kuormituksen tasausta.

## Gunicorn
Gunicorn (Green Unicorn) on **WSGI**-palvelin (Web Server Geteway Interface), jonka tehtävänä on ottaa selaimen tai edustapalvelimen sille lähettämät HTTP- tai HTTPS-sanomat ja muuntaa ne Django-sovelluksen ymmärtämäksi funktioksi. Django luo tätä tarkoitusta varten tiedoston, joka sisältää tarvittavat funktiot. Palvelinta ei kannata käyttää suoraan tuotantopalvelimena, koska siinä ei ole riittävää suojausta.

## Django
Django on Python-pohjainen kehitysympäristö web-sovellusten tekemiseen. Django-sovellusta voi ajaa ilman erillistä web-palvelinta. Sovelluskehtysvaiheessa palvelin käynnistää komenolla `pyhton.py runserver`. Sovelluskehtyspalvelinta ei saa käyttää tuotantotarkoituksiin, se on vain testaamista ja debuggaamista varten.

## PostgreSQL
PostgreSQL on relaatio- ja tapahtumakäsittelytietokantapalvelin, joka tukee useita eri ohjelmointikieliä. Se toimii useiden eri sovellusten tietovarastona ja siihen on saatavilla monia laajennuksia, kuten **PostGIS**, joka on yleisin paikkatietojen käsittelyyn työkalu.