# Timer

A simple timer for your MonoBehaviours. Given a timer length and a callback, the callback will be called after that many seconds have elapsed once the timer is started. It is possible to edit its length in the inspector.

Also, it's a type-safe alternative to `Invoke( methodName, delay )`.

### Note

Do not forget to call `timer.OnUpdate()` inside your `MonoBehaviour.Update()` in order to update its internal state.

### Example

```csharp
using UnityEditor;
using BitStrap;

public sealed class MyScript : MonoBehaviour
{
    // Create a timer with a default length of 2 seconds.
    public Timer myTimer = new Timer( 2.0f );

    private void OnTimer()
    {
        Debug.Log( "{0} seconds have elapsed", myTimer.length );
    }

    private void Awake()
    {
        myTimer.onTimer.Register( OnTimer );
    }

    private void Update()
    {
        myTimer.OnUpdate();
    }
}
```