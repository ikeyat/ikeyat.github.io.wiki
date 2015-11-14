# JJUG JavaOne2015報告会メモ

https://jjug.doorkeeper.jp/events/33374


# Overall (Itou)

* KeyNoteはマスコミで言われている通り、あまりKeyNoteでなかった
*　Kidsの人数が400人超え、大人と同じようなプログラムを書いていたのに感激
* 日本人スピーカーの活躍10人以上
* JavaSE9へのロードマップ、予定通り2016/９リリース予定
* JavaMEも上記同様
* JavaEE8は2015年末からbegiｎし、2017頃にGA予定
*　OpenJDKへの貢献
* JavaUserGroup104%の成長率
* 今、JCPの法人会員加入で法人会員費用免除


# Impression of JavaOne & Java  trends (Suzuki)

* 全体の感想
	* 大きなUpdateなし。JavaSE9、EE8などの端境期
	* KeyNoteの最後にScott（Sun創業者）登場
	* ぷろぐらまにとって最悪な12のこと（OracleへのディスりJoke）がウケていた
	* コミュニティ・キーノートはOracle社員とJUGリーダによるパーティー
		* 学芸会状態、キーノートよりも力が入っていた？
	* Sunは予定外が楽しかったが、Oracleは予定通りな会社で、面白さが下がった
	* Evangelistの削減（解雇）
	* Community都のコミュニケーションは重視を維持している
		* 使用策定の際はコミュニティーの声を聞いている
		* JJUGも引き続きエンジニアの地位や技術力の貢献を維持
* 技術トレンド
	* DevOps & Microservices
		* Javaそのもの（ソフトウェア開発）ではなく、「ITサービス運用」が重要
			* いかにITサービスを継続的に運用し続けるか
			* ソフトウェア開発自体は十分に効率化できている
	* 先端のWeb会社が自分たちが作成したOSSをベースに紹介するような感じ
		* Netflix, Gilt, Twitter, Foursquare...
		* Jenkins/spinaker/Docker...
	* カナリアリリース
		* サーバー台数を倍にして、新旧バージョンを共存させ、徐々に新しいバージョンに移行していく
		* ダークカナリアリリース (Gilt)
			* 開発者にしか見えない本番カナリア環境でテストをする
			* Microservicesだと依存サービスがないとテストできないため
				* 本番に影響出してしまうようなサービスはダミー化が必要
	* Chaos Monkey (Netflix)
		* ランダムにサーバーをダウンさせるOSS
		* インスタンスごとには毎週、リージョン丸ごとは毎月実施している
	* 全体的にサービス品質を高めるために、部分的な品質劣化を許容する発想
		* エンタープライズ的な発送とは真逆
	* 重要なポイントが変化してきている
		* 品質(プロセス、内部、外部、利用時)
			* 昔は「構造」（内部）が重要
			* アジャイルやユニットテストの登場（プロセス、外部）
			* サービスを維持することが重要、UI・UX(利用時)
* サマリ
	* 来年のJavaOneはJavaSE9が楽しみ
	* Java以外のトレンドも注目（プログラミング→サービス）
	* UserGroup活動


# JDK Update (Kubota)

* JDK8が最新版、JDK9が2016年リリース予定
	* 2015/12/10 Feature Complete
	* 2016/9/22 GA
* JDK9の変更
	* Module導入（jigsaw）
	* 他
* JDK10+
	* HW/OSへの最適化（Vanilla）
* Jigsaw以外の変更点
	* jshell
	* JavaDoc周りの改善
	* Cross Compile改善(-release N オプション)
	* アンダーバー1文字の命名禁止
	* Diamondリストが多くてもコンパイル時間が大幅に短縮された
* 非互換の変更
	* アンダーバー１文字が禁止
	* ６つの非推奨メソッドの廃止
	* jreサブディレクトリの削除、lib->conf
	* ブートクラスパスを変更する方法が削除された
	* 上記はjigsawに伴う変更
