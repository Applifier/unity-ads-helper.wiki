# Unity Ads Helper: User Guide - Showing Ads

![Button Example](images/button-example-banner.png)

With the Unity UI system all setup, let's write a script that can be used to show an ad with the UI Button's OnClick UnityEvent, and make the UI Button interactable only when ads are ready.

**Step 1:** Create a new script called _ButtonExample_ and define a `ShowAd` method.

Defining the `zoneId` as a public variable allows us to easily update it from the Inspector. If a zone ID is not specified, the default zone will be used instead.

> _**Note:** A full list of available zone IDs can be found in the [Unity Ads Admin](http://unityads.unity3d.com/admin) under the Monetization Settings tab of your game profile._

**C# Example – ButtonExample.cs**  
```csharp
using UnityEngine;
using System.Collections;

public class ButtonExample : MonoBehaviour
{
	public string zoneId;

	public void ShowAd ()
	{
		UnityAdsHelper.ShowAd(zoneId);
	}
}
```

**JavaScript Example – ButtonExample.js**  
```javascript
#pragma strict

public class ButtonExample extends MonoBehaviour
{
	public var zoneId : String;

	public function ShowAd () : void
	{
		UnityAdsHelper.ShowAd(zoneId);
	}
}
```

**Step 2:** Add the ButtonExample script to the UI Button in your scene.

1. Locate and select the _ShowAdButton_ GameObject.
1. Select **Component > Scripts > Button Example** from the Unity Editor menu.

**Step 3:** Configure the UI Button's OnClick UnityEvent.

1. Locate and select the _ShowAdButton_ GameObject.
1. Locate the OnClick section of the Button component.
1. Press the **+ button** under the OnClick section to add a reference.
1. Select and drag _ShowAdButton_ from the Hierarchy to the target GameObject field.
1. Select **ButtonExample > ShowAd ()** method from the dropdown menu.

![Example OnClick UnityEvent](images/example-onclick.png)

> _**Note:** At this point you can run the game to test out the button. But keep in mind, we're not yet checking to see if ads are ready. We'll do this in the following steps._

**Step 4:** Update the ButtonExample script to handle the interactable state of the UI Button.

**C# Example – ButtonExample.cs**  
```csharp
using UnityEngine;
using UnityEngine.UI;
using System.Collections;

public class ButtonExample : MonoBehaviour
{
	public Text textReady;
	public Text textWaiting;

	public string zoneId;

	private Button _button;

	void Start ()
	{
		_button = GetComponent<Button>();
	}

	void Update ()
	{
		if (_button)
		{
			_button.interactable = UnityAdsHelper.IsReady(zoneId);

			if (textReady) textReady.enabled = _button.interactable;
			if (textWaiting) textWaiting.enabled = !_button.interactable;
		}
	}

	public void ShowAd ()
	{
		UnityAdsHelper.ShowAd(zoneId);
	}
}
```

**JavaScript Example – ButtonExample.js**  
```javascript
#pragma strict
import UnityEngine.UI;

public class ButtonExample extends MonoBehaviour
{
	public var textReady : Text;
	public var textWaiting : Text;

	public var zoneId : String;

	private var _button : Button;

	function Start () : void
	{
		_button = GetComponent.<Button>();
	}

	function Update () : void
	{
		if (_button)
		{
			_button.interactable = UnityAdsHelper.IsReady(zoneId);

			if (textReady) textReady.enabled = _button.interactable;
			if (textWaiting) textWaiting.enabled = !_button.interactable;
		}
	}

	public function ShowAd () : void
	{
		UnityAdsHelper.ShowAd(zoneId);
	}
}
```

**Step 5:** Add UI Text components to the **Text Ready** and **Text Waiting** fields.

1. Locate and select the _ShowAdButton_ GameObject.
1. Expand _ShowAdButton_ in the Hierarchy to view child objects.
1. Select and drag the _ReadyText_ GameObject to the **Text Ready** field.
1. Select and drag the _WaitingText_ GameObject to the **Text Waiting** field.

![Example Button Script](images/example-button-script.png)

Now let's press the **Play** button in the Unity Editor toolbar to run the scene.

Once Unity Ads is initialized, and ad is ready to be shown, the _ShowAdButton_ will become interactable. Pressing the _ShowAdButton_ to show an ad will show a blue placeholder image while in the Unity Editor.

Video ads are only shown when running on iOS or Android devices.

> _**Note:** When running on device, the Unity player is paused while an ad is shown, then un-paused when the ad is hidden. However, in the Unity Editor, the Unity player is not paused._
>
> _To get the same effect in the Unity Editor, you would need to pause the AudioListener and set `Time.timeScale = 0` while the placeholder is shown. Then restore the `Time.timeScale` value and un-pause the AudioListener when the placeholder is hidden._
>
> _You can use `UnityAdsHelper.isShowing` to determine when to pause and un-pause your game while in the Unity Editor._
>
>     #if UNITY_EDITOR
>     AudioListener.pause = UnityAdsHelper.isShowing;
>     Time.timeScale = UnityAdsHelper.isShowing ? 0f : 1f;
>     #endif
