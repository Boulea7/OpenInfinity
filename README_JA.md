<div align="center">

<img src="icons/icon128.png" alt="OpenInfinity" width="96" />

# OpenInfinity

[简体中文](README.md) · [繁體中文](README_ZH-TW.md) · [English](README_EN.md) · [日本語](README_JA.md) · [Русский](README_RU.md)

</div>

OpenInfinity は、Infinity New Tab Pro のようなレイアウトで Chrome の新しいタブを使える拡張機能です。よく見るサイトをフォルダーにまとめたり、検索エンジンを追加したり、タスクや Markdown 形式のメモを書き留めたりできます。

## ソースからインストールする

Node.js と npm を用意し、次のコマンドを実行します。

```bash
git clone https://github.com/Boulea7/OpenInfinity.git
cd OpenInfinity
npm ci
npm run build
```

1. `chrome://extensions` で**デベロッパー モード**を有効にし、**パッケージ化されていない拡張機能を読み込む**をクリックして、生成された `dist/` を選びます。
2. 新しいタブで ∞ をクリックします。初期表示は簡体字中国語です。**设置 → 通用设置 → 语言 → English** で英語に切り替えられます。
3. HTTP または HTTPS のページを開き、ツールバーの OpenInfinity をクリックします。タブへのアクセスを求められたら許可します。タイトルを確認し、文字、ファビコン、手元の画像からアイコンを選んで追加します。新しいタブからそのアイコンで元のページに戻れるか確認してください。

`Ctrl+Shift+A`（macOS では `Command+Shift+A`）も使えます。ほかの操作と重なる場合は `chrome://extensions/shortcuts` で割り当てを確認してください。

<details>
<summary>レイアウト例</summary>

```text
┌────────────────────────────────────────────────────────┐
│                      ∞     検索 …                      │
│                                                        │
│  [GitHub]    [Gmail]    [YouTube]    [Notion]    [+]   │
│                                                        │
│     タスク    メモ    ブックマーク    履歴    設定     │
└────────────────────────────────────────────────────────┘
```

</details>

## 新しいタブを使いこなす

| 目的 | 操作 |
| --- | --- |
| サイトを整理する | 一覧からサイトを追加し、ドラッグで並べ替えます。列数や間隔も調整できます。 |
| ページを探す | Google、Baidu、Bing、DuckDuckGo を切り替えたり、ブックマークや履歴を開いたりできます。 |
| 外観を変える | ライト・ダークテーマ、時計のスタイル、手元の壁紙を選べます。Unsplash、Pexels、Wallhaven の画像も利用できます。 |
| 天気を調べる | Open-Meteo、QWeather、OpenWeatherMap から選べます。 |

## 権限とバックアップ

[Manifest V3 の定義](manifest.json)で必須の権限は `storage` と `alarms` です。タブ、ブックマーク、履歴、拡張機能の管理、記載されたホストへのアクセスは任意です。検索語は選択した検索エンジンに送信されます。オンラインの壁紙、ファビコン、天気の取得でも外部サービスと通信する場合があります。一部のサービスには [.env.example](.env.example) に沿った設定が必要です。クライアントに組み込まれた `VITE_*` の値は読み取れるため、秘密鍵を設定したり、機密情報を含むビルドを配布したりしないでください。

アイコンやメモ、設定の保存には IndexedDB、localStorage、Chrome 拡張機能のストレージを使います。クラウド同期は開発中です。プロファイルを移行する前に **Settings → Backup** から JSON を書き出し、安全に保管してください。**読み込むと既存のデータが上書きされる**ため、移行先も先にバックアップしてください。

## 開発に参加する

開発と動作確認の手順は[貢献ガイド](CONTRIBUTING.md)をご覧ください。[不具合の報告](https://github.com/Boulea7/OpenInfinity/issues)や[機能の提案](https://github.com/Boulea7/OpenInfinity/issues/new)を歓迎します。気に入ったら[スター](https://github.com/Boulea7/OpenInfinity/stargazers)で応援してください。

コードは [MIT ライセンス](LICENSE) で公開しています。ドキュメントは [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) で公開しています。
