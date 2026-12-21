---
description: Describes what hooks are and how to create a component that uses them
---

# Hooks

{% hint style="info" %}
Hooks require **MauiReactor 5**, currently in beta. They are experimental: the API may change before the final release.
{% endhint %}

Hooks let a component declare its state and side effects directly inside `Render()`. If you know React, the idea is the same.

This is a counter written with a state class:

```csharp
class CounterPageState
{
    public int Counter { get; set; }
}

class CounterPage : Component<CounterPageState>
{
    public override VisualNode Render()
        => ContentPage("Counter Sample",
            VStack(
                Label($"Counter: {State.Counter}"),

                Button("Click To Increment", () => SetState(s => s.Counter++))
            )
        );
}
```

To use hooks, derive from `HookComponent` instead:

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
        );
    }
}
```

Only the way you declare state changes. Controls, `[Prop]`, `[Inject]`, navigation and theming work the same way.

## Available hooks

| Hook | Use it to |
| --- | --- |
| [`UseState`](state.md#usestate) | keep a value between renders and re-render when it changes |
| [`UseReducer`](state.md#usereducer) | same, when the new value depends on the current one |
| [`UseRef`](state.md#useref) | keep a value between renders without re-rendering |
| [`UseMemo`](state.md#usememo) | cache a computed value |
| [`UseEffect`](effects.md) | run code after a render, and clean up after it |

You can combine them into [custom hooks](custom-hooks.md) and share them between components.

## Hooks or a state class?

Both are fully supported, and you can mix them in the same app: a `HookComponent` can contain a `Component<TState>` and vice versa. So you can start using hooks in a single component without touching the rest.

* Hooks fit well in components with a few independent values, and in components that need cleanup, such as timers and event subscriptions.
* A state class is still a good choice when a page has a lot of state, or when the state is a model in its own right.

## The rules

MauiReactor matches each hook to its stored value by the order of the calls, so every render must call the same hooks in the same order. Call them at the top of `Render()`, never inside a condition, a loop or a callback. The compiler reports an error if you break these rules: see [Rules of hooks](rules.md).

## Hot reload

Hook values are preserved when the app is hot-reloaded. Effects run again and memoized values are recomputed, because their code may have changed.

If you add or remove a hook, the hooks before that point keep their values and those after it start over.
