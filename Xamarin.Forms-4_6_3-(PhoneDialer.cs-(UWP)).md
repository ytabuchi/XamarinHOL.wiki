正しいやり方を調べます…

UWPで電話を掛ける（＝Windows 10 Mobileの機能を使用する）には、UWPの拡張ライブラリを追加する必要があります。UWPプロジェクトの参照を右クリックして[参照の追加]を選択し、[Universal Windows > 拡張]から[Windows Mobile Extensions for the UWP（10.0.10586）]を追加してください。

```csharp
using Windows.ApplicationModel.Calls;
using Phoneword.UWP;
using Xamarin.Forms;

[assembly: Dependency(typeof(PhoneDialer))]

namespace Phoneword.UWP
{
    public class PhoneDialer : IDialer
    {
        public bool Dial(string number)
        {
            PhoneCallManager.ShowPhoneCallUI(number, "Phoneword");
            return true;
        }
    }
}
```