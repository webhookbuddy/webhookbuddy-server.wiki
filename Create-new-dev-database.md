# Postgres in dev
* `docker pull postgres`
* `docker run --name postgres_webhook_buddy -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=docker -e POSTGRES_DB=webhook_buddy -d -p 5432:5432 postgres`
* attach and use psql: `docker exec -it postgres_webhook_buddy psql -h localhost -U postgres -d webhook_buddy`

# Create database snapshot image
_Important: replace real email addresses in webhooks with fake ones (e.g. using webhook-buddy-faker-data repo) before publicly exposing database._

Useful to store a snapshot of the dev database for a developer to pull from Docker Hub.
This example uses a database snapshot after migration 0004.
## Copy Postgres data to /postgres folder
Only necessary if the data folder is the default `var/lib/postgresql/data` and not `/postgres`.
This is only necessary if the base image is `postgres` and not `johnnyoshika/postgres_webhook_buddy`.
* `docker exec -it postgres_webhook_buddy bash`
* `mkdir /postgres`
* `cp -r /var/lib/postgresql/data/* /postgres`
## Create image
* `docker commit --author 'Johnny Oshika' --message 'postgres image with webhook_buddy database at migration 00004' postgres_webhook_buddy johnnyoshika/postgres_webhook_buddy:migration00004`
* `docker push johnnyoshika/postgres_webhook_buddy:migration00004`

Sources:
* https://www.scalyr.com/blog/create-docker-image/
* https://medium.com/@sharmaNK/build-postgres-docker-image-with-data-included-489bd58a1f9e