---
description: This page describes how to show a map in MauiReactor
---

# Map

Official documentation:\
[https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/map](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/map)\
\
MauiReactor sample app:\
[https://github.com/adospace/reactorui-maui/tree/main/samples/MauiReactor.MapsDemo](https://github.com/adospace/reactorui-maui/tree/main/samples/MauiReactor.MapsDemo)

## Setup

The map is in a separate package. Install it with the same version as `Reactor.Maui`:

```
dotnet add package Reactor.Maui.Maps
```

Then call `UseMauiMaps()` in your `MauiProgram.cs` file:

```csharp
var builder = MauiApp.CreateBuilder();
builder
    .UseMauiReactorApp<MainPage>()
    .UseMauiMaps();
```

Each platform has its own requirements, such as the Google Maps API key on Android and the location permissions. They are described in the official documentation linked above.

## Pins

Pins are children of the map. In the following example, the user adds a pin by tapping the map, and removes it by tapping the pin:

```csharp
using MauiReactor.Maps;
using Microsoft.Maui.Devices.Sensors;

class MapPageState
{
    public Location[] Locations { get; set; } = [];
}

class MapPage : Component<MapPageState>
{
    public override VisualNode Render()
        => ContentPage("Map",
            new Map
            {
                State.Locations.Select((location, index) =>
                    new Pin()
                        .Location(location)
                        .Label($"Pin {index + 1}")
                        .OnMarkerClicked(() => SetState(s =>
                            s.Locations = s.Locations.Where(l => l != location).ToArray())))
            }
            .OnMapClicked(args => SetState(s => s.Locations = [.. s.Locations, args.Location]))
        );
}
```

`Circle`, `Polygon` and `Polyline` can be added to the map in the same way.

## Clustering

{% hint style="info" %}
Clustering requires **MauiReactor 5**, currently in beta.
{% endhint %}

When a map has many pins, nearby pins can be grouped into a single marker:

```csharp
using MauiReactor.Maps;
using Microsoft.Maui.Devices.Sensors;

partial class StoresPage : Component
{
    [Prop]
    Location[] _stores = [];

    public override VisualNode Render()
        => ContentPage("Stores",
            new Map
            {
                _stores.Select(store =>
                    new Pin()
                        .Location(store)
                        .Label("Store"))
            }
            .IsClusteringEnabled(true)
            .OnClusterClicked(args => Debug.WriteLine($"{args.Pins.Count} stores here"))
        );
}
```

To keep different kinds of pins in separate groups, give each kind its own `ClusteringIdentifier`.
