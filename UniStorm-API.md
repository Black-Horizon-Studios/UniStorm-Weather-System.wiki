# UniStorm API
UniStorm offers tons of useful API to make customizing and altering UniStorm easy. UniStorm’s API is accessible from 2 different scripts. Be sure to use the proper instance when accessing the API.

If you would like to include the UniStorm namespace, so you don't have to reference the manager with _**UniStorm**_.UniStormManager, you will need to include the following namespace at the top of your script.
Changes UniStorm's weather, regardless of conditions, with the transition speed to the weather type parameter.
```c#
using UniStorm;
```

### Table of Contents
   * [Weather API]
   * [Time API]
   * [Volume API]
   * [Seasons API]
   * [System API]
   * [Events API]
   * [Other API]

[Other API]: https://github.com/Black-Horizon-Studios/UniStorm-Weather-System/wiki/UniStorm-API#other
[Events API]: https://github.com/Black-Horizon-Studios/UniStorm-Weather-System/wiki/UniStorm-API#events
[Seasons API]: https://github.com/Black-Horizon-Studios/UniStorm-Weather-System/wiki/UniStorm-API#seasons
[System API]: https://github.com/Black-Horizon-Studios/UniStorm-Weather-System/wiki/UniStorm-API#system
[Volume API]: https://github.com/Black-Horizon-Studios/UniStorm-Weather-System/wiki/UniStorm-API#volume
[Time API]: https://github.com/Black-Horizon-Studios/UniStorm-Weather-System/wiki/UniStorm-API#time
[Weather API]: https://github.com/Black-Horizon-Studios/UniStorm-Weather-System/wiki/UniStorm-API#weather

## Weather

### ChangeWeatherWithTransition
Changes UniStorm's weather, regardless of conditions, with the transition speed to the weather type parameter.
```c#
UniStorm.UniStormManager.Instance.ChangeWeatherWithTransition(UniStorm.WeatherType weatherType);
```

### ChangeWeatherInstantly
Changes UniStorm's weather instantly, regardless of conditions, to the weather type parameter.
```c#
UniStorm.UniStormManager.Instance.ChangeWeatherInstantly(WeatherType weatherType);
```

### RandomWeather
Generates a random weather type, regardless of conditions, from UniStorm's All Weather Type list
```c#
UniStorm.UniStormManager.Instance.RandomWeather();
```

### CurrentWeatherType
Get the name of the current weather type
```c#
string CurrentWeatherTypeName = UniStorm.UniStormSystem.Instance.CurrentWeatherType.WeatherTypeName;
```

### GetWeatherForecastName
Gets the forecasted weather type's name
```c#
string WeatherForecastName = UniStorm.UniStormManager.Instance.GetWeatherForecastName();
```

### GetWeatherForecastHour
Gets the hour that the forecasted weather will change
```c#
int WeatherForecastHour = UniStorm.UniStormManager.Instance.GetWeatherForecastHour();
```

### ChangeWeatherEffectsState
Disables or enables all UniStorm particle effects depending on the ActiveState bool, but does not affect their emission amount.
```c#
UniStorm.UniStormManager.Instance.ChangeWeatherEffectsState(bool ActiveState);
```

### ChangeWeatherSoundsState
Disables or enables all UniStorm weather sounds depending on the ActiveState bool, but does not affect their current volume.
```c#
UniStorm.UniStormManager.Instance.ChangeWeatherSoundsState(bool ActiveState);
```
 
### Temperature
Get the current UniStorm temperature
```c#
int CurrentTemperature = UniStorm.UniStormSystem.Instance.Temperature;
```

***

&emsp;

## Time
### Minute
Get the current UniStorm Minute
```c#
int CurrentMinute = UniStorm.UniStormSystem.Instance.Minute;
```
 
### Hour
Get the current UniStorm Hour
```c#
int CurrentHour = UniStorm.UniStormSystem.Instance.Hour;
```

### Date
Sets UniStorm's Date
```c#
UniStorm.UniStormManager.Instance.SetDate(int Year, int Month, int Day);
```
 
