---
description: Describes how to run code after a render and how to clean up
---

# Effects

{% hint style="info" %}
Hooks require **MauiReactor 5**, currently in beta. This page describes 5.0.0-beta.3: in earlier betas, `UseEffect` without dependencies ran only once.
{% endhint %}

`UseEffect` runs code after the component has rendered. Use it to connect the component to something outside of it: a timer, an event, a service call.

## When an effect runs

The values you pass after the function, called _dependencies_, decide when the effect runs:

| Call | Runs |
| --- | --- |
| `UseEffect(() => ...)` | after every render |
| `UseEffect(() => ..., [])` | once, after the first render |
| `UseEffect(() => ..., a, b)` | after the first render, and when `a` or `b` changes |

{% hint style="warning" %}
Don't confuse the first two. An effect without dependencies that sets the state re-renders the component, which runs the effect again, and so on forever.
{% endhint %}

## Cleaning up

An effect can return a function that undoes what the effect did. This component subscribes to an event and unsubscribes from it:

```csharp
class ConnectionStatus : HookComponent
{
    public override VisualNode Render()
    {
        var (access, setAccess) = UseState(Connectivity.Current.NetworkAccess);

        UseEffect(() =>
        {
            void OnChanged(object? sender, ConnectivityChangedEventArgs args)
                => setAccess(args.NetworkAccess);

            Connectivity.Current.ConnectivityChanged += OnChanged;

            return () => Connectivity.Current.ConnectivityChanged -= OnChanged;
        }, []);

        return Label(access == NetworkAccess.Internet ? "Online" : "Offline");
    }
}
```

The cleanup runs:

* before the effect runs again;
* when the component is removed. For a page, this happens when it's popped from the navigation stack.

## Example: a timer

The effect depends on `running`, so it restarts each time the user presses the button:

```csharp
class TimerPage : HookComponent
{
    public override VisualNode Render()
    {
        var (seconds, updateSeconds) = UseReducer(0);
        var (running, setRunning) = UseState(false);

        UseEffect(() =>
        {
            if (!running)
            {
                return () => { };
            }

            var cts = new CancellationTokenSource();
            _ = TickAsync(cts.Token);
            return () => cts.Cancel();

            async Task TickAsync(CancellationToken token)
            {
                try
                {
                    while (true)
                    {
                        await Task.Delay(1000, token);
                        updateSeconds(s => s + 1);
                    }
                }
                catch (OperationCanceledException)
                {
                }
            }
        }, running);

        return ContentPage("Timer",
            VStack(
                Label($"{seconds} seconds"),

                Button(running ? "Pause" : "Start", () => setRunning(!running))
            )
            .Center()
        );
    }
}
```

The timer uses [`UseReducer`](state.md#usereducer) because its loop outlives the render that started it: with `UseState`, it would always add 1 to the same old value.

## Example: loading data

An effect can't be an async function that returns a cleanup. Start the async work from the effect, and cancel it in the cleanup:

```csharp
partial class CustomerPage : HookComponent
{
    [Prop]
    int _customerId;

    [Inject]
    ICustomerService _customers;

    public override VisualNode Render()
    {
        var (name, setName) = UseState<string?>(null);

        UseEffect(() =>
        {
            var cts = new CancellationTokenSource();
            _ = LoadAsync(cts.Token);
            return () => cts.Cancel();

            async Task LoadAsync(CancellationToken token)
            {
                try
                {
                    var customerName = await _customers.GetNameAsync(_customerId, token);
                    if (!token.IsCancellationRequested)
                    {
                        setName(customerName);
                    }
                }
                catch (OperationCanceledException)
                {
                }
            }
        }, _customerId);

        return ContentPage(
            Label(name ?? "Loading...")
        );
    }
}
```

When the customer changes, the previous request is cancelled, so a slow response can't replace a newer one. Handle the other exceptions of your service inside the async function: nothing awaits it, so they would go unnoticed.

{% hint style="warning" %}
Avoid passing an `async` lambda directly to `UseEffect`. It compiles as `async void`: an exception inside it can crash the app, and it can't return a cleanup.
{% endhint %}

## How dependencies are compared

Dependencies are compared with `Equals`:

* numbers, strings, enums and records are compared by value;
* other classes, including lists and arrays, are compared by reference, unless they override `Equals`. An item added to an existing list isn't detected: create a new list instead.

React compares objects by reference only, so a new record with the same content is a change in React but not here.

Pass every value that the effect uses and that can change between renders. The compiler doesn't check this for you: with a missing dependency, the effect keeps working with old values.

{% hint style="info" %}
Calls with one or two dependencies don't allocate memory to compare them. This matters only in components that render very often.
{% endhint %}

## Order of execution

Effects run when MauiReactor has finished updating the native controls. In detail:

* effects of child components run before those of their parent;
* within a component, all the cleanups run first, then the effects, in the order you wrote them;
* if an effect throws an exception, the effects of the other components still run.
