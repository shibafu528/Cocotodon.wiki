起動に必要な認証情報ファイル cocotodon.json の作成手順です。

## Step 1
WebブラウザでMastodonを開き、設定画面を表示

## Step 2
サイドバーの「開発」を選択して、「新規アプリ」ボタンをクリック

## Step 3
下記の情報を入力して「送信」をクリック

| 項目 | 内容 |
|----|----|
| アプリの名前 | Cocotodon |
| アプリのウェブサイト | (空のままでOK) |
| リダイレクトURI | `urn:ietf:wg:oauth:2.0:oob` |
| アクセス権 | read, write, follow (※) |

※ これはMastodon 3.1系のデフォルト値であり実際にはもっと絞っても動きます。判断はお任せしますがエラーハンドリングが上手くできず変な動きをする可能性はあります

## Step 4
ホームディレクトリ直下に `.cocotodon.json` というテキストファイルを作成し、以下の通りに入力して保存

```json
{
    "host": "利用しているMastodonサーバのドメイン 例: social.mikutter.hachune.net",
    "accessToken": "手順4で生成されたアクセストークン"
}
```