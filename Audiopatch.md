# Summary

`Audiopatch` is a `ScriptableObject` for SFX. It will pick a semi-random clip from the array and take a random pitch and volume variation that is defined in the bounds of the object instance. it can play on existing `AudioSource`s or it can create a new object with an `AudioSource` which is perfect for SFX when objects get destroyed. It integrates well with `UnityEvent`s making it easy to implement SFX.

# When to use

Low effort system for implementing simple logic SFX.

# How to use

Right click in your project window > Create > ThatAudio > Audiopatch
 
Open the `AudioPatch` in the inspector and fill the `AudioClips` with all audio clips that you would possibly want to play in one occasion (for example, all your foot step variations. Not recommended to put your footsteps and gunshots in one `Audiopatch`).
To hook up your `Audiopatch`, make an `UnityEvent` on a script and `UnityEvent.Invoke` where you want to play the SFX. In the inspector, add a new invoke to the `UnityEvent`, drag in the `Audiopatch` and select one of the `Play` functions that fits what you need.

For testing purposes, there is an `AudiopatchTester` that you can add to any object where you can easily hear the pitch and volume variations.