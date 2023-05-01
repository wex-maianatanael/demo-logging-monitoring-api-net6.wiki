🚧 

The steps covered by this page will let us to setup the environment manually, step by step. Down the road, we're gonna setup the docker compose file, so we'll be able to setup all the environment using only one command.

## Images
- [SQL Server](https://hub.docker.com/_/microsoft-mssql-server) - `docker pull mcr.microsoft.com/mssql/server:2022-latest`
- [Splunk](https://hub.docker.com/r/splunk/splunk) - `docker pull splunk/splunk`
- [Jaeger](https://hub.docker.com/r/jaegertracing/opentelemetry-all-in-one) - `docker pull jaegertracing/opentelemetry-all-in-one`

## Setup SQL Server 2022 locally

Command to run the SQL Server DB image:

```
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=Myp4ssw0rd!" -p 1433:1433 -d --name sqlserverdb --restart=unless-stopped mcr.microsoft.com/mssql/server:2022-latest
```

Once the docker image is up and running, we'll be able to access the DB server via SSMS using the following credentials:

- User: `sa`
- Password: `Myp4ssw0rd!`
- Server: `localhost`
- Port: `1433`

<img width="520" alt="image" src="https://user-images.githubusercontent.com/97063562/235325269-49cb98a1-3b49-4210-8b0b-ee1c39e0053c.png">

ℹ️ Once the SQL server image is running, we'll need to run the `update-database` command (via package manager console - visual studio) to create the tables via migrations (EF Core).

External Refs.:

- [Deploy and connect to SQL Server Linux Containers - Microsoft Official Doc.](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-docker-container-deployment?view=sql-server-ver16&pivots=cs1-bash)
- [SQL Server connection strings](https://www.connectionstrings.com/sql-server/)

## Setup Splunk locally

Command to run the Splunk image:

```
docker run -d -p 8000:8000 -p 8088:8088 -e "SPLUNK_START_ARGS=--accept-license" -e "SPLUNK_PASSWORD=Myp4ssw0rd!" --name splunk --restart=unless-stopped splunk/splunk:latest
```

ℹ️ The `8088` port is necessary because the HTTP Event Collector is assigned to use this port.

Once the image is up and running, check if the Splunk is running:

`http://localhost:8000`

<img width="755" alt="image" src="https://user-images.githubusercontent.com/97063562/235476908-9b9a8fb2-ff9d-4b76-a041-e017609fcf57.png">

Put the following credentials to log in:

- User: `admin`
- Password: `Myp4ssw0rd!`

<img width="751" alt="image" src="https://user-images.githubusercontent.com/97063562/235477396-dc34ffa2-282c-45f4-a581-f2121cd0a278.png">

## Setup Jaeger

Running docker image:

```
docker run --name jaeger -p 13133:13133 -p 16686:16686 -p 4317:55680 -d --restart=unless-stopped jaegertracing/opentelemetry-all-in-one
```
ℹ️ As we can see above, there are three ports being used by the image:
  - One for healthcheck: `13133`
  - One for UI (we can access via browser): `16686` 
  - The one we're gonna use to send our apps tracing: `4317`