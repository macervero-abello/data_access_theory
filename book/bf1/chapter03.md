# Accés a base de dades

Tota aplicació que necessiti gestionar **persistència de dades** ha d'utilitzar fitxers o bases de dades. Aquesta persistència permet crear aplicacions de tipus *CRUD*, és a dir
* **C**reate: crear noves dades (*insert*),
* **R**ead: llegir i consultar-ne d'existents (*select*),
* **U**pdate: modificar-les (*update*) i
* **D**elete: eliminar-les (*delete*).

En el capítol anterior s'han tractat els fitxers XML i com implementar tasques *CRUD* utilitzant aquest tipus de persistència. En aquest capítol s'explicarà com fer-ho amb una base de dades *SQL*, en concret, utilitzant l'SGBD PostgreSQL (recordeu que SGBD significa Sistema de Gestió de Bases de Dades).

## *JDBC* - *Java Database Connectivity*

Java gestiona l'accés a qualsevol base de dades SQL a través de l'API **Java Database Connectivity** (JDC) de manera totalment transparent. És a dir, els programes treballen de la mateixa manera sigui quina sigui la base de dades a la qual s'han de connectar, sense saber si és una PostgreSQL, una MySQL, una Oracle, etc. La següent figura mostra quina arquitectura s'utilitza per aconseguir aquest objectiu.

<div data-with-frame="true">
    <figure>
        <img src="img/ch03/jdbc.png" width="100%" alt="Gestió de qualsevol SGBD SQL mitjançant JDBC">
        <figcaption><p>Gestió de qualsevol SGBD SQL mitjançant JDBC</p></figcaption>
    </figure>
</div>

Com es pot veure a la Figura, l'API JDBC treballa amb *drivers* específics segons l'SGBD que es necessita i permet
* connectar l'aplicació que s'està implementant a la base de dades;
* executar sentències SQL (*insert*, *select*, *update*, *delete*, etc.) i
* obtenir i tractar els resultats d'aquestes sentències.

Així doncs, per poder treballar amb bases de dades des d'un programa Java cal seguir els passos següents:
1. Configurar el *JDBC Driver* correcte, segons l'SGBD al qual es vulgui accedir
2. Crear la connexió
3. Executar les comandes, tenint en compte que, en aquest punt, cal ser curós amb la seguretat per evitar problemes d'*SQL Injection*
4. Tractar els resultats obtinguts en les comandes
A més a més, tal com s'ha vist en el [Capítol 1](chapter01.md), els passos 2, 3 i 4 s'implementaran aplicant correctament el patró DAO i el patró *Factory Method*.

### Configuració del *JDBC Driver*

