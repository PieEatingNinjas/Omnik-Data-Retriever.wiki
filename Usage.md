Create a new instance of the Gateway class:

```csharp
var gw = new PieEatingNinjas.OmnikDataRetriever.Gateway();
```


Log in using your personal Omnik Portal credentials:

```csharp
var user = await gw.Login(username, passwd);
```

Next, provide the instance of the `Gateway` class with the `UserData` that was returned from the Login method:

```csharp
gw.SetUserData(user.Data);
```

After this step, you can use the `Gateway` instance to get information about your inverter.

You can retrieve all your plants with their data by calling:

```csharp
var plants = await gw.GetPlantList();
```

To get additional information about a plant, you can call the `GetPlantData` method:

```csharp
var data = await gw.GetPlantData(item.PlantId);
```

## Example

```csharp
var gw = new Gateway();

var userResponse = await gw.Login(username, passwd);

if (userResponse.ErrorCode != 0)
{
    Console.WriteLine(userResponse.ErrorMessage);
    return;
}

gw.SetUserData(userResponse.Data);

var plantsResponse = await gw.GetPlantList();

if (plantsResponse.ErrorCode != 0)
{
    Console.WriteLine(plantsResponse.ErrorMessage);
    return;
}

var plants = plantsResponse.Data;

Console.WriteLine($"Found {plants.Count} plant{(plants.Count == 1 ? "" : "s")}");
foreach (var item in plants.Plants)
{
    Console.WriteLine("Plant data:");
    Console.WriteLine($"Country:\t{item.Country}");
    Console.WriteLine($"City:\t\t{item.City}");
    Console.WriteLine($"Total energy:\t{item.TotalEnergy}kWh");
    Console.WriteLine($"Current power:\t{item.CurrentPower}kW");

    var plantResponse = await gw.GetPlantData(item.PlantId);

    if(plantResponse.ErrorCode != 0)
    {
        Console.WriteLine(plantResponse.ErrorMessage);
        return;
    }

    Console.WriteLine($"Today energy:\t{plantResponse.Data.TodayEnergy}kWh");
}
Console.ReadKey();
```

