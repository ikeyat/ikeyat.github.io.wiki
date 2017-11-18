http://www.java-users.jp/ccc2017fall/

## Spring Security
 * IPAのセキュリティ対策がどこまでカバーされるか。
 * そもそも管轄外のやつ、SQLインジェクションやメールヘッダインジェクションなど
 * セッションID
     - セッションIDの推測のしやすさ
         - サーブレットコンテナのID発行実装依存のため関与なし。
         - HttpSessionのjavadocには、実装依存な旨が書かれている
         - SecureRandomをちゃんと使っているかどうか
     - セッションIDの盗みやすさ
         - ガラケー対応のためURL Rewritingは非推奨
         - サーブレットコンテナの仕様としてはCookie以外の手法も提供するよう明記されている
             - URL Rewritingとは書いていないが
         - web.xmlにCookieを強制する設定は可能
         - Cookieでも非暗号化だと盗聴で盗まれる可能性はあるので、CookieのSecure属性を有効にする。全てSpring Securityは関係無い
     - セッションID固定化
         - CSRFなどを使って、被害者に対して攻撃者のセッションIDをログイン時に使わせる攻撃
             - ログイン時にセッションIDを変える機能をSpring Securityが提供
             - changeSessionIdを呼び出している
 * XSS対策
     - Spring Securityのサポートなし。ビューのレンダリングの責務のため
         - Thymeleafはデフォルトで対策あり
         - JSPはされないので注意
     - 反射型XSSを保護するブラウザの機能を有効にするヘッダーを付ける機能はある
         - FireFoxは対応していないらしい
         - ただし根本対策が重要
 * CSRF対策
     - トークンを埋めておくことが根本対策
     - Spring Securityの機能はGET等のメソッドではデフォルトではカバーされないので注意
 * レスポンスヘッダインジェクション
     - ヘッダに改行が埋め込まれた場合
     - サーブレットコンテナ等のMWのヘッダ挿入機能を使うことと、とIPAでは言っている
     - GlassFishは対策ずみだが、サーブレットコンテナの仕様には明記なさそう
     - Spring Securityいれた場合、レスポンスラッパーが改行コードを検知して例外扱いとなる
 * Clickジャッキング
     - 透明なページを上に乗せて、ボタンを押させる
     - X-Frameヘッダでiframeを禁止させる機能がブラウザにある
     - このヘッダをつけるオプションがSpring Securityにある
 * アクセス制御や認可
     - 認証認可を適切に。Spring Securityの主戦場
     - URL末尾のパスパラメータの考慮漏れには注意（Spring Securityでは対策済み）