* Project Jigsaw
	* Jar Hell
		* 大量な依存ライブラリ
		* コンフリクトの発生
		*内部APIを安全に変更できるのか？
		* Jarの抽象化が必要
	* Module
		*依存関係を明確化
		* ほかコンテナへ影響を与えない
		* MavenとかGradleなイメージ？
	* module-info.java
		* basic

			```java
			module com.foo.bar {
				requires java.sql;
				requires java.logging;
			}
			```

		* public

			```java
			module com.foo.bar {
				requires punlic java.logging;
			}
			```

		* export

	* 新しいAccessibility
		* public to everyone
		* public but only to specify module
		* public onlywithin a module
		* あとは一緒
	* ServiceLoader
	* ``-listmods`` でJDKの各モジュールのバージョン確認
	* Compile
		* ``javac -d <dir>``
		* ``javac -modulepath mod1:mod2``
		* ``javac -modulesourcepath <src>`` 複数モジュール同時コンパイル
	* 実行
		* java -m <module>/<main-class>
		* java -Xdiag:resolver 依存モジュール確認
	* module Jarの作成
		* ``jar --create ... -C <path/to/module>``
		* ``jar -p --file mlib/app.jar``
		* ``java -mp mlib -m com.foo...`` モジュールjarの実行
			* ``java -cp``　でも実行可能
		* ``-addmods`` 別jarに依存がある場合？
	* Lining (実行可能イメージの作成)
		`` jlink`` 活用方法は今のところわからず
	* ``jdeps`` 依存ライブラリ確認


# Eclipse Collections by example (GS)

* JavaOneで発表した内容と同じ
* JavaOneのExhibitionでブースを出していた
	* MindstormにJavaSE Embedded入れてGS Collection入れたりするデモ
* GS Collection
	* Spring Reactorからも依存されている
	* Maven Central DL数も2０超え
	*　githubでcontributeできない、社内のみで開発していた
	* Eclipse Collections　7.0としてEclipseへ移管し、contributeできるようにしている最中
* Eclipse Collection
	* HashSetはHashMapをラップしてるだけのメモリ効率が悪い
	* プリミティブ型のCollectionのメモリ効率も、オブジェクト変換しないIntArrayListで解決
* Hobson's choice
	* 選択の余地がない状態 -> JDKのCollectionの状態
		* JDKではEAGER一択
		* Bag/Multimap/BiMap/Partition/PairなどはJDKではMapしか選択しがない
		* Primitive型がJDKではBox化されてしまう
		* executorで並列処理が可能
			*　infoqの比較記事が有名
		* メソッド参照 ``String::toUpperCase`` 使いたい場合とLambda使いたい場合
			* ``anySatisfy(Lambda)``  と ``anySatisfyWith(Method Reference)``
			* ``count(Lambda)``  と ``countWith(Method Reference)``
			* Stream APIの最後の ``collect()`` がECのEagerでは不要
			* ``filter`` や ``!`` はわかりづらい。``select`` や ``reject`` のようなdescriptive API
* Reuse
	* Streamはreuseができない！２回めに使おうとすると例外が発生
* asXxx, toXxxが大量に用意されている（組み合わせ問題のため数が多い）


# Java ME (Ooyama)

* Java ME 8->8.2
* Java SE Embedded -> jigsawへ移行
* KeyNoteでMEのデモがなかったのは初めて
* 各会場のセッションをRatingする機器
	* Rasberry Piが装着されていた
	* 実装はJava FX?
	* 装置紹介のセッションはキャンセルになってしまった


# Java EE前半 (Agetsuma)

* Servlet 4.0
	* HTTP/2通信に対応
		* １つのコネクションに複数のStreamが存在
		* Stream idにより、streamを特定する
	* Servletの変更
		* １リクエスト、１レスポンスの法則は崩れないためServletの大幅な変更はない
		* stream idをrequestから取得できるようになる
	* Server Push Event
		``PushBuilder`` でSSEに対応
* JAX-RS 2.1
	* 非同期クライアントAPI
		* 並列で依存関係のあるAPIを呼ぶ場合(並行する相手のAPIを待ってから次のAPI)
		* Jerseyの実装済みAPIの標準化
			* ``rx()``　により返却される ``CompletionStage`` を使用
			* Java EE風に ``@FinalResult``, ``@PartialResult``			
	*　Non-blocking
		* ブロック中はCPUは使わないが、メモリが1MBほど消費される
		* 本当に必要か？という議論も
			* NIOをユーザから隠蔽したほうが良いのでは？
