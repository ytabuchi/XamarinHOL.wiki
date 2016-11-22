## Xamarin ハンズオン

[ドキュメント、完成品のソリューションを含むレポジトリ](https://github.com/ytabuchi/XamarinHOL/archive/master.zip) をダウンロードしておくことお勧めします。zip 内に、事前作業手順書、ハンズオンドキュメントが含まれています。

### 事前作業

事前作業手順書は ZIP 内のファイル XamarinHandsOn_Prepare_JXUG.pdf か、[こちら](https://github.com/ytabuchi/XamarinHOL/blob/master/XamarinHandsOn_Prepare_JXUG.pdf) をご参照ください。

ハンズオンに参加する前に、Xamarin.Forms プロジェクトをビルドしておいてください。その際に、Windows で Visual Studio を使用している方は、2016/11/21 現在で最新の Xamarin 4.2.1.162 で用意されている Xamarin.Forms テンプレートで作成できる Android プロジェクトで参照されるライブラリが足りないために実行時にエラーとなります。プロジェクトを作成した後で、Xamarin.Forms を最新にアップデートしてください。詳細は

[【緊急】【拡散希望】最新の Xamarin 4.2.1.162 で作成できる Xamarin.Forms のテンプレートは不備があります - Xamarin 日本語情報](http://ytabuchi.hatenablog.com/entry/2016/11/21/170000)

をご参照ください。

また、Xamarin.Forms では Android アプリに様々なライブラリを使用しており、初回ビルド時にそれらをダウンロードします。そのため、Xamarin.Forms の Android アプリのビルドは最初だけかなり時間が掛かりますのでご注意ください。必ず帯域が十分な場所でビルドをしておいてください。
このビルドの最中にキャンセルしてしまった方は、ライブラリが正しくダウンロードできず、次回以降のビルドがエラーになる可能性があります。ビルドをキャンセルしたことがある方は、

`%LOCALAPPDATA%\Xamarin` 

以下の、`Cache`, `Logs`, `Mono for Android`, `MonoTouch` ***以外*** のフォルダをすべて削除し、更に、Xamarin.Forms の Android プロジェクトの `bin`, `obj` フォルダを削除してから、再度ビルドしてください。

これでほぼ大体の問題はクリアできるはずです。

### ハンズオンドキュメント

Mac OS X / Xamarin.iOS でのドキュメントは ZIP 内の XamarinHandsOn_iOS.pdf ファイルをご参照ください。

Windows / Xamarin.Android でのドキュメントは ZIP 内のファイル XamarinHandsOn_Android.pdf をご参照ください。

新規に追加するファイル名やコントロール名を間違えると予期せぬビルドエラーの元になりますので、自信のない方は以下にコピペ用のコードスニペットを用意していますのでご利用ください。コードスニペットには、名前空間の記述が含まれているため、プロジェクト名をドキュメント以外の名前で作成する方はご注意ください。

Visual Studio、Xamarin Studio 共に十分に Intellisense が効きますのでご自身でタイプしても良いですが、タイプするとかなり時間がかかってしまいます。


### 貼り付け用コード

ハンズオンでコピペする用のコードスニペットです。コードを入力する部分でコピペしてご利用ください。同じファイルに順次追加していくような場合は、同じ Wiki 内にコードスニペットを分割して配置しています。ビルドエラーになったり、分からなくなった場合は、そのファイルのその時の完成系のコードをコピペして使用してください。

#### Xamarin.iOS 用

[2章1つ目 PhoneTranslator.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.iOS-2_1-(PhoneTranslator.cs))

[2章2つ目 ViewController.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.iOS-2_2-(ViewController.cs))

[2章2つ目 完成系の ViewController.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.iOS-2_2_all-(ViewController.cs))

[3章1つ目 CallHistoryController.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.iOS-3_1-(CallHistoryController.cs))

[3章2つ目 ViewController.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.iOS-3_2-(ViewController.cs))

[3章2つ目 完成系の ViewController.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.iOS-3_2_all-(ViewController.cs))


#### Xamarin.Android 用

[2章1つ目 PhoneTranslator.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Android-2_1-(PhoneTranslator.cs))

[2章1つ目 MainActivity.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Android-2_2-(MainActivity.cs))

[2章1つ目 完成系の MainActivity.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Android-2_2_all-(MainActivity.cs))

[3章1つ目 String.xml](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Android-3_1-(String.xml))

[3章2つ目 CallHistoryActivity.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Android-3_2-(CallHistoryActivity.cs))

[3章3つ目 MainActivity.cs を修正](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Android-3_3-(MainActivity.cs))

[3章3つ目 完成系の MainActivity.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Android-3_3_all-(MainActivity.cs))

#### Xamarin.Forms 用(Xamarin.iOS, Xamarin.Android 共通)

[4章1つ目 MainPage.xaml](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-4_1-(MainPage.xaml))

[4章2つ目 MainPage.xaml.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-4_2-(MainPage.xaml.cs))

[4章3つ目 App.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-4_3-(App.cs))

[4章4つ目 PhoneTranslator.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-4_4-(PhoneTranslator.cs))

[4章5つ目 IDialer.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-4_5-(IDialer.cs))

[4章6つ目 PhoneDialer.cs(iOS用)](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-4_6_1-(PhoneDialer.cs-(iOS)))

[4章6つ目 PhoneDialer.cs(Android用)](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-4_6_2-(PhoneDialer.cs-(Android)))

[4章6つ目 PhoneDialer.cs(UWP/Windows Phone用)](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-4_6_3-(PhoneDialer.cs-(UWP)))

[5章1つ目 CallHistoryPage.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-5_1-(CallHistoryPage.cs))

[5章2つ目 App.cs 修正](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-5_2-(App.cs))

[5章2つ目 完成系のApp.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-5_2_all-(App.cs))

[5章3つ目 MainPage.xaml に追加](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-5_3-(MainPage.xml-add))

[5章4つ目 MainPage.xaml.cs に追加](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-5_4-(MainPage.xaml.cs-add))

[5章4つ目 完成系の MainPage.xaml.cs](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-5_4_all-(MainPage.xaml.cs))

#### Xamarin.Forms 補足

##### ListView の CustomCell を使用した場合

[C#](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-Additional-1-(CustomCell-with-C%23))

[XAML](https://github.com/ytabuchi/XamarinHOL/wiki/Xamarin.Forms-Additional-2-(CustomCell-with-XAML))

CustomCell を使用したサンプルを [コチラ](https://github.com/ytabuchi/XamarinHOL/tree/master/Xamarin.Forms) にアップしています。

##### Custom Renderer

[コチラ](https://github.com/ytabuchi/Study/tree/master/XF_CustomRenderer)

UWP の角丸は [平野さんのブログ](http://aile.hatenablog.com/entry/2016/03/27/150207) を参照に作り直します。

