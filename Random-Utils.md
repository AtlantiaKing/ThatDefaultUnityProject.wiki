# Summary
Utilities for weighted random elements. Used if you want randomness but have some elements be more common than others.

# When to use
Random element of list, loot tables, capture chances and many other cases where you want random.

# How to use

Let's say we have 3 rarities for a item drop: common, rare and legendary. We want more common than rare and more rare than legendary. If you want to setup the random code for that, you can simplify it with the random utils:
```cs
public enum class Rarity { Common, Rare, Legendary };

public class LootManager
{
// ...

public Rarity GetRarity()
{
    return RandomUtils.GetWeightedRandom(new WeightedValue<Rarity>(Rarity.Common,10.0f),new WeightedValue<Rarity>(Rarity.Rare, 1.0f), new WeightedValue<Rarity>(Rarity.Legendary, 0.1f));
}
}
```

You have a list of audio clips and want to play a random one:
```cs
_audioSource.Clip = _audioClips.GetRandomValue();
_audioSource.Play();
```

We're making a turn based strategy game and want to know if an attack hit
```cs
if (RandomUtils.YesOrNo(1.0f,0.5f))
{
//...
}
```