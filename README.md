# Home Assistant add-ons

Home Assistant のアドオンを置いています。

## 追加のしかた

Home Assistant の **設定 → アプリ → アプリストア → ⋮ → リポジトリ** に、
このリポジトリの URL を足してください。

```
https://github.com/happiesotar0/hassio-addons
```

## Denpa の更新

GitHub Actions が毎日 07:17（日本時間）に Denpa の正式リリースを確認します。`linux/amd64` のコンテナイメージが公開されていれば、更新 PR が作成されます。PR をマージしてから Home Assistant のアプリストアで更新を確認してください。GitHub の `Actions` → `Update Denpa` → `Run workflow` から手動でも確認できます。

## 中身

| アドオン | 説明 |
|---|---|
| [mirakc](mirakc) | PX-S1UD / PX-Q3U4 / PX-MLT5PE / DTV02A-5TS-P 向け mirakc（siano-userland / px4-userland / recisdb 同梱。Q3U4 ファームウェアは検証付きで実行時取得） |
| [EPGStation](epgstation) | Mirakurun を使用した録画管理ソフト |
| [EDCB](edcb) | xtne6f 版 EDCB。siano-userland と px4-userland を同梱し、PX-S1UD は BonDriver_S1UD で開く |
| [KonomiTV](konomitv) | KonomiTV。番組表・予約・放送波は EDCB |
| [denpa](denpa) | danything/denpa。PX-Q3U4 は同梱の px4-userland で開く。初回起動時に BS/CS の標準チャンネル一覧をシード |
| [Studio Code Server](scs-forge) | Home Assistant向けのブラウザー開発環境 |
