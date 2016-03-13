プロパティ追加：

```csharp
public static List<string> PhoneNumbers { get; set; }
```

コンストラクタ変更：

```csharp
PhoneNumbers = new List<string>();
MainPage = new NavigationPage(new Phoneword.MainPage());
```