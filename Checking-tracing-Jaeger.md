## How to search the logs

1. Once you're authenticated in the Splunk platform (docker image), access the url: 
    - `http://localhost:8000/en-US/app/search/search`
2. In the `New Search` text box, put the following query: `index="main"`
    - This index was defined in the process to setup the `HTTP Event Collector` to integrate Serilog and Splunk.
3. You'll be able to see some logs entries:

![image](https://user-images.githubusercontent.com/97063562/235574641-b616b3a7-0b62-4207-87e2-0145ec74b5ec.png)


