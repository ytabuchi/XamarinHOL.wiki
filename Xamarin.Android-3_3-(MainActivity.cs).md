List<T>用のusing の追加：

```csharp
using System.Collections.Generic;
```

Listインスタンス化：

```csharp
static readonly List<string> phoneNumbers = new List<string>();
```

CallHistory Buttonのコード追加：

```csharp
Button callHistoryButton = FindViewById<button> (Resource.Id.CallHistoryButton);
callHistoryButton.Click += (sender, e) =>
{
    var intent = new Intent(this, typeof(CallHistoryActivity));
    intent.PutStringArrayListExtra("phone_numbers", phoneNumbers);
    StartActivity(intent);
};
```

AlertDialogBuild 内の Natural Button コード修正：

```csharp
callDialog.SetNeutralButton("Call", delegate
{
    // 掛けた番号のリストに番号を追加します。
    phoneNumbers.Add(translatedNumber);
    // Call History ボタンを有効にします。
    callHistoryButton.Enabled = true;
    // 電話への intent を作成します。
    var callIntent = new Intent(Intent.ActionCall);
    callIntent.SetData(Android.Net.Uri.Parse("tel:" + translatedNumber));
    StartActivity(callIntent);
});
```