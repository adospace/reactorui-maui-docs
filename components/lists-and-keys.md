---
description: Describes how to keep the state of the components in a list that changes
---

# Lists and keys

{% hint style="info" %}
Keys require **MauiReactor 5**, currently in beta. In the previous versions `WithKey` has no effect.
{% endhint %}

To render a list of items, create a component for each of them:

```csharp
class PlayerState
{
    public int Score { get; set; }
}

partial class Player : Component<PlayerState>
{
    [Prop]
    string _name = "";

    public override VisualNode Render()
        => HStack(
            Label($"{_name}: {State.Score}"),
            Button("+1", () => SetState(s => s.Score++))
        )
        .Spacing(10);
}

class PlayersPageState
{
    public string[] Names { get; set; } = ["Anna", "Marco", "Sofia"];
}

class PlayersPage : Component<PlayersPageState>
{
    public override VisualNode Render()
        => ContentPage("Players",
            VStack(
                Button("Add at the top", () => SetState(s => s.Names = [$"Player {s.Names.Length + 1}", .. s.Names])),

                VStack(
                    State.Names
                        .Select(name => new Player().Name(name).WithKey(name))
                        .ToArray()
                )
            )
        );
}
```

`WithKey` tells MauiReactor which item each component belongs to. When the user adds a player at the top, the others keep their scores.

## What happens without keys

Without keys, MauiReactor matches the old and the new children by **position**. The new player would be matched with the first of the old ones, and take the score of "Anna". "Anna" would take the score of "Marco", and so on.

With keys, the children are matched by key, wherever they moved. Both the component state (or its [hooks](hooks/README.md)) and the native control follow the item.

You don't need keys if the list never changes, if items are only added or removed at the end, or if the children have no state of their own.

## Choosing a key

* Use a value that identifies the item, such as its ID in the database. Any object that implements `Equals` works.
* Keys must be unique among the children of the same parent. They can be repeated in other parts of the page.
* Don't use the index of the item: it's the same as having no keys.

{% hint style="info" %}
For long lists, use a [CollectionView](controls/collectionview/README.md), which creates only the visible items. It doesn't need keys: when a cell is reused for another item, its components start from a new state.
{% endhint %}
