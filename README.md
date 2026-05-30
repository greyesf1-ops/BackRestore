# Backup y Restore de la Base de Datos Chinook con PostgreSQL y Docker Compose

## Objetivo

Demostrar el proceso de levantamiento de una base de datos PostgreSQL con Docker Compose, restaurar la base de datos Chinook desde un archivo SQL de respaldo y validar que la informacion fue cargada correctamente.

## Archivos utilizados

- `docker-compose.yml`: define el servicio de PostgreSQL.
- `Chinook_PostgreSql.sql`: archivo de backup/restauracion de la base de datos Chinook.

## 1. Levantar el contenedor PostgreSQL

Desde la carpeta del proyecto se ejecuto:

```powershell
docker compose up -d
```

Este comando descarga o utiliza la imagen `postgres:16`, crea el contenedor `chinook_postgres` y lo ejecuta en segundo plano.

Nota: el puerto interno de PostgreSQL sigue siendo `5432`, pero en la maquina local se expone como `5433` para evitar conflictos si ya existe otro PostgreSQL usando el puerto `5432`.

Para validar que el contenedor quedo activo:

```powershell
docker compose ps
```

## 2. Copiar el archivo de backup al contenedor

El archivo SQL se copio desde la computadora local hacia el contenedor:

```powershell
docker cp .\Chinook_PostgreSql.sql chinook_postgres:/tmp/Chinook_PostgreSql.sql
```

Esto deja el respaldo disponible dentro del contenedor en la ruta `/tmp/Chinook_PostgreSql.sql`.

## 3. Ejecutar el restore

Luego se ejecuto el restore con `psql`:

```powershell
docker exec -i chinook_postgres psql -U postgres -f /tmp/Chinook_PostgreSql.sql
```

El script elimina la base de datos `chinook` si existe, la crea nuevamente, se conecta a ella y carga sus tablas, relaciones y datos.

## 4. Validar que la base fue restaurada

Para comprobar que las tablas fueron creadas:

```powershell
docker exec -i chinook_postgres psql -U postgres -d chinook -c "\dt"
```

Para validar registros en tablas principales:

```powershell
docker exec -i chinook_postgres psql -U postgres -d chinook -c "SELECT COUNT(*) AS total_artistas FROM artist;"
docker exec -i chinook_postgres psql -U postgres -d chinook -c "SELECT COUNT(*) AS total_albumes FROM album;"
docker exec -i chinook_postgres psql -U postgres -d chinook -c "SELECT COUNT(*) AS total_canciones FROM track;"
docker exec -i chinook_postgres psql -U postgres -d chinook -c "SELECT COUNT(*) AS total_clientes FROM customer;"
docker exec -i chinook_postgres psql -U postgres -d chinook -c "SELECT COUNT(*) AS total_facturas FROM invoice;"
```

Tambien se puede consultar una muestra de datos:

```powershell
docker exec -i chinook_postgres psql -U postgres -d chinook -c "SELECT artist_id, name FROM artist ORDER BY artist_id LIMIT 10;"
```

## Resultados esperados

Despues del restore, la base `chinook` debe contener tablas como:

- `album`
- `artist`
- `customer`
- `employee`
- `genre`
- `invoice`
- `invoice_line`
- `media_type`
- `playlist`
- `playlist_track`
- `track`

Conteos esperados de algunas tablas:

| Tabla | Registros esperados |
| --- | ---: |
| artist | 275 |
| album | 347 |
| track | 3503 |
| customer | 59 |
| invoice | 412 |
| invoice_line | 2240 |

## Evidencia de ejecucion

El contenedor quedo en ejecucion con el puerto local `5433` apuntando al puerto interno `5432`:

```text
NAME               IMAGE         SERVICE    STATUS              PORTS
chinook_postgres   postgres:16   postgres   Up About a minute   0.0.0.0:5433->5432/tcp
```

La validacion de tablas mostro 11 relaciones:

```text
album
artist
customer
employee
genre
invoice
invoice_line
media_type
playlist
playlist_track
track
```

La validacion de registros principales fue:

```text
tabla         registros
album         347
artist        275
customer      59
invoice       412
invoice_line  2240
track         3503
```

Consulta de muestra:

```text
artist_id  name
1          AC/DC
2          Accept
3          Aerosmith
4          Alanis Morissette
5          Alice In Chains
6          Antonio Carlos Jobim
7          Apocalyptica
8          Audioslave
9          BackBeat
10         Billy Cobham
```

Fuente del archivo SQL utilizado: repositorio oficial de Chinook Database, `Chinook_PostgreSql.sql`, disponible en https://github.com/lerocha/chinook-database.

## Importancia del procedimiento

El backup y restore son procesos fundamentales en la administracion de aplicaciones empresariales. Un backup permite conservar una copia recuperable de los datos, mientras que el restore permite recuperar la operacion ante errores humanos, fallas tecnicas, perdida de informacion o incidentes. En este ejercicio, Docker Compose facilita levantar un entorno controlado y repetible para PostgreSQL, y `psql` permite ejecutar el archivo de respaldo para reconstruir la base de datos.

## Comandos de limpieza opcionales

Para detener el contenedor sin borrar los datos persistentes:

```powershell
docker compose down
```

Para detener el contenedor y eliminar el volumen persistente:

```powershell
docker compose down -v
```
