# Unity Ads Helper: User Guide - Button

![Unity UI Button](images/button-ui-banner.png)

In this section, we'll create and configure a Unity UI Button for use with this example.

**Step 1:** Start by creating a new Unity UI Button in your scene. Creating a new UI Button will also add a UI Canvas and EventSystem to your scene if they don't already exist.

1. Select **GameObject > UI > Button** from the Unity Editor menu.
1. Press the **T key** to switch to using the Rect Transform Tool.
1. Select and drag the UI Button to the center of the UI Canvas.

**Step 2:** Customize the UI Button for use with this example.

1. Rename the new UI Button to _ShowAdButton_.
1. Expand _ShowAdButton_ in the Hierarchy to view child objects.
1. Locate and select the GameObject named _Text_.
1. Rename the _Text_ GameObject to _ReadyText_.
1. Enter "Show Default Ad" into the **Text** field of the Text component.

![Example Scene](images/example-scene.png)

**Step 3:** Create a non-interactable version of the button text.

1. Locate and select the GameObject named _ReadyText_.
1. Select **Edit > Duplicate** to create a duplicate GameObject.
1. Rename the duplicate GameObject to _WaitingText_.
1. Enter "Waiting..." into the **Text** field of the the Text component.
1. Disable the Text component of the GameObject for the time being.

![Example Hierachy](images/example-hierarchy.png)
![Example ReadyText](images/example-waitingtext.png)

**Step 4:** Configure the UI Canvas to scale with screen size.

1. Locate and select the GameObject named _Canvas_.
1. Set the **UI Scale Mode** of the Canvas Scaler to **Scale With Screen Size**.
1. Set the **Match** value to **0.5** between Width and Height.

![Example Canvas Scaler](images/example-canvas-scaler.png)

> _**Note:** Be sure to check out the Unity UI system [Tutorials](http://unity3d.com/learn/tutorials/modules/beginner/ui) and [Docs](http://docs.unity3d.com/Manual/UISystem.html) to learn more._