### Time
Sets UniStorm's Time
```c#
UniStorm.UniStormManager.Instance.SetTime (int Hour, int Minute);
```

### CurrentTimeOfDayState
Get the current time of day state
```c#
UniStorm.UniStormSystem.CurrentTimeOfDayEnum CurrentTimeOfDayState = UniStorm.UniStormSystem.Instance.CurrentTimeOfDay;
```

### SetDayLength
Sets the length, in minutes, of UniStorm's days
```c#
UniStorm.UniStormManager.Instance.SetDayLength(int MinuteLength);
```

### SetNightLength
Sets the length, in minutes, of UniStorm's nights
```c#
UniStorm.UniStormManager.Instance.SetNightLength(int MinuteLength);
```

### CurrentDayOfWeek
Gets the current UniStorm day of the week such as Monday, Tuesday, Wednesday, etc.
```c#
System.DayOfWeek CurrentDayOfWeek =  UniStorm.UniStormManager.Instance.GetDate().DayOfWeek;
```

### CurrentDate
Gets the current UniStorm date
```c#
System.Date CurrentDate =  UniStorm.UniStormManager.Instance.GetDate().Date;
```

***

&emsp;

## Volume
### SetMusicVolume
Set UniStorm's Music volume using a value from 0 (Fully muted) to 1 (Full volume).
```c#
UniStorm.UniStormManager.Instance.SetMusicVolume(float Volume);
```

### SetAmbienceVolume
Set UniStorm's Ambience volume using a value from 0 (Fully muted) to 1 (Full volume).
```c#
UniStorm.UniStormManager.Instance.SetAmbienceVolume(float Volume);
```

### SetWeatherVolume
Set UniStorm's Weather volume using a value from 0 (Fully muted) to 1 (Full volume).
```c#
UniStorm.UniStormManager.Instance.SetWeatherVolume(float Volume);
```

***

&emsp;

## Seasons
### CurrentSeason
Get the current season 
```c#
UniStorm.UniStormSystem.CurrentSeasonEnum currentSeason = UniStorm.UniStormSystem.Instance.CurrentSeason;
```

***

&emsp;

## System
### ChangePlayerComponents
Change the player transform and player camera to UniStorm, if they need to be changed or updated.
```c#
UniStorm.UniStormManager.Instance.ChangePlayerComponents(Transform PlayerTransform, Camera CameraSource);
```

***

&emsp;

## Events
It is recommended that events be assigned on start and not used in update functions. 

### OnHourChangeEvent
Sets an event for the OnHourChangeEvent that can call functions each hour.
```c#
UniStorm.UniStormSystem.Instance.OnHourChangeEvent.AddListener(() => YourFunctionEvent());
```

### OnDayChangeEvent
Sets an event for the OnDayChangeEvent that can call functions each day. 
```c#
UniStorm.UniStormSystem.Instance.OnDayChangeEvent.AddListener(() => YourFunctionEvent());
```

### OnMonthChangeEvent
Sets an event for the OnMonthChangeEvent that can call functions each month
```c#
UniStorm.UniStormSystem.Instance.OnMonthChangeEvent.AddListener(() => YourFunctionEvent());
```

### OnYearChangeEvent
Sets an event for the OnYearChangeEvent that can call functions each year 
```c#
UniStorm.UniStormSystem.Instance.OnYearChangeEvent.AddListener(() => YourFunctionEvent());
```

### OnWeatherChangeEvent
Sets an event for the OnWeatherChangeEvent that can call functions each time the weather changes 
```c#
UniStorm.UniStormSystem.Instance.OnWeatherChangeEvent.AddListener(() => YourFunctionEvent());
```

***

&emsp;

## Other
### ChangeMoonPhaseColor
Changes UniStorm's moon phase color. The updated color will be applied at noon when UniStorm's moon is updated.
```c#
UniStorm.UniStormManager.Instance.ChangeMoonPhaseColor(Color MoonPhaseColor)
```
