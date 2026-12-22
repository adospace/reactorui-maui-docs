---
description: Describes the hooks that store values between renders
---

# State hooks

{% hint style="info" %}
Hooks require **MauiReactor 5**, currently in beta.
{% endhint %}

## UseState

`UseState` takes the initial value, and returns the current value and a function that replaces it and re-renders the component:

```csharp
class LoginForm : HookComponent
{
    public override VisualNode Render()
    {
        var (userName, setUserName) = UseState("");
        var (rememberMe, setRememberMe) = UseState(false);

        return VStack(
            Entry()
                .Text(userName)
                .OnTextChanged(text => setUserName(text)),

            Switch()
                .IsToggled(rememberMe)
                .OnToggled((sender, args) => setRememberMe(args.Value)),

            Button("Login")
                .IsEnabled(userName.Length > 0)
        );
    }
}
```

Some things to know:

* The variable doesn't change when you call the setter. `userName` holds the value of the current render, and the new value arrives with the next one.
* The setter always re-renders the component, even if the new value is equal to the current one.
* You can call the setter from a background thread: the update is moved to the UI thread.
* Replace collections instead of modifying them, for example `setItems([.. items, newItem])`. Changing a list in place doesn't re-render the component, and [effects](effects.md) that depend on the list won't see a change.

## UseReducer

With `UseReducer`, the setter takes a function that receives the current value:

```csharp
class DoubleIncrement : HookComponent
{
    public override VisualNode Render()
    {
        var (counter, updateCounter) = UseReducer(0);

        return Button($"Counter: {counter}", () =>
        {
            updateCounter(c => c + 1);
            updateCounter(c => c + 1); // the counter increases by 2
        });
    }
}
```

With `UseState`, calling `setCounter(counter + 1)` twice would increase the counter by 1, because both calls read the same `counter` variable.

Use `UseReducer` whenever the new value depends on the current one, especially in code that runs later, such as a timer. That code keeps the variables of the render that created it, so `counter` would be out of date.

{% hint style="info" %}
Unlike React's `useReducer`, there are no actions to dispatch. It's equivalent to calling React's state setter with a function.
{% endhint %}

## UseRef

`UseRef` returns an object whose `Current` property keeps its value between renders. Changing it doesn't re-render the component.

A typical use is a reference to a native control:

```csharp
class SearchBox : HookComponent
{
    public override VisualNode Render()
    {
        var entryRef = UseRef<MauiControls.Entry?>();

        return HStack(
            Entry(entry => entryRef.Current = entry),

            Button("Search", () => entryRef.Current?.Focus())
        );
    }
}
```

## UseMemo

`UseMemo` caches a computed value. The function runs again only when one of the values passed after it changes:

```csharp
partial class ProductList : HookComponent
{
    [Prop]
    string[] _products = [];

    public override VisualNode Render()
    {
        var (filter, setFilter) = UseState("");

        var visibleProducts = UseMemo(
            () => _products
                .Where(product => product.Contains(filter, StringComparison.OrdinalIgnoreCase))
                .Order()
                .ToArray(),
            _products, filter);

        return VStack(
            Entry()
                .OnTextChanged(text => setFilter(text)),

            CollectionView()
                .ItemsSource(visibleProducts, product => Label(product))
        );
    }
}
```

Without any value after the function, it runs only once, the first time the component renders.

Values are compared with `Equals`, as described for [effects](effects.md#how-dependencies-are-compared). Use `UseMemo` for expensive work: simple expressions don't need it.
