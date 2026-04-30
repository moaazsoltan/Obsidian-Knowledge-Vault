---
tags:
aliases:
created: 2026-01-01 22:57:54
modified: 2026-02-17 11:15:11
visit-later: true
parent:
uid:
---
```mermaid
sequenceDiagram

actor User

participant WA as :WeatherApp

participant WSF as :WeatherService Factory

Participant ACI as :Acc WeatherApi Adapter

  

User ->>WA: 1: getWeather()

WA ->> WSF: 2: service:= getWeatherForecastService()

WSF ->> ACI: 3: [WeatherServiceAdapter== null ] create()

WA -->> ACI: 4: weatherForecast: getWeatherForecast()
```


```mermaid
sequenceDiagram
actor User
participant WA as wa:WeatherApp
participant SF as :WeatherServiceFactory
participant AD as weatherSvc:AccuWeatherAdapter

User->>WA: getWeather(city)
WA->>SF: weatherSvc := getWeatherService()
alt adapterInstance == null
  SF->>AD: <<create>>
end
SF-->>WA: weatherSvc (as IWeatherService)
WA->>AD: forecast := getForecast(city)
WA-->>User: show(forecast)

```
