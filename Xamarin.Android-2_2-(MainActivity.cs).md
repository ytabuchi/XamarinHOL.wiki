最初はこれで上書き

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

コントロール取得：

```csharp
// ロードされたレイアウトから UI コントロールを取得します。
EditText phoneNumberText = FindViewById<EditText>(Resource.Id.PhoneNumberText);
Button translateButton = FindViewById<Button>(Resource.Id.TranslateButton);
Button callButton = FindViewById<Button>(Resource.Id.CallButton);
```

TranslateButtonの処理を追加：

```csharp
// "Call" を Disable にします
callButton.Enabled = false;
// 番号を変換するコードを追加します。
string translatedNumber = string.Empty;
translateButton.Click += (object sender, EventArgs e) =>
{
    // ユーザーのアルファベットの電話番号を電話番号に変換します。
    translatedNumber = Core.PhonewordTranslator.ToNumber(phoneNumberText.Text);
    if (String.IsNullOrWhiteSpace(translatedNumber))
    {
        callButton.Text = "Call";
        callButton.Enabled = false;
    }
    else
    {
        callButton.Text = "Call " + translatedNumber;
        callButton.Enabled = true;
    }
};
```

CallButton の処理を追加する前に class 変数を追加：

```csharp
private const int DIALOG_ID_CALL = 1;
```

CallButton の処理を追加：

```csharp
callButton.Click += (object sender, EventArgs e) =>
{
    // ShowDialogメソッドの引数に設定した定数 DIALOG_ID_CALL を指定します。
    Bundle args = new Bundle();
    args.PutString("translatedNumber", translatedNumber);
    ShowDialog(DIALOG_ID_CALL, args);
};
```

OnCreate メソッドの後に Dialog の OnCreateDialog を override：

```csharp
protected override Dialog OnCreateDialog(int id, Bundle args)
{
    switch (id)
    {
        case DIALOG_ID_CALL:
            {
                Button callHistoryButton = FindViewById<Button>(Resource.Id.CallHistoryButton);
                string translatedNumber = args.GetString("translatedNumber");

                // "Call" ボタンがクリックされたら電話番号へのダイヤルを試みます。
                var callDialog = new AlertDialog.Builder(this);
                callDialog.SetMessage("Call " + translatedNumber + "?");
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
                callDialog.SetNegativeButton("Cancel", delegate { });
                // アラートダイアログを表示し、ユーザーのレスポンスを待ちます。
                return callDialog.Create();
            }
        default:
            break;
    }

    return base.OnCreateDialog(id);
}
```
