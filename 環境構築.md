# 環境構築
## 1. Unity のインストール

参考: [デジタルハリウッド - Unityとは？【初心者向け】ダウンロード・インストール方法](https://school.dhw.co.jp/word/cg/Unity_install.html)

使用するエディターのバージョン: Unity 6.0 LTS

指定バージョン: 6000.0.50f1

### 手順概要

Unity Hub をインストール　https://unity3d.com/jp/get-unity/download

Unity Hub から Unity エディター 6000.0.50f1 (LTS) をインストール

必要に応じてモジュール（Android Build Support、iOS Build Support など）を追加

## 2. VS Code を Unity のエディターとして利用

参考記事:

[Zenn - UnityのエディターとしてVSCodeを利用する](https://zenn.dev/iwatos/articles/6a19af30e4cad7)

[Qiita - 【Unity 2019以上】UnityでVisual Studio Codeを使用できるようにする](https://qiita.com/riekure/items/ec35feeef553637a4113)

### 手順概要

Visual Studio Code
 をインストール

VS Code に以下の拡張機能を導入

* [C#](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp)
* [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit)
* [IntelliCode for C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.vscodeintellicode-csharp)
* [.NET Install Tool](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.vscode-dotnet-runtime)
* [Unity for Visual Studio Code](https://aka.ms/vscode-unity)

Unity 側で使用する外部スクリプトエディタを VSCode に設定
Unity の Preferences → External Tools → External Script Editor を “Visual Studio Code” に設定。

## 3. Git ,Git LFS の導入

公式サイト: [Git Large File Storage](https://git-lfs.com/)

### 手順概要

Git をインストール https://gitforwindows.org/

Git LFS をインストール https://git-lfs.com/

```
# wingetでgit, git-lfsをインストール
winget install -e --id Git.Git
winget install -e --id GitHub.GitLFS

# git-lfsのセットアップ
git lfs install
```

