# TweenShader

Interpolate shader properties over time.

In its inspector, configure the tween duration and witch properties you wish to interpolate. Also, you can preview how the tween looks like by pressing either the `Play Forward` or `Play Backward` button and `Clear` to return to the original state.

![TweenShader](https://github.com/bitcake/bitstrap/blob/master/Assets/AssetStoreTools/ScreenShots/Screenshot_TweenShader.png)

For each property, you can set its `to` and `from` state and also its `animation curve`. Beware that `TweenShader` **only** works with properties of type `Color`, `Vector` or `Float`!

### Example Code

From code, you can call `PlayForward()`, `PlayBackward()`, `Stop()` and `Clear()` to play, stop and clear the tween. Also, it's possible to change the `duration` and access its `shaderProperties`.

```csharp
using UnityEngine;
using BitStrap;

public sealed class PlayerDamageFx : MonoBehaviour
{
    public TweenShader tween;

    public void OnReceiveDamage()
    {
        tween.PlayForward();
    }

    public void OnRecoverHealth()
    {
        // Clear() also stops the tween
        tween.Clear();
    }
}
```