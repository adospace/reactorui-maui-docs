---
description: Describes how to respond to taps, swipes, long presses and other gestures
---

# Gestures

Official documentation:\
[https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/gestures/](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/gestures/)

## Gesture methods

The most common gestures are available as methods of any view:

```csharp
class GesturesPage : Component
{
    public override VisualNode Render()
        => ContentPage("Gestures",
            VStack(
                Label("Tap me")
                    .OnTapped(() => Debug.WriteLine("Tapped")),

                Label("Double tap me")
                    .OnTapped(() => Debug.WriteLine("Double tapped"), numberOfTapsRequired: 2),

                Label("Swipe me to the left")
                    .OnSwiped(() => Debug.WriteLine("Swiped"), SwipeDirection.Left),

                Label("Drag me")
                    .OnPanUpdated(args => Debug.WriteLine($"{args.TotalX}, {args.TotalY}")),

                Label("Move the mouse over me")
                    .OnPointerEntered(() => Debug.WriteLine("Entered"))
                    .OnPointerExited(() => Debug.WriteLine("Exited"))
            )
        );
}
```

`OnPinchUpdated` is also available, for zooming.

## Gesture recognizers

You can also add a gesture recognizer as a child of a layout, which gives you access to all of its properties:

```csharp
class RightClickPage : Component
{
    public override VisualNode Render()
        => ContentPage(
            VStack(
                Label("Right click here"),

                TapGestureRecognizer(() => Debug.WriteLine("Right click"))
                    .Buttons(MauiControls.ButtonsMask.Secondary)
            )
        );
}
```

The recognizer has no visual representation: it applies to its parent, in this case the `VStack`.

A recognizer can also be added to a `Span`, to make a part of a text clickable: see [Label](controls/label.md).

## Long press

{% hint style="info" %}
`LongPressGestureRecognizer` requires **MauiReactor 5**, currently in beta.
{% endhint %}

.NET MAUI 11 adds the `LongPressGestureRecognizer`. Add it as a child of the layout that should respond to the gesture, with the minimum duration in milliseconds:

```csharp
class MessageState
{
    public bool IsSelected { get; set; }
}

class Message : Component<MessageState>
{
    public override VisualNode Render()
        => VStack(
            Label("Press and hold to select"),

            LongPressGestureRecognizer(
                () => SetState(s => s.IsSelected = !s.IsSelected),
                minimumPressDuration: 800)
        )
        .BackgroundColor(State.IsSelected ? Colors.LightBlue : Colors.Transparent);
}
```
