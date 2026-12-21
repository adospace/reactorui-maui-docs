---
description: Describes the rules to follow when calling hooks and the related compiler errors
---

# Rules of hooks

{% hint style="info" %}
Hooks require **MauiReactor 5**, currently in beta.
{% endhint %}

MauiReactor finds the value of each hook by the order of the calls. If a render skips a hook, all the hooks after it would get the wrong value. So call hooks:

* only from `Render()`, or from a [custom hook](custom-hooks.md);
* always, and in the same order.

The `Reactor.Maui` package includes an analyzer that reports a compiler error when you break a rule. No configuration is needed.

## MRH001: hook called outside Render

Hooks can't be called from event handlers, constructors or life-cycle methods such as `OnMounted`.

```csharp
class CounterView : HookComponent
{
    protected override void OnMounted()
    {
        UseState(0); // MRH001
        base.OnMounted();
    }

    public override VisualNode Render() => Label();
}
```

**Fix:** call the hook in `Render()`. To run code when the component is mounted, use [`UseEffect`](effects.md) with `[]`.

## MRH002: hook called conditionally

```csharp
partial class DetailsView : HookComponent
{
    [Prop]
    bool _isEditable;

    public override VisualNode Render()
    {
        if (_isEditable)
        {
            var (text, setText) = UseState(""); // MRH002

            return Entry().Text(text).OnTextChanged(t => setText(t));
        }

        return Label();
    }
}
```

**Fix:** call the hook before the condition, or move that part to its own component. For an effect, put the condition inside the effect.

## MRH003: hook called in a loop

```csharp
partial class CheckList : HookComponent
{
    [Prop]
    string[] _items = [];

    public override VisualNode Render()
    {
        var rows = new List<VisualNode>();

        foreach (var item in _items)
        {
            var (done, setDone) = UseState(false); // MRH003
            rows.Add(Button(done ? $"{item} (done)" : item, () => setDone(!done)));
        }

        return VStack(rows.ToArray());
    }
}
```

**Fix:** create a component for the single item, so that each one has its own state. Add a [key](../lists-and-keys.md) so that the state follows the item when the list changes:

```csharp
partial class CheckListItem : HookComponent
{
    [Prop]
    string _text = "";

    public override VisualNode Render()
    {
        var (done, setDone) = UseState(false);

        return Button(done ? $"{_text} (done)" : _text, () => setDone(!done));
    }
}

partial class CheckList : HookComponent
{
    [Prop]
    string[] _items = [];

    public override VisualNode Render()
        => VStack(
            _items.Select(item => new CheckListItem().Text(item).WithKey(item)).ToArray()
        );
}
```

## MRH004: hook called inside a nested function

A lambda or a local function runs at a different time than the render.

```csharp
class SaveButton : HookComponent
{
    public override VisualNode Render()
        => Button("Save", () =>
        {
            UseState(false); // MRH004
        });
}
```

**Fix:** call the hook at the top of `Render()`, and use its value or its setter inside the lambda. To share code that calls hooks, write a [custom hook](custom-hooks.md).

## Differences from React

* Calling a state setter always re-renders the component, even with an equal value.
* Dependencies are compared with `Equals`, so records with the same content are equal.
* `UseMemo` without dependencies computes its value once, not on every render.
* `UseReducer` takes a function that updates the value: there are no actions to dispatch.
