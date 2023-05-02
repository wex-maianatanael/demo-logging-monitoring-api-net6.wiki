The steps covered by this page will let us to setup the environment manually, step by step. Down the road, we're gonna setup the docker compose file, so we'll be able to setup all the environment using only one command.

## Images
- [SQL Server](https://hub.docker.com/_/microsoft-mssql-server) - `docker pull mcr.microsoft.com/mssql/server:2022-latest`
- [Splunk](https://hub.docker.com/r/splunk/splunk) - `docker pull splunk/splunk`
- [Jaeger](https://hub.docker.com/r/jaegertracing/opentelemetry-all-in-one) - `docker pull jaegertracing/opentelemetry-all-in-one`

ℹ️ For the API, you can generate the image locally running the `docker build` command and then run the API image. But, just to simplify things, you can run the `Demo.Api` profile in visual studio, as you can see below:

![image](https://user-images.githubusercontent.com/97063562/235573491-6163767c-5aa6-4f2e-a685-4f44168b2c3c.png)

![image](https://user-images.githubusercontent.com/97063562/235573572-c16ceb0d-5bee-4fb2-b4e6-8196e078c976.png)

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

![image](https://user-images.githubusercontent.com/97063562/235325269-49cb98a1-3b49-4210-8b0b-ee1c39e0053c.png)

ℹ️ Once the SQL server image is running, we'll need to run the `update-database` command (via package manager console - visual studio) to create the tables via migrations (EF Core).

### External Refs.

- [Deploy and connect to SQL Server Linux Containers - Microsoft Official Doc.](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-docker-container-deployment?view=sql-server-ver16&pivots=cs1-bash)
- [SQL Server connection strings](https://www.connectionstrings.com/sql-server/)

## Setup Splunk locally

Command to run the Splunk image:

```
docker run -d -p 8000:8000 -p 8088:8088 -e "SPLUNK_START_ARGS=--accept-license" -e "SPLUNK_PASSWORD=Myp4ssw0rd!" --name splunk --restart=unless-stopped splunk/splunk:latest
```

ℹ️ The `8088` port is necessary because the HTTP Event Collector is assigned to use this port.

Once the image is up and running, check if the Splunk is running:

Url: `http://localhost:8000`

![image](https://user-images.githubusercontent.com/97063562/235476908-9b9a8fb2-ff9d-4b76-a041-e017609fcf57.png)

Put the following credentials to log in:

- User: `admin`
- Password: `Myp4ssw0rd!`

![image](https://user-images.githubusercontent.com/97063562/235477396-dc34ffa2-282c-45f4-a581-f2121cd0a278.png)

### Now it's time to setup the HTTP Event Collector and get the token to integrate the app with Splunk:

1. Go to the menu: `Settings` > `Data inputs`

![image](https://user-images.githubusercontent.com/97063562/235478026-c120e815-121d-434f-bdf6-1554845d096b.png)

2. Setup the `HTTP Event Collector`:

![image](https://user-images.githubusercontent.com/97063562/235478940-91f5533c-0101-4294-b617-92a70df23778.png)

3. Setup `Global Settings` for the `HTTP Event Collector`:

![image](https://user-images.githubusercontent.com/97063562/235479465-5630cc90-81bb-4b47-bf4f-0cd1d5ee46d4.png)

4. Generate a token to be used by our application:

![image](https://user-images.githubusercontent.com/97063562/235479719-9e814a3a-4967-4a9d-94aa-a9ba36acf8aa.png)

5. Let's set a name to our `HTTP Event Collector`:

![image](https://user-images.githubusercontent.com/97063562/235479909-16f02aca-3653-4da0-a71b-9d587ba605f8.png)

6. Select or create the index to our `HTTP Event Collector`:

![image](https://user-images.githubusercontent.com/97063562/235480151-34773a4b-df4c-4cea-8909-b4cdff9a4548.png)

7. Check the setup summary:

![image](https://user-images.githubusercontent.com/97063562/235480314-ff174d2d-c30a-4aa7-bc79-5623250b048b.png)

8. Get the generated token:

![image](https://user-images.githubusercontent.com/97063562/235480365-89dace5c-ac04-4a82-b17e-848bd4a86a73.png)

ℹ️ When working with healthchecks, docker has a DNS to refer to the localhost url:
  - `http://host.docker.internal:<port>/<route>`

## Setup Jaeger locally

Command to run the Jaeger image:

```
docker run --name jaeger -p 13133:13133 -p 16686:16686 -p 4317:55680 -d --restart=unless-stopped jaegertracing/opentelemetry-all-in-one
```
ℹ️ As we can see above, there are three ports being used by the image:
  - One for healthcheck: `13133`
  - One for UI (we can access via browser): `16686` 
  - The one we're gonna use to send our apps tracing: `4317`

Once the docker image is up and running, we can try to access Jaeger:

Url: `http://localhost:16686`

![image](https://user-images.githubusercontent.com/97063562/235535299-ffbe5f39-aaf8-4d06-86cb-0d9b01fc9fc0.png)