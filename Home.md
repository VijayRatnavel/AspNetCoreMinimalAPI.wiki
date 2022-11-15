# Welcome to the ASP.NET Core 7.0 - Minimal API wiki!

To get started with minimal API, you need to make sure that.NET 7 is installed and then you can scaffold an API via the command line.

Open a windows PowerShell command prompt.
Create your main solution directory: WeatherForecast
Issue the following command. This command helps you scaffold a webapi project.

_dotnet new webapi -o WeatherForecast.API_

_cd WeatherForecast.API_

_dotnet build_

_dotnet run_

Now the webapi is listening on: http://localhost:PORT

To see the api responding, open a web browser, (or use Postman), and browse to:

[
  {
    "date": "2022-11-15",
    "temperatureC": 19,
    "temperatureF": 66,
    "summary": "Hot"
  },
  {
    "date": "2022-11-16",
    "temperatureC": 14,
    "temperatureF": 57,
    "summary": "Scorching"
  },
  {
    "date": "2022-11-17",
    "temperatureC": 47,
    "temperatureF": 116,
    "summary": "Chilly"
  },
  {
    "date": "2022-11-18",
    "temperatureC": 26,
    "temperatureF": 78,
    "summary": "Sweltering"
  },
  {
    "date": "2022-11-19",
    "temperatureC": -6,
    "temperatureF": 22,
    "summary": "Sweltering"
  }
]

Next create a Unit test to test the response from the webapi controller actions.

In your terminal, navigate into the WeatherForecast Project folder:
Issue the following command. This command helps you scaffold a webapi project.
This will create the "xUnit Test Project".

_dotnet new xunit -o WeatherForecast.Tests_

Issue the following command to add the projects to the solution file:

_dotnet sln add .\WeatherForecast.API\ .\WeatherForecast.Tests\_

place a "reference" to our WeatherForecast.API project in the WeatherForecast.Tests project, 
this will enable us to reference the WeatherForecast.API project and “test” it from our WeatherForecast.Tests project. 

_cd WeatherForecast.API_

_dotnet add reference ..\WeatherForecast.API\_

Now build both projects, (ensure you are still in the root solution folder), by issuing:

_dotnet build_

Run the API and Unit Test

_dotnet test --logger:"console;verbosity=detailed"_

