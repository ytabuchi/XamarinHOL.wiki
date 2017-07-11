XAML: 

```xml
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage x:Class="Phoneword.CallHistoryPageXaml"
             xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             Title="Recent Call">
    <StackLayout Orientation="Vertical" VerticalOptions="FillAndExpand">
        <ListView HasUnevenRows="True" ItemsSource="{Binding}">
            <ListView.ItemTemplate>
                <DataTemplate>
                    <ViewCell>
                        <StackLayout Padding="5">
                            <Label Style="{DynamicResource TitleStyle}" Text="{Binding TranslatedNumber}" />
                            <StackLayout Orientation="Horizontal">
                                <Label FontSize="10"
                                       HorizontalOptions="StartAndExpand"
                                       Text="{Binding RawNumber}"
                                       TextColor="Navy" />
                                <Label FontSize="9"
                                       HorizontalOptions="End"
                                       Text="{Binding CallDate, StringFormat='{0:yyyy年MM月dd日 hh時mm分}'}"
                                       TextColor="#666666"
                                       VerticalOptions="End" />
                            </StackLayout>
                        </StackLayout>
                    </ViewCell>
                </DataTemplate>
            </ListView.ItemTemplate>
        </ListView>
    </StackLayout>
</ContentPage>
```

コードビハインドのコンストラクタの `InitializeComponent()` の後に以下を追加

```scharp
this.BindingContext = App.PhoneNumbers;
```