* JMS 2.1
	* 課題：MessageListenerの実装が必須＋キャスト
	* ``@JMSQueueLisener(destinationLookup="xxx")``
	* CDI管理Beanによるメッセージ扱い
* JPA 2.2
	* Date and Time API対応
	* ``@NamedQuery`` のRepeatableアノテーション対応
	* Scroll機能の対応
		``q.getStreamResult().collect()``

* WildFly Swarmの話（余談）
	* Spring Boot風のJavaEE
	* 2015/5にα版リリース
	* 登場の背景
		* Spring BootはSpringが機能豊富でpom.xmlの組み合わせが大変だった
		* JavaEEのフルセットで使わない人向け
	* pom.xml例
		必要な機能の``wildfly-swarm-xx`` を<dependency>に追加
	* mvn packageしてjar -jar target/xxx-swarm.jarでAP起動
	* jarのフットプリントが大きくなるのが課題（100MB）
	* カスタム設定はmainメソッドに書く（``Container`` オブジェクト）
	* 設定値のデフォルトはSwarmのソースコードのxxxFraction.javaを見ればわかる
		* standard.xmlのデフォルト値と同等
	* JavaEE以外のFractionもある（logstash, Netflix、 etc...）
	* JavaEEにもマイナーアップデートがほしいと感じた
		* Springは機能追加が早い

# Java EE後半 (Oonaga)

* MVC1.0
	* アクションベースのMVCフレームワーク
		* ozarkがベース
	* なぜJSFでなくMVC？
		* JSFはcomponentベース
		* actionベースの見通しの良さ、簡便さ、RESTとの親和性
		* Front-endはWONTA（どうせ触らないから保守性期にするな）
			* JSFは策定から時間が経っており時代遅れ？
	* Controller
		* JAX-RSのResourceとして実装
			* ``@Path``, ``@Controller``, ``@View``
	* Validation
		* Bean Validation(JSR-349)を使用
			* ``@Valid``, ``@ValidateOnExecution``
			*  ``@ValidateOnExecution`` はJavaOneでは消えていたので、変更の可能性
		* Errorのハンドリング方法
			* ``ExceptionMapper`` で対応(共通的なハンドリング)
			* ``BindingResult`` をController内で扱う(個別のハンドリング)
	* View
		* JSPとFacelet
		* ViewはBYOVEなので、MVC1.0としてはViewを規定しない
		* ``WEB-INF/views``
	* Scope
		* Controllerのスコープはrequest
		* ``@RedirectScoped`` が追加される。redirect先に引き継がれる
	* Event
		* Observerパターンの採用
		* ``@Observes``
	* 感想
		* FrameworkではなくAPI、薄め
		* Post Strutsではない
		* 入力チェックエラー時のフォーム画面戻し＋メッセージ表示が今の仕様ではしんどい
			* エンタープライズで実用可能な厚さなのかは今後次第
* JSON-P1.1
	* JSON-P 1.0をアップデート
		* トップレベルがオブジェクトか配列しかいれられなかった
			* トップが値の場合はエラーとなってしまう問題
	* APIの追加
	* Builder patternを使用したJsonオブジェクトの変換
		* 一度作成したJSONを与えることで、修正することができるようになった
	* ポインタによるJSON操作APIの追加
	* JSON-PATCH
		* JSONへのパッチの当て方
		*　2つのJSONのdiffを取る方法
	* JSON-MERGE PATCH
		* nullをマージすると削除扱い
		* リバースパッチも可能
	* JｓonをStreamで扱えるようにする
		* ``JsonCollection``
	* JSON PROCESSING IN PARSING
		* Streamモデルによる大量JSONデータ処理へ対応
	* JSON-PはJSONとJavaオブジェクトへのマッピング機能は持っていない
		* JSON-Bでドラフト中
			* ``Jsonb.toJson()`` , ``JsonBuilder``, ``JsonPlans``
	* 感想
		* JSON-P1.1はFWやライブラリ開発者向け
		* JSON-Bは今更感が・・・

