TranslateButton の処理を追加：

```csharp
string translatedNumber = "";
TranslateButton.TouchUpInside += (object sender, EventArgs e) => {
  // PhoneTranslator.csを使用してテキストから電話番号に変換します
  translatedNumber = Core.PhonewordTranslator.ToNumber(PhoneNumberText.Text);
  // TextFieldがタップされたらキーボードを表示します
  PhoneNumberText.ResignFirstResponder ();

  if (translatedNumber == "") {
    CallButton.SetTitle ("Call", UIControlState.Normal);
    CallButton.Enabled = false;
    } 
  else {
    CallButton.SetTitle ("Call " + translatedNumber, UIControlState.Normal);
    CallButton.Enabled = true;
    }
};
```

CallButton の処理を追加：

```csharp
CallButton.TouchUpInside += (object sender, EventArgs e) => {
  var url = new NSUrl ("tel:" + translatedNumber);
    // 標準の電話アプリを呼び出すためにtel:のプリフィックスでURLハンドラーを使用します
    // できない場合はAlertViewを呼び出します。
  if (!UIApplication.SharedApplication.OpenUrl (url)) {
      var av = new UIAlertView ("Not supported",
                  "Scheme 'tel:' is not supported on this device",
                  null,
                  "OK",
                  null);
      av.Show ();
  }
};
```