DLC Merger
~~~~~~~~~~

バージョン:  1.7
作者:        Argent77

ダウンロード: https://github.com/Argent77/A7-DlcMerger/releases
ディスカッション: https://forums.beamdog.com/discussion/71305


概要
~~~~

Enhanced Editionゲームは、自己完結型のDLCアーカイブを使用してコンテンツを追加または変更できる機能を提供しています。
最もよく知られている例は、GOGおよびSteamプラットフォームでDLCアーカイブとして提供される「Siege of Dragonspear」拡張です。

この配布方法の欠点は、DLCアーカイブに含まれるファイルは簡単にアクセスできず、DLC全体を再作成せずにさらに変更することができないため、ゲームをModする能力が制限されることです。このModは、DLCをメインゲームにマージすることで、この制限を解決しようとします。Modは3つのオプションを提供します。BG:EEに「Siege of Dragonspear」を特別にマージしたり、ユーザー定義のDLCアーカイブをマージしたり、ゲームの検索パスで見つかったすべてのDLCをマージしたりできます。

「DLC Merger」は「modmerge」の代替として意図されています。Beamdogの開発者によって開発されたそのツールは、Siege of DragonspearをModding可能にする唯一の方法でした。しかし、modmergeとは異なり、このModはプラットフォームに依存せず、他のWeiDU Modのスタックにシームレスに適合します。任意のDLCアーカイブをマージでき、マージ操作全体を元に戻すオプションを提供します。


インストール
~~~~~~~~~~~~

これはWeiDU Modであり、非常に簡単にインストールできます。ダウンロードしたアーカイブをゲームディレクトリに解凍し、「setup-DlcMerger.exe」を実行するだけです。指示に従って、希望のDLCアーカイブをマージしてください。


コンポーネント
~~~~~~~~~~~~~~

このModは、DLCアーカイブをゲームにマージする3つのオプションを提供します：

1. 「Siege of Dragonspear」をBG:EEにマージ（BG:EEとSoD DLCが必要）

サポートされているDLCロケーションから「Siege of Dragonspear」をBaldur's Gate: Enhanced Editionにマージします。

2. ユーザー定義のDLCアーカイブをマージ（Enhanced Editionゲームが必要）

単一のDLCアーカイブをゲームにマージします。Modは、サポートされているDLCパスのいずれかにあるDLCアーカイブの名前を要求します。サポートされているDLCパスは（適用順に）：
- ゲームのDocumentsディレクトリ
- ゲームのインストールディレクトリ
- インストールディレクトリの「dlc」フォルダ
- インストールディレクトリの「workshop」フォルダ（.mod拡張子のDLCファイルが必要）

3. 利用可能なすべてのDLCアーカイブをマージ（Enhanced Editionゲームが必要、64ビットWeiDUインストーラーが必要）

このオプションは、ゲームのサポートされているすべてのDLC検索パスで利用可能なDLCアーカイブをスキャンします。各DLCは、ゲームによってロードされる順序と同じ順序でマージされるため、複数のDLCアーカイブが他のDLCからファイルを安全に上書きしても問題を引き起こしません。技術的な理由により、この操作は現在、64ビットWeiDUインストーラーによってModが呼び出された場合にのみ成功します。

重要：WeiDUは現在、DLCアーカイブへのパスにスペースが含まれている場合に失敗します。これは、ゲームのDocumentsディレクトリにあるDLC、またはDLCアーカイブ名自体にスペースが含まれている場合に影響します。
この問題を回避するには、DLCアーカイブをインストールディレクトリまたはそのサブフォルダ「dlc」または「workshop」に配置し、ファイル名にスペースが含まれていないことを確認してください。


クレジット
~~~~~~~~~~

コーディングとテスト: Argent77

ブラジルポルトガル語翻訳: Felipe

スペイン語翻訳: ElGamerViejuno

簡体中国語翻訳: MephistoSatanDevil

日本語翻訳: (翻訳者名)


著作権表示
~~~~~~~~~~

Mod「DLC Merger」は「Creative Commons Attribution-ShareAlike 4.0 International License」
(http://creativecommons.org/licenses/by-sa/4.0/) の下でライセンスされています。


履歴
~~~~

1.8
- LinuxおよびmacOSプラットフォームでの「unzip」の存在チェックを追加

1.7
- 簡体中国語翻訳を更新
- マージされたDLCファイルが適切に名前変更されなかった場合のエラー処理を改善

1.6
- 簡体中国語翻訳を追加（MephistoSatanDevilに感謝）

1.5
- スペイン語翻訳を追加（ElGamerViejunoに感謝）
- ブラジルポルトガル語翻訳のタイプミスを修正

1.4
- ブラジルポルトガル語翻訳を追加（Felipeに感謝）
- Project Infinity用のコンポーネントラベルを追加
- 無効なDLCアーカイブの検出と処理を改善

1.3
- ドイツ語翻訳を追加
- Project Infinityメタデータを追加
- WeiDU SUPPORT情報を追加
- WeiDU.logとProject Infinityでのコンポーネント名の潜在的な表示問題を修正
- コンポーネントの説明を改善（ALIENに感謝）

1.2
- EETとFixpackに関する情報は不要になったため、readmeから削除

1.1
- EETとFixpackに関する情報をreadmeに追加

1.0
- 初回リリース