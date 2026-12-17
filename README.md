# Visual Studio 2022でインフラジスティックスのASP.NET Web Formsコントロールにスタイルが適用されない

Visual Studio 2022 で、Infragistics の ASP.NET Web Forms コントロールにスタイルが自動で適用されないときの対処をまとめたサンプルです。
Infragistics のスタイルライブラリを `ig_res/Default` にコピーし、`Web.config` でアプリケーションスタイリングを有効にします。

詳しい解説は、KB 記事「[Visual Studio 2022でインフラジスティックスのASP.NET Web Formsコントロールにスタイルが適用されない](https://kb.jp.infragistics.com/?p=9386)」を参照してください。

## ポイント

- [Web.config](KB9386_WebApplication1/Web.config): `configSections` に `infragistics.web` セクションを定義し、`<infragistics.web enableAppStyling="true" styleSetName="Default" styleSetPath="~/ig_res/" />` で、スタイリングを有効にしています。
- [ig_res/Default](KB9386_WebApplication1/ig_res/Default): Infragistics のスタイルライブラリ (CSS と画像) をそのままコピーしたものです。
- [WebForm1.aspx](KB9386_WebApplication1/WebForm1.aspx): スタイルの適用を確認するための `WebMonthView` を置いています。

## 実行方法

Visual Studio でソリューション `KB9386_WebApplication1.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 です。Infragistics の ASP.NET コントロール (バージョン 22.1) がインストールされている必要があります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
