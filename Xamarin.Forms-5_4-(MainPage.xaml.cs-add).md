OnCall メソッド内：

```csharp
App.PhoneNumbers.Add (translatedNumber);
callHistoryButton.IsEnabled = true;
```

OnCallHistory メソッド追加：

```csharp
void OnCallHistory(object sender, EventArgs e)
{
    Navigation.PushAsync (new CallHistoryPage ());
}
```

