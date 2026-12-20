# suibishome-del.github.io

アプリのサポートページ・プライバシーポリシーと、AdMob の `app-ads.txt` を公開する GitHub Pages サイトです。

## 構成

| ファイル | 役割 | 公開URL |
| --- | --- | --- |
| `app-ads.txt` | AdMob の認定販売者リスト（**必ずリポジトリ直下**） | https://suibishome-del.github.io/app-ads.txt |
| `index.html` | アプリ一覧 | https://suibishome-del.github.io/ |
| `pachiwari/index.html` | ぱちワリの紹介（App Store のマーケティングURL） | https://suibishome-del.github.io/pachiwari/ |
| `pachiwari/support.html` | ぱちワリのサポート（サポートURL） | https://suibishome-del.github.io/pachiwari/support.html |
| `pachiwari/privacy.html` | ぱちワリのプライバシーポリシー | https://suibishome-del.github.io/pachiwari/privacy.html |
| `.nojekyll` | GitHub Pages に加工させないための空ファイル | - |

## 公開設定

Settings ＞ Pages で、Source を「Deploy from a branch」、Branch を `main` / `/ (root)` にします。

## アプリを追加するとき

1. アプリ名のフォルダ（例：`newapp/`）を作り、プライバシーポリシーとサポートページを置く
2. `index.html` のアプリ一覧にリンクを足す
3. App Store のマーケティングURLを `https://suibishome-del.github.io/newapp/` にする

`app-ads.txt` は AdMob アカウント（パブリッシャーID）ごとの内容なので、同じ AdMob アカウントのアプリなら書き換える必要はありません。別のアカウントや別の広告ネットワークを使うときだけ行を足します。

## 注意

- `app-ads.txt` を下の階層に移すと AdMob に認識されなくなります。
- アプリ内のプライバシーポリシーへのリンク（pachiwari リポジトリの `AppLinks.swift`）とURLを合わせてください。ページの場所を変えるときは両方を直します。
