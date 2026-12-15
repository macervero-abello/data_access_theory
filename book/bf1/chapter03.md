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

## Configuració del *JDBC Driver*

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

## Crear la connexió a la base de dades PostgreSQL

En aquest apartat suposarem que tenim la base de dades PostgreSQL instal·lada i funcionant sobre [Docker](https://docs.docker.com/engine/) a la màquina [Isard](https://elmeuescriptori.gestioeducativa.gencat.cat/login). En cas que no es tingui a l'Isard, podeu utilitzar els serveis [Neon](https://neon.com/) o [Supabase](https://supabase.com/).

A més a més, també suposarem que tenim la base de dades `cars` amb l'usuari `postgre`. A continuació es mostren els `scripts` SQL que permeten crear la base de dades amb una única taula `car` i uns quants `inserts`.

{% tabs %}
{% tab title="Fitxer cars_db.sql" %}
```sql
DROP TABLE IF EXISTS car;

CREATE TABLE car (
	license_plate	varchar(16)	PRIMARY KEY,
	brand		    varchar(16),
	model		    varchar(16),
	color		    varchar(16)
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

<!--
COMANDES PER CREAR LA BD A DOCKER
$ docker run --name postgresql_container -p 5432:5432 -e POSTGRES_PASSWORD=postgres -d postgres
$ docker exec -it --user postgres postgresql_container bash
        ==> DINS DE DOCKER
        $ createdb cars
$ docker exec -i postgresql_container psql -d cars -U postgres < cars_db.sql
$ docker exec -i postgresql_container psql -d cars -U postgres < car_inserts.sql
-->

### Activar la base de dades des de Windows

Si el vostre Isard és un Windows, només cal que hi entreu, obriu Docker i activeu el contenidor corresponent a la base de dades PostgreSQL

### Activar la base de dades des de Linux

Si el vostre Isard és un Linux, us ho podeu connectar a través d'`ssh` (cal tenir activada la VPN amb [WireGuard](https://www.wireguard.com/)) per tal d'aixecar el contenidor de PostgreSQL
```bash
macervero@local$ ssh isard@IP_ISARD

isard@debian:~$ docker ps -a                                #Comanda per visualitzar tots els contenidors creats
isard@debian:~$ docker start postgresql_container_name      #Comanda per iniciar el contenidor correcte
```

### Creació de la base de dades `cars` i execució dels *scripts* SQL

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

### Alternativa: utilitzar un servei web PostgreSQL com [Neon](https://neon.com/) o [Supabase](https://supabase.com/)

TODO!!!!!!

### Creació d'una connexió des del codi de l'aplicació Java

Tan aviat el servidor de la base dades està preparat i funcionant ja es pot crear una connexió des de l'aplicació Java. Per fer-ho, serà necessari utilitzar el mètode `static` `getConnection()` de la classe [`DriverManager`](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/DriverManager.html) del *package* `java.sql`. Aquest mètode necessita rebre tres paràmetres, l'adreça (`URL`) on està allotjada la base de dades i l'usuari i la contrasenya per poder-hi accedir. Si tot és correcte, retorna un objecte de tipus [`Connection`](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/Connection.html), també del *package* `java.sql`.

Com que aquesta connexió s'haurà de cridar des de múltiples parts del codi, en concret, des de múltiples objectes DAO, es proposa crear la classe `DBConnectionManager` com a classe completament `static` i amb el mètode `getDBConnection()` com a únic mètode.

A continuació es mostra el codi per a crear la connexió i s'explica com obtenir els paràmetres.

```java
package utils;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DBConnectionManager {
    private static final String URL = "...";
    private static final String USER = "...";
    private static final String PASSWD = "...";

    //Canvi de visibilitat del constructor per defecte perquè no es puguin crear instàncies d'aquesta classe
    private DBConnectionManager() {}

    public static Connection getDBConnection() throws SQLException {
        return DriverManager.getConnection(DBConnectionManager.URL, DBConnectionManager.USER, DBConnectionManager.PASSWD);
    }
}
```

El mètode `getConnection()` pot llençar una instància de l'excepció `SQLException` si l'intent de connexió ha estat fallit. Com que aquest tipus d'excepcions són bloquejants en el cas d'una aplicació de connexió a base de dades, es proposa elevar-la fins al `main` del programa per tal que es pugui avisar a l'usuari del problema. Si es prefereix, però, es pot analitzar més bé el problema que ha succeït dins del mètode `getDBConnection()` i transformar l'`SQLException` en una excepció personalitzada segons l'error; per exemple `ConnectionRefusedException`, `NoDriverFoundException`, `NoDBFoundException`, etc.

#### Obtenció de les dades de connexió

Tenint en compte que suposem que la base de dades és PostgreSQL i que està instal·lada dins d'un contenidor *Docker* a la màquina de l'Isard, les dades de connexió són les següents:
* `URL` de connexió: aquesta adreça sempre té el mateix format `jdbc:postgresql://host:port/database` on
    * `jdbc:postgresql://` és el protocol de connexió
    * `host` és el domini o la IP del servidor on està instal·lada la base de dades
    * `port` és el port de PostgreSQL, el `5432`
    * `database` és el nom de la base de dades a la qual volem accedir
    En el cas de la base de dades `cars` instal·lada a l'Isard, la `URL` serà la següent: `jdbc:postgresql://ip_isard:5432/cars`
* Ususari: l'usuari per defecte de PostgreSQL és `postgres`
* Contrasenya: és la contrasenya que es va definir en el moment de crear el contenidor Docker (normalment, `postgres`)

#### Obtenció de les dades de connexió amb l'alternativa Neon

TODO!!!!!!

### Execució de comandes SQL des del codi de l'aplicació Java

En el moment d'executar una comanda SQL des d'una aplicació Java (o qualsevol aplicació) cal tenir molt present la seguretat per evitar qualsevol problema, especialment aquells derivats dels atacs d'*SQL Injection*. Aquesta mena d'atacs utilitzen l'estructura d'una comanda `SQL` parametritzada per a incrustar-hi qualsevol altra comanda que li interessi a l'atacant i que reveli o destrueixi part de la informació emmagatzemada.

<div data-with-frame="true">
    <figure>
        <img src="img/ch03/jdbc_classes.png" width="100%" alt="Classes que participen en l'execució d'una sentència SQL contra la base de dades">
        <figcaption><p>Classes que participen en l'execució d'una sentència SQL contra la base de dades</p></figcaption>
    </figure>
</div>

Tal com s'ha vist en l'apartat anterior, la classe `DriverManager` permet crear un objecte de tipus `Connection`. A partir d'aquí, segons que calgui executar, es pot escollir crear un objecte d'`Statement` o `PreparedStatement`. La diferència entre totes dues classes és, precisament, la seguretat que ofereixen.

La classe `Statement` executa la comanda `SQL` indicada directament, sense fer-li cap procés de neteja per evitar problemes de `hacking`. En canvi, la classe `PreparedStatement`, abans d'executar qualsevol comanda `SQL` fa un tractament de neteja per assegurar-se que qualsevol intent de `hacking` queda neutralitzat.