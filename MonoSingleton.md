# Summary
`MonoSingleton is an implementation of [the Singleton pattern](https://en.wikipedia.org/wiki/Singleton_pattern). It is both a `MonoBehavior` and Singleton. The advantages of this singleton over the commonly used `public static Instance ` set in the awake is that this implementation has added safety which you would expect from the pattern:
- Makes sure there is only one instance, deletes others
- Will make an instance if there is none
- Persists between scenes

Besides that, a glance on a script file will reveal if it is globally accessible since it inherits from `MonoSingleton`. With the usual simple Instance variable or property, it may not be clear immediately.

# When to use
Make a script globally accessible and ensure only one instance exists.

# How to use
Instead of inheriting from `MonoBehavior`, inherit from `MonoSingleton`. If you want to use the awake function, call `base.Awake` or override `LateAwake` instead. To ensure your serialize fields are synchronised across scenes, it is recommended to use a prefab and have no scene specific overrides. This ensures all settings in the inspector will be the same regardless off which scene is opened first in play mode.