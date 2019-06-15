Deploying IGX SDK games to mobile using Unity will give you access to a debug logging console that you can log text strings to and display on-device. This is great for debugging awkward issues across different devices. The Debugging service is automatically created for you when you create the Unity vendor via default service creation:

```
if (FBInstant.ext !== undefined) // Make sure that IGX is available
{
    FBInstant.createDefaultServices("unity");
}
```

You can now access the debugging services via FBInstant.ext.debug. The following functions are available:

<ul>
<li>FBInstant.ext.debug.clear() - Clears the debug log</li>
<li>FBInstant.ext.debug.log(string) - Sends a string to the debug log</li>
<li>FBInstant.ext.debug.show(show) - Shows / hides the debug log overlay, show is a boolean that specifies the visible state</li>
</ul>



