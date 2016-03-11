```csharp
string translatedNumber = "";
TranslateButton.TouchUpInside += (object sender, EventArgs e) => {
  // PhoneTranslator.csを使用してテキストから電話番号に変換します
  translatedNumber = Core.PhonewordTranslator.ToNumber(PhoneNumberText.Text);
  // TextField以外がタップされたらキーボードをDismissします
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