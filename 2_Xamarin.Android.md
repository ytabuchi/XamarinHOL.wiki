### PhoneTranslator.cs (iOS をやっていれば作成済み）

```csharp
using System;
using System.Text;

namespace Core
{
    public static class PhonewordTranslator
    {
        public static string ToNumber(string raw)
        {
            if (string.IsNullOrWhiteSpace(raw))
                return "";
            else
                raw = raw.ToUpperInvariant();
            var newNumber = new StringBuilder();
            foreach (var c in raw)
            {
                if (" -0123456789".Contains(c))
                    newNumber.Append(c);
                else {
                    var result = TranslateToNumber(c);
                    if (result != null)
                        newNumber.Append(result);
                }
                // 数字以外の文字はスキップします。
            }
            return newNumber.ToString();
        }
        static bool Contains (this string keyString, char c)
        {
            return keyString.IndexOf(c) >= 0;
        }
        static int? TranslateToNumber(char c)
        {
            if ("ABC".Contains(c))
                return 2;
            else if ("DEF".Contains(c))
                return 3;
            else if ("GHI".Contains(c))
                return 4;
            else if ("JKL".Contains(c))
                return 5;
            else if ("MNO".Contains(c))
                return 6;
            else if ("PQRS".Contains(c))
                return 7;
            else if ("TUV".Contains(c))
                return 8;
            else if ("WXYZ".Contains(c))
                return 9;
            return null;
        }
    }
}
```

### Main.axml

Main の画面がデザイナーで変更できない場合は以下をソースにコピペ

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <TextView
        android:text="Enter a phoneword:"
        android:textAppearance="?android:attr/textAppearanceLarge"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:id="@+id/textView1" />
    <EditText
        android:id="@+id/PhoneNumberText"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="1-855-Xamarin" />
    <Button
        android:id="@+id/TranslateButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Translate" />
    <Button
        android:id="@+id/CallButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Call" />
</LinearLayout>
```



### MainActivity.cs

最初はこの状態にします。

```csharp
using System;
using Android.App;
using Android.Content;
using Android.Runtime;
using Android.Views;
using Android.Widget;
using Android.OS;

namespace Phoneword.Droid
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
var phoneNumberText = FindViewById<EditText>(Resource.Id.PhoneNumberText);
var translateButton = FindViewById<Button>(Resource.Id.TranslateButton);
var callButton = FindViewById<Button>(Resource.Id.CallButton);
```

TranslateButtonの処理を追加：

```csharp
string translatedNumber = "";
// "Call" を Disable にします
callButton.Enabled = false;
// 番号を変換するコードを追加します。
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
private string translatedNumber = string.Empty;
```

CallButton の処理を追加：

```csharp
callButton.Click += (object sender, EventArgs e) =>
{
    // ShowDialogメソッドの引数に設定した定数 DIALOG_ID_CALL を指定します。
    ShowDialog(DIALOG_ID_CALL);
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
                // "Call" ボタンがクリックされたら電話番号へのダイヤルを試みます。
                var callDialog = new AlertDialog.Builder(this);
                callDialog.SetMessage("Call?");
                callDialog.SetPositiveButton("Call", delegate
                {
                    CallIntent();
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

private void CallIntent()
{
    // 電話への intent を作成します。
    var callIntent = new Intent(Intent.ActionCall);
    callIntent.SetData(Android.Net.Uri.Parse("tel:" + translatedNumber));
    StartActivity(callIntent);
}
```


### MainActivity.cs (現時点での完成形)

```csharp
using System;

using Android.App;
using Android.Content;
using Android.Runtime;
using Android.Views;
using Android.Widget;
using Android.OS;

namespace Phoneword.Droid
{
    [Activity(Label = "Phoneword", MainLauncher = true, Icon = "@drawable/icon")]
    public class MainActivity : Activity
    {
        private const int DIALOG_ID_CALL = 1;
        private string translatedNumber = string.Empty;

        protected override void OnCreate(Bundle bundle)
        {
            base.OnCreate(bundle);

            // Set our view from the "main" layout resource
            SetContentView(Resource.Layout.Main);

            var phoneNumberText = FindViewById<EditText>(Resource.Id.PhoneNumberText);
            var translateButton = FindViewById<Button>(Resource.Id.TranslateButton);
            var callButton = FindViewById<Button>(Resource.Id.CallButton);

            // "Call" を Disable にします
            callButton.Enabled = false;
            // 番号を変換するコードを追加します。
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

            callButton.Click += (object sender, EventArgs e) =>
            {
                // ShowDialogメソッドの引数に設定した定数 DIALOG_ID_CALL を指定します。
                ShowDialog(DIALOG_ID_CALL);
            };

        }

        protected override Dialog OnCreateDialog(int id, Bundle args)
        {
            switch (id)
            {
                case DIALOG_ID_CALL:
                    {
                        // "Call" ボタンがクリックされたら電話番号へのダイヤルを試みます。
                        var callDialog = new AlertDialog.Builder(this);
                        callDialog.SetMessage("Call?");
                        callDialog.SetPositiveButton("Call", delegate
                        {
                            CallIntent();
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

        private void CallIntent()
        {
            // 電話への intent を作成します。
            var callIntent = new Intent(Intent.ActionCall);
            callIntent.SetData(Android.Net.Uri.Parse("tel:" + translatedNumber));
            StartActivity(callIntent);
        }
    }
}
```

### String.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="callHistory">Call History</string>
</resources>
```

### CallHistoryActivity.cs

```csharp
using System;
using System.Collections.Generic;
using Android.App;
using Android.OS;
using Android.Widget;

namespace Phoneword.Droid
{
 [Activity(Label = "@string/callHistory")]
    public class CallHistoryActivity : ListActivity
    {
        protected override void OnCreate(Bundle bundle)
        {
            base.OnCreate(bundle);
            // Create your application here
            var phoneNumbers = Intent.Extras.GetStringArrayList("phone_numbers") ?? new string[0];
            this.ListAdapter = new ArrayAdapter<string>(this, Android.Resource.Layout.SimpleListItem1, phoneNumbers);
        }
    }
}
```

### MainActivity.cs

List<T>用のusing の追加：

```csharp
using System.Collections.Generic;
```

Listインスタンス化：

```csharp
static readonly List<string> phoneNumbers = new List<string>();
Button callHistoryButton;
```

CallHistory Buttonの取得をコードの上の方に記述

```csharp
callHistoryButton = FindViewById<Button> (Resource.Id.CallHistoryButton);
```

CallHistory Buttonのコード追加：

```csharp
callHistoryButton.Click += (sender, e) =>
{
    var intent = new Intent(this, typeof(CallHistoryActivity));
    intent.PutStringArrayListExtra("phone_numbers", phoneNumbers);
    StartActivity(intent);
};
```

AlertDialog.Builder 内の SetNaturalButton コード修正：

```csharp
callDialog.SetPositiveButton("Call", delegate
{
    // 掛けた番号のリストに番号を追加します。
    phoneNumbers.Add(translatedNumber);
    // Call Historyボタンを有効にします。
    callHistoryButton.Enabled = true;
    // 電話のIntentを呼び出します。
    CallIntent();
});
```
