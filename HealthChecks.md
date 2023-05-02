## Overview

Just as an example, we've implemented a healthcheck to guarantee our database (EF Context) is working.

## EF DbContext health check

`Program.cs` class:

 - Adding the service:

<img width="450" alt="image" src="https://user-images.githubusercontent.com/97063562/235537775-3f7f40cc-281d-4d2c-9e23-23b0e2661906.png">

 - Adding the middleware:

<img width="450" alt="image" src="https://user-images.githubusercontent.com/97063562/235537802-4798dab3-a08b-4062-8251-68f9517bff6e.png">

 - Accessing the healthcheck in the browser:

<img width="520" alt="image" src="https://user-images.githubusercontent.com/97063562/235536103-b8cda659-b9a6-49f9-ab65-9207d6c42a34.png">

## External Refs.

For more details about implementing healthchecks:

 - [AspNetCore.Diagnostics.HealthChecks](https://github.com/Xabaril/AspNetCore.Diagnostics.HealthChecks) - Github
   - This repo has very interesting features, including a UI to handle healthchecks which we can use to implement different types of healthchecks to our applications.