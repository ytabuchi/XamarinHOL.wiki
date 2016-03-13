```csharp
using System;
using Android.App;
using Android.Content;
using Android.Runtime;
using Android.Views;
using Android.Widget;
using Android.OS;

namespace Phoneword_Droid
{
 [Activity (Label = "Phoneword_Droid", MainLauncher = true)]
    public class MainActivity : Activity
    {
        protected override void OnCreate (Bundle bundle)
        {
            base.OnCreate (bundle);
            
            // Set our view from the "main" layout resource
            SetContentView (Resource.Layout.Main);
            
            
        }
    }
}
```