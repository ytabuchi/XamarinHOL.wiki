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