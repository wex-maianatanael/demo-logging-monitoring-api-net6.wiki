🚧 

## Setup HTTP Event Collector and get the token to integrate the app with Splunk

Go to the menu: `Settings` > `Data inputs`

<img width="540" alt="image" src="https://user-images.githubusercontent.com/97063562/235478026-c120e815-121d-434f-bdf6-1554845d096b.png">

Setup the `HTTP Event Collector`:

<img width="755" alt="image" src="https://user-images.githubusercontent.com/97063562/235478940-91f5533c-0101-4294-b617-92a70df23778.png">

Setup `Global Settings` for the `HTTP Event Collector`:

<img width="852" alt="image" src="https://user-images.githubusercontent.com/97063562/235479465-5630cc90-81bb-4b47-bf4f-0cd1d5ee46d4.png">

Generate a token to be used by our application:

<img width="909" alt="image" src="https://user-images.githubusercontent.com/97063562/235479719-9e814a3a-4967-4a9d-94aa-a9ba36acf8aa.png">

Let's set a name to our `HTTP Event Collector`:

<img width="716" alt="image" src="https://user-images.githubusercontent.com/97063562/235479909-16f02aca-3653-4da0-a71b-9d587ba605f8.png">

Select or create the index to our `HTTP Event Collector`:

<img width="718" alt="image" src="https://user-images.githubusercontent.com/97063562/235480151-34773a4b-df4c-4cea-8909-b4cdff9a4548.png">

Check the setup summary:

<img width="668" alt="image" src="https://user-images.githubusercontent.com/97063562/235480314-ff174d2d-c30a-4aa7-bc79-5623250b048b.png">

Get the generated token:

<img width="669" alt="image" src="https://user-images.githubusercontent.com/97063562/235480365-89dace5c-ac04-4a82-b17e-848bd4a86a73.png">

ℹ️ When working with healthchecks, docker has a DNS to refer to the localhost url:
  - `http://host.docker.internal:<port>/<route>`