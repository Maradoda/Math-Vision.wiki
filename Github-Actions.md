# Github Actionsのビルド利用方法

画像を交えて簡単にActionsビルドの方法を書いていきます。

## 1. Actionsの画面まで移動

<img width="1074" height="589" alt="スクリーンショット 2025-09-02 005040" src="https://github.com/user-attachments/assets/b090a097-cea9-447b-b70a-be7901b9ccfe" />

アンドロイドのAPKファイルをビルドしたいなって思ったら今までの自分の変更をGithubに挙げて、Actionsという項目をクリックして進みます。

## 2. ビルド方法とブランチの選択

<img width="1639" height="487" alt="スクリーンショット 2025-09-02 011507" src="https://github.com/user-attachments/assets/512c6d0a-e225-4a97-907b-b57c25499890" />

### ①

左の二項目
* 上のほうがSelf-Hosted（そこそこ早いほう、現時点で1m30s~2m）
> [!WARNING]
> 複数のworkflowを実行できないため、もし別の方が使っている場合は終わってから実行してください。
* 下がGithubの無料マシン（現時点で7m~10m）

どちらかをクリックすると左のテーブルの一番上に`Run workflow`が出てきます。

### ②

さっき出した`Run workflow`をクリックすると、Branchの選択と`Run workflow`ボタンが出てきます。
ここで、ビルドしたいBranchを選択し、実行！！

黄色のくるくるが出ている間は実行中、赤は失敗、緑になると成功。

<img width="1636" height="810" alt="スクリーンショット 2025-09-02 013755" src="https://github.com/user-attachments/assets/52cde45e-bdaf-4b1e-a543-bd6e34d5efc0" />

## 3. 成果物の獲得

実行したWorkflowをクリックすると詳細画面に飛びます。色々出てきますが、気にするべきなのはArtifactsの項目。
これをダウンロードして解凍し、中にあるapkファイルをスマホに入れて実行するとインストールできます。

<img width="1300" height="540" alt="image" src="https://github.com/user-attachments/assets/e8274f93-874e-42f1-ae9e-f1c1de277873" />
