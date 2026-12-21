---
description: Describes the list of changes present in Version 5 of MauiReactor
---

# What's new in Version 5

Version 5 of MauiReactor targets .NET 11 and .NET MAUI 11. Its main new feature is **hooks**, an additional way to write components. Components based on `Component` and `Component<TState>` keep working as before.

{% hint style="warning" %}
MauiReactor 5 is in **beta**. Version 4 (.NET 10) is the current stable version and is still maintained. To install the beta, see [Getting Started](getting-started.md#using-mauireactor-5-beta).
{% endhint %}

## Hooks

A component that derives from `HookComponent` declares its state directly inside `Render()`, without a state class:

```csharp
class CounterPage : HookComponent
{
    public override VisualNode Render()
    {
        var (counter, setCounter) = UseState(0);

        return ContentPage("Counter Sample",
            VStack(
                Label($"Counter: {counter}"),

                Button("Click To Increment", () => setCounter(counter + 1))
            )
            .Spacing(10)
            .Center()
        );
    }
}
```

`UseReducer`, `UseRef`, `UseMemo` and `UseEffect` are also available, and you can write your own hooks. Start from the [Hooks](components/hooks/README.md) page.

{% hint style="info" %}
Hooks are still experimental: their API may change before the final release.
{% endhint %}

## Keyed children

`WithKey(...)` is now used when a list of children changes. Give each child a key that identifies its item, and the component state and the native control follow the item when the list is reordered, or when items are inserted or removed:

```csharp
class TodoList : HookComponent
{
    public override VisualNode Render()
    {
        var (items, setItems) = UseState(new[] { "Milk", "Bread", "Eggs" });

        return VStack(
            Button("Reverse", () => setItems(items.Reverse().ToArray())),

            VStack(
                items.Select(item => Label(item).WithKey(item)).ToArray()
            )
        );
    }
}
```

Without keys, children are still matched by position, as in the previous versions. See [Lists and keys](components/lists-and-keys.md).

## .NET MAUI 11 features

* `LongPressGestureRecognizer`: see [Gestures](components/gestures.md#long-press)
* Badges on Shell items and toolbar items: `BadgeText`, `BadgeColor` and `BadgeTextColor`. See [Shell](components/controls/shell.md#badges)
* `Window.StatusBarTheme`: see [Window](components/window.md#status-bar-theme)
* `BoxView.Fill`, to paint a box with a brush
* `SwipeItem` icon and text colors
* Pin clustering, map styling and the new click events in `Reactor.Maui.Maps`: see [Map](components/controls/map.md)

## Trimming and Native AOT

`Reactor.Maui` is now marked as trimmable and AOT compatible, so it doesn't add warnings to an app that enables full trimming or Native AOT.

If you fully trim an app that hosts a component inside a XAML page (see [XAML Integration](components/xaml-integration.md)), make sure that the constructor of that component is preserved.

## Upgrading from version 4

1. Install the .NET 11 SDK and the MAUI workload.
2. Replace the `net10.0-*` target frameworks with `net11.0-*`.
3. Set the minimum Android version to API 24 (Android 7.0) or later, as .NET 11 requires:

```xml
<SupportedOSPlatformVersion Condition="$([MSBuild]::GetTargetPlatformIdentifier('$(TargetFramework)')) == 'android'">24.0</SupportedOSPlatformVersion>
```

4. Update the packages. All the MauiReactor packages must have the same version:

```xml
<ItemGroup>
    <PackageReference Include="Microsoft.Maui.Controls" Version="11.0.10" />
    <PackageReference Include="Microsoft.Extensions.Logging.Debug" Version="11.0.0" />
    <PackageReference Include="Reactor.Maui" Version="5.0.0-beta.3" />
</ItemGroup>

<ItemGroup Condition="'$(Configuration)'=='Debug'">
    <PackageReference Include="Reactor.Maui.HotReload" Version="5.0.0-beta.3" />
</ItemGroup>
```

5. Update the hot-reload console:

```
dotnet tool update -g Reactor.Maui.HotReloadConsole --prerelease
```

### Changes to be aware of

* **CollectionView items:** when a cell is recycled to show a different item, the components inside it are now unmounted and mounted again. Previously, the state of the old item could show up in the new one. Keep any state that must survive scrolling in your model or in the page.
* **Keys:** if your code already calls `WithKey(...)`, it now has an effect. Keys must be unique among the children of the same parent.
* **iOS and Mac Catalyst navigation:** .NET MAUI 11 moved `NavigationPage`, `TabbedPage` and `FlyoutPage` to a new handler architecture, and `Appearing` is now raised before a page is pushed. Please test navigation on these platforms, and [open an issue](https://github.com/adospace/reactorui-maui/issues) if something behaves differently from version 4.
