Welcome to the demo-logging-monitoring-api-net6 wiki!

Take a look at the items in the sidebar to get more details about the project.

⚠️ Before reading the sidebar items, it's important to notice the following stuff:

 - The project has some intentional bugs (e.g. EF inconsistent mapping, forced exceptions, etc);
   - So, if you want to test all the endpoints successfully, there are some stuff in the project that needs to be fixed;
 - Not all the methods have logging setup, so feel free to add some more logs over the project;
 - There some different ways of logging with `ILogger<T>` and `LoggerFactory` in this project, just for testing purpose. Check how they work and apply the ones that fits with each real-world scenario.