Per fer l'explicació d'aquest apartat s'utilitzarà l'[IDE Intellij](https://www.jetbrains.com/idea/) per implementar un projecte Java gestionat per [Maven](https://maven.apache.org/) que connecti a una base de dades [PostgreSQL](https://www.postgresql.org/). Donat aquest punt de partida, el primer que cal fer és configurar el projecte Maven amb la dependència del *JDBC Driver* per a PostgreSQL i, per aconseguir-ho, s'han de seguir els passos següents:
1. Accedir al [repository de llibreries per a Maven](https://mvnrepository.com/) (https://mvnrepository.com/).
2. Buscar dins del repository la llibreria [*PostgreSQL JDBC Driver*](https://mvnrepository.com/artifact/org.postgresql/postgresql) (https://mvnrepository.com/artifact/org.postgresql/postgresql)
3. Seleccionar l'[última versió del *driver*](https://mvnrepository.com/artifact/org.postgresql/postgresql/42.7.15), en aquest cas, la 42.7.15
4. Copiar la dependència Maven indicada
```xml
<!-- Source: https://mvnrepository.com/artifact/org.postgresql/postgresql -->
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>42.7.15</version>
</dependency>
```
5. Enganxar la dependència al fitxer `pom.xml` del projecte, el qual ha de quedar tal com mostra la Figura de sota
<div data-with-frame="true">
    <figure>
        <img src="img/ch03/pom_config.png" width="100%" alt="Configuració del *JDBC Driver* al fitxer `pom.xml` del projecte Maven">
        <figcaption><p>Configuració del *JDBC Driver* al fitxer `pom.xml` del projecte Maven</p></figcaption>
    </figure>
</div>
6. Provocar que Maven torni a llegir el fitxer `pom.xml` i, per tant, actualitzi les dependències mitjançant el *shortcut* d'Intellij `Ctrl + Shift + O` (aquest pas no és necessari sempre, però i hi ha vegades que a Maven li costa actualitzar les dependències i, per tant, es pot forçar d'aquesta manera.)

A partir d'aquí, el projecte ja està preparat per començar a treballar contra una base de dades PostgreSQL.

### Crear la connexió a la base de dades PostgreSQL

En aquest apartat suposarem que tenim la base de dades PostgreSQL instal·lada i funcionant sobre [Docker](https://docs.docker.com/engine/) a la màquina [Isard](https://elmeuescriptori.gestioeducativa.gencat.cat/login). En cas que no es tingui a l'Isard, podeu utilitzar els serveis [Neon](https://neon.com/) o [Supabase](https://supabase.com/).

A més a més, també suposarem que tenim la base de dades `cars` amb l'usuari `postgre`. A continuació es mostren els `scripts` SQL que permeten crear la base de dades amb una única taula `car` i uns quants `inserts`.

{% tabs %}
{% tab title="Fitxer cars_db.sql" %}
```sql
DROP TABLE IF EXISTS car;

CREATE TABLE car (
	license_plate	varchar(16)	PRIMARY KEY,
	brand		varchar(16),
	model		varchar(16),
	color		varchar(16)
);
```
{% endtab %}
{% tab title="Fitxer car_inserts.sql" %}
```sql
INSERT INTO car (license_plate, brand, model, color) VALUES
('1234ABC', 'Toyota', 'Corolla', 'Blanc'),
('5678DEF', 'Volkswagen', 'Golf', 'Negre'),
('9012GHI', 'Seat', 'Ibiza', 'Vermell'),
('3456JKL', 'Ford', 'Focus', 'Blau'),
('7890MNP', 'Renault', 'Clio', 'Gris'),
('2345QRS', 'Peugeot', '208', 'Blanc'),
('6789TUV', 'BMW', 'Serie 3', 'Negre'),
('1122WXY', 'Audi', 'A3', 'Plata'),
('3344ZAB', 'Hyundai', 'Tucson', 'Verd'),
('5566CDE', 'Kia', 'Sportage', 'Blau');
```
{% endtab %}
{% endtabs %}

#### Activar la base de dades des de Windows

Si el vostre Isard és un Windows, només cal que hi entreu, obriu Docker i activeu el contenidor corresponent a la base de dades PostgreSQL

#### Activar la base de dades des de Linux

Si el vostre Isard és un Linux, us ho podeu connectar a través d'`ssh` (cal tenir activada la VPN amb [WireGuard](https://www.wireguard.com/)) per tal d'aixecar el contenidor de PostgreSQL
```bash
macervero@local$ ssh isard@IP_ISARD

isard@debian:~$ docker ps -a                                #Comanda per visualitzar tots els contenidors creats
isard@debian:~$ docker start postgresql_container_name      #Comanda per iniciar el contenidor correcte
```

#### Creació de la base de dades `cars` i execució dels *scripts* SQL

En cas que la base de dades encara no estigui creada, cal connectar-se a l'Isard mitjançant la comanda `ssh` i seguir les instruccions mostrades a continuació: 
```bash
isard@debian:~$ docker exec -it --user postgresql postgresql_container_name bash    #Comanda per accedir al terminal del contenidor docker amb l'usuari postgres
postgres@8b604b522830:/$ psql                                                       #Accés a la base de dades postgres (la base de dades per defecte)
postgres=# CREATE DATABASE cars;                                                    #Creació de la BD cars
```

Un cop creada la base de dades, s'han de copiar els *scripts* SQL a l'Isard, mitjançant la comanda `scp`, i executar-los dins de la base de dades, seguint les instruccions següents:
```bash
macervero@debian:~$ scp cars_db.sql isard@IP_ISARD:cars_db.sql                                          #Traspàs de fitxers a l'isard
macervero@debian:~$ scp car_inserts.sql isard@IP_ISARD:car_inserts.sql

macervero@local$ ssh isard@IP_ISARD                                                                     #Connexió al terminal de l'isard

isard@debian:~$ docker exec -i postgresql_container_name psql -d cars -U postgres < cars_db.sql         #Execució de l'script SQL dins de la base de dades cars del contenidor Docker
isard@debian:~$ docker exec -i postgresql_container_name psql -d cars -U postgres < car_inserts.sql

isard@debian:~$ docker exec -it --user postgresql postgresql_container_name bash    #Comanda per accedir al terminal del contenidor docker amb l'usuari postgres
postgres@8b604b522830:/$ psql -d cars                                               #Accés a la base de dades cars
cars=# SELECT * FROM car;                                                           #Comprovació de què la base de dades ha estat ben creada i configurada
```
