---
description: Describes how to write your own hooks and share them between components
---

# Custom hooks

{% hint style="info" %}
Custom hooks require **MauiReactor 5.0.0-beta.3** or later.
{% endhint %}

A custom hook is a method that calls other hooks. It lets you reuse state and effects in several components, or ship them in a library.

Write it as an extension method on the `Hooks` type, with a name that starts with `Use`:

```csharp
public static class ToggleHook
{
    public static (bool Value, Action Toggle) UseToggle(this Hooks hooks, bool initialValue = false)
    {
        var (value, update) = hooks.UseReducer(initialValue);

        return (value, () => update(v => !v));
    }
}
```

Then call it through the `Hooks` property of any `HookComponent`:

```csharp
class DetailsPanel : HookComponent
{
    public override VisualNode Render()
    {
        var (expanded, toggle) = Hooks.UseToggle();

        return VStack(
            Button(expanded ? "Hide details" : "Show details", toggle),

            expanded ? Label("Here are the details") : null
        );
    }
}
```

Each component that calls the hook gets its own state. If a component calls it twice, the two calls are independent.

## Hooks with effects

A custom hook can also use effects, and call other custom hooks. This one returns a value only after it has stopped changing for a while, which is useful to search while the user is typing:

```csharp
public static class DebounceHook
{
    public static T UseDebounce<T>(this Hooks hooks, T value, int milliseconds)
    {
        var (debounced, setDebounced) = hooks.UseState(value);

        hooks.UseEffect(() =>
        {
            var cts = new CancellationTokenSource();
            _ = UpdateAsync(cts.Token);
            return () => cts.Cancel();

            async Task UpdateAsync(CancellationToken token)
            {
                try
                {
                    await Task.Delay(milliseconds, token);
                    setDebounced(value);
                }
                catch (OperationCanceledException)
                {
                }
            }
        }, value, milliseconds);

        return debounced;
    }
}

class SearchPage : HookComponent
{
    public override VisualNode Render()
    {
        var (text, setText) = UseState("");
        var searchText = Hooks.UseDebounce(text, 300);

        return ContentPage("Search",
            VStack(
                Entry()
                    .OnTextChanged(newText => setText(newText)),

                Label($"Searching for: {searchText}")
            )
        );
    }
}
```

## Rules

The [rules of hooks](rules.md) apply to custom hooks too, and the compiler checks them: any method whose name starts with `Use` and that takes `Hooks` as its first parameter is treated as a hook.

Don't keep the `Hooks` value for later use, for example in a callback. It's valid only while the component is rendering, and calling a hook on it afterwards throws an `InvalidOperationException`.
