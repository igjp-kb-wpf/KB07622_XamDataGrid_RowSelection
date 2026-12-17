# XamDataGrid – 行の選択を可能にする方法

XamDataGrid で、行の選択ができるようにするサンプルです。
`FieldSettings` の `CellClickAction` を `SelectRecord` にすると、セルをクリックしたときにレコード (行) が選択されます。あわせて `AllowEdit` を `False` にして、セルが編集モードにならないようにしています。

詳しい解説は、KB 記事「[XamDataGrid – 行の選択を可能にする方法](https://kb.jp.infragistics.com/?p=7622)」を参照してください。

## ポイント

- [MainWindow.xaml](KB7622_SampleApp1/MainWindow.xaml): `XamDataGrid.FieldSettings` で、`AllowEdit="False"` と `CellClickAction="SelectRecord"` を設定しています。

## 実行方法

Visual Studio でソリューション `KB7622_SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは net6.0-windows で、NuGet パッケージ `Infragistics.WPF.DataGrids` 21.2.9 と `Infragistics.WPF.Editors` 21.2.9 を使います。パッケージの復元には、Infragistics の NuGet フィードが必要です。`dotnet build` でビルドできることを確認しています。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
