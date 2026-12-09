# my_text

aaa

1. 全ライブラリ共通の調査根拠

Spring Boot 4.1.0 公式BOM（管理バージョンの確認）

https://central.sonatype.com/artifact/org.springframework.boot/spring-boot-dependencies/4.1.0

Spring Boot 4.1.0 公式依存関係定義（GitHub）

https://github.com/spring-projects/spring-boot/blob/v4.1.0/platform/spring-boot-dependencies/build.gradle

Spring Boot 4.0 Migration Guide

https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide

Spring Boot 4.1 Release Notes

https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.1-Release-Notes

Spring Framework 7.0 Release Notes

https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes

BOM管理対象ライブラリについては、基本的に一番上のURLが推奨バージョンの調査根拠になります。

2. ライブラリ別の調査根拠URL

① jcl-over-slf4j

SLF4J公式・ログブリッジの仕様

https://www.slf4j.org/legacy.html

② aspectjrt / aspectjweaver

AspectJ公式・Javaバージョンとの互換性一覧

https://github.com/eclipse-aspectj/aspectj/blob/master/docs/release/JavaVersionCompatibility.adoc

③ logstash-logback-encoder

公式リポジトリ・依存ライブラリの要件

https://github.com/logfellow/logstash-logback-encoder

公式リリースノート・Jackson 3への対応情報

https://github.com/logfellow/logstash-logback-encoder/releases

④ Jackson 2系（databind / core / yaml / jsr310）

Spring公式・Jackson 3への移行について

https://spring.io/blog/2025/10/07/introducing-jackson-3-support-in-spring/

Spring Boot公式・Jackson 2の継続利用について

https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide

⑤ spring-retry

Spring Retry公式リポジトリ・メンテナンス状況

https://github.com/spring-attic/spring-retry

Spring Framework標準の後継機能

https://docs.spring.io/spring-framework/reference/7.0/core/resilience.html

⑥ httpclient5

Apache公式・リリース情報

https://hc.apache.org/news.html

脆弱性情報（CVE-2025-27820）

https://nvd.nist.gov/vuln/detail/CVE-2025-27820

⑦ commons-lang3

Apache公式・脆弱性情報

https://svn.apache.org/repos/infra/websites/production/commons/content/proper/commons-lang/security.html

脆弱性情報（CVE-2025-48924）

https://nvd.nist.gov/vuln/detail/CVE-2025-48924

⑧ protobuf-java

Protocol Buffers公式・バージョン間の互換性

https://protobuf.dev/support/cross-version-runtime-guarantee/

脆弱性情報（CVE-2024-7254）

https://github.com/advisories/GHSA-735f-pc8j-v9w8

⑨ spring-boot-devtools

Spring Boot公式ドキュメント

https://docs.spring.io/spring-boot/4.1/reference/using/devtools.html

⑩ springdoc-openapi-ui

公式移行ガイド・旧ライブラリからの置き換え

https://springdoc.org/v2/migrating-from-springdoc-v1.html

⑪ springdoc-openapi-starter-webmvc-ui

公式FAQ・Spring Bootとの互換性一覧

https://springdoc.org/faq.html

公式リリース情報

https://github.com/springdoc/springdoc-openapi/releases

⑫ thymeleaf-spring5

Spring Boot 4.1.0が採用するThymeleafの依存関係

https://central.sonatype.com/artifact/org.springframework.boot/spring-boot-thymeleaf/4.1.0

⑬ mybatis-spring-boot-starter

MyBatis公式・Spring Bootとの互換性一覧

https://github.com/mybatis/spring-boot-starter

公式リリース情報

https://github.com/mybatis/spring-boot-starter/releases

⑭ spring-security-core

Spring Security 7公式移行ガイド

https://docs.spring.io/spring-security/reference/7.0/migration/index.html

⑮ hibernate-validator

Hibernate Validator公式・Spring Bootとの互換性一覧

https://hibernate.org/validator/releases/

Spring Framework 7の対応規格

https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes

⑯ jaxb-impl / jaxb-core

Jakarta XML Binding 4.0公式仕様

https://jakarta.ee/specifications/xml-binding/4.0/

JAXB公式リリース情報

https://github.com/eclipse-ee4j/jaxb-ri/releases

⑰ jakarta.transaction-api

Jakarta Transactions 2.0公式仕様

https://jakarta.ee/specifications/transactions/2.0/

⑱ postgresql

PostgreSQL JDBC公式・脆弱性情報

https://jdbc.postgresql.org/security/

3. 調査根拠としての使い分け

調査内容	使用するWebサイト
BOM管理バージョン	Spring Boot 4.1.0公式BOM
BOM管理対象かどうか	Spring Boot 4.1.0公式BOM
Spring Bootとの互換性	各ライブラリの公式ドキュメント
バージョンアップの必要性	互換性一覧・移行ガイド
脆弱性による対応の必要性	各ライブラリのSecurity情報
実際の適用バージョン	GradleのdependencyInsight実行結果

なお、一部のページ（ThymeleafのMaven Central、HttpClientのNVD）は今回の直接取得に制限があったため、検索結果や関連資料も参照しています。

また、各URLは調査の根拠となる資料ですが、すべてのライブラリについてSpring Boot 4.1.0との互換性が明示されているわけではありません。その点は、対応要否を判断する際に区別してください。


今回の調査では、ライブラリごとに以下の4つの手順を実施すれば大丈夫です。

STEP 1. 実際に使用されているバージョンを確認する

./gradlew dependencyInsight --dependency hibernate-validator --configuration runtimeClasspath

ライブラリ名を変更して、以下の2点を確認します。

* 実際に適用されているバージョン
* どのライブラリから取り込まれているか

STEP 2. Spring Boot 4.1.0の推奨バージョンを確認する

Spring Boot 4.1.0 公式BOM⁠￼

上記ページでライブラリ名を検索し、管理バージョンを確認します。

現在のバージョンと一致していれば、互換性の観点では原則として変更不要です。

STEP 3. バージョンが異なる場合は互換性を調べる

Googleなどで以下のように検索します。

hibernate-validator Spring Boot 4 compatibility

公式サイトの互換性一覧やリリースノートを確認し、以下の基準で判断します。

調査結果	対応要否
現在のバージョンが公式対応範囲外	必須
現在のバージョンが公式対応範囲内	原則不要
BOMとバージョンが異なるだけ	推奨
互換性に関する情報がない	要調査

別途、脆弱性の有無も確認してください。

STEP 4. ビルド・起動・機能テストを行う

./gradlew clean build

ビルドだけではなく、アプリケーションの起動と、そのライブラリを使用する機能の動作確認も行います。

最終的に作成する調査表

例えば、以下のようにまとめればよいです。

ライブラリ名	実際のバージョン	BOM	対応要否（一次判定）	理由
hibernate-validator	8.0.1.Final	9.1.0.Final	必須	Jakarta Validation 3.1への対応
commons-lang3	3.14.0	3.20.0	推奨	互換性上の変更は必須ではないが、脆弱性あり
aspectjweaver	1.9.25.1	1.9.25.1	原則不要	既に管理バージョンへ解決済み

これに根拠URLを追加すれば、調査資料になります。

まずは18行すべてについてSTEP 1とSTEP 2だけを実施してください。 その後、BOMと異なるライブラリやBOM管理対象外のライブラリに絞って互換性を調査すると、効率よく進められます。


Spring Boot 4.1.0 バージョンアップに伴う依存ライブラリ調査

調査日：2026年12月10日 調査対象：18行の依存ライブラリ

Spring Boot 4.1.0へのバージョンアップに伴い、既存ライブラリの対応方針、推奨バージョン、Javaソースコード上の利用箇所、および正常に動作しなかった場合のシステムへの影響を以下にまとめる。

推奨バージョンは、原則としてSpring Boot 4.1.0の公式BOMを基準とし、BOM管理対象外については各ライブラリの公式互換性情報を基準とする。Maven Central +2

1. ライブラリ調査結果

対応要否は以下の基準で分類する。

対応要否	説明
必須	Spring Boot 4.1.0の公式対応範囲を満たすために対応が必要
条件付き	ライブラリの利用方法や依存関係によって対応が必要
推奨	互換性・脆弱性・保守性の観点から更新を推奨
不要	バージョン変更は不要

写真1枚目のライブラリ

ライブラリ名	現在バージョン	対応要否	推奨バージョン・対応方針	Javaでのimport例	正常に動作しない場合の影響
jcl-over-slf4j	2.0.12	条件付き	削除を検討。継続利用する場合は2.0.18。Commons Loggingとの競合を確認する。	import org.apache.commons.logging.Log;	ログが出力されない、ログ出力先が意図しないものになる、起動時にエラーが発生する。
aspectjrt / aspectjweaver	1.9.21.1 / 1.9.25.1	推奨	1.9.25.1に統一する。	import org.aspectj.lang.JoinPoint;	AOPによるログ出力、共通処理などが正常に実行されない。
logstash-logback-encoder	7.4	条件付き	Jackson 3対応の9.0へ更新する。またはSpring Boot標準の構造化ログ機能へ置き換える。	import net.logstash.logback.encoder.LogstashEncoder;	JSON形式のログが出力されない。ログ収集や障害監視に影響が発生する。
Jackson 2系（databind / core / yaml / jsr310）	2.15.2	条件付き	Jackson 3.1.4への移行を推奨。Jackson 2を継続利用する場合は2.21.4を基準とする。	import com.fasterxml.jackson.databind.ObjectMapper;	JSON・YAMLの変換に失敗する。APIのリクエスト・レスポンス処理や日付変換が正常に動作しない。
spring-retry	2.0.5	推奨	Spring Framework 7標準のリトライ機能への移行を検討する。既存ライブラリの継続利用も可能。	import org.springframework.retry.annotation.Retryable;	外部APIやDBアクセス失敗時の自動再試行が行われず、一時的な障害でも処理が失敗する。
httpclient5	5.4.1	推奨	5.6.1へ更新する。HTTP通信および関連ライブラリとの互換性を確認する。	import org.apache.hc.client5.http.impl.classic.HttpClients;	外部APIとの通信に失敗する。SSL通信やタイムアウト処理に異常が発生する。
commons-lang3	3.14.0	推奨	3.20.0へ更新する。Springとの互換性よりも脆弱性対応が主な理由。	import org.apache.commons.lang3.StringUtils;	文字列操作、NULL判定などの共通処理でエラーが発生する。
protobuf-java	3.25.1	推奨	4.34.2へ更新する。自動生成されたJavaクラスとの互換性を確認する。	import com.google.protobuf.Message;	Protocol Buffers形式のデータ変換に失敗する。関連するシステム間通信が正常に動作しない。
spring-boot-devtools	4.1.0	不要	4.1.0のままで問題なし。	原則として直接importしない。	開発時のアプリケーション自動再起動などが動作しない。通常、本番環境への影響はない。

写真2枚目のライブラリ

ライブラリ名	現在バージョン	対応要否	推奨バージョン・対応方針	Javaでのimport例	正常に動作しない場合の影響
springdoc-openapi-ui	1.6.12	必須	削除し、springdoc-openapi-starter-webmvc-uiへ統合する。	import org.springdoc.core.GroupedOpenApi;	Swagger UIが表示されない。API仕様書が生成されない。起動時にエラーが発生する可能性がある。
springdoc-openapi-starter-webmvc-ui	2.2.0	必須	3.2.1へ更新する。Spring Boot 4.1系に対応する3.1系も候補。	import org.springdoc.core.models.GroupedOpenApi;	Swagger UIの表示やAPI仕様書の生成が正常に行われない。
thymeleaf-spring5	3.0.15 / 3.0.11（二重宣言）	必須	thymeleaf-spring6の3.1.5.RELEASEへ置き換える。旧ライブラリの二重宣言を削除する。	import org.thymeleaf.spring5.SpringTemplateEngine;	HTMLテンプレートの生成に失敗する。画面表示やメール本文生成などに影響する。
mybatis-spring-boot-starter	3.0.3	必須	4.1.0へ更新する。	import org.mybatis.spring.annotation.MapperScan;	Mapperの読み込みやSQLの実行に失敗する。DBの参照・登録・更新・削除ができなくなる。
spring-security-core	6.2.2	必須	7.1.0へ更新する。他のSpring Security関連ライブラリも統一する。	import org.springframework.security.core.Authentication;	ログイン、認証、認可、アクセス制御が正常に動作しない。
hibernate-validator	8.0.1.Final	必須	9.1.0.Finalへ更新する。Jakarta Validation APIも3.1.1へ更新する。	import jakarta.validation.Valid;	APIの入力値チェック、必須チェック、文字数チェックなどが正常に動作しない。
com.sun.xml.bind:jaxb-impl / jaxb-core	2.3.0	条件付き	4.0.9へ更新する。jaxb-runtimeへの集約を検討する。	import javax.xml.bind.JAXBContext;	XMLとJavaオブジェクト間の変換に失敗する。XMLを利用したシステム間連携に影響する。
jakarta.transaction-api	1.3.3	条件付き	2.0.1へ更新する。Jakarta名前空間への変更を確認する。	import javax.transaction.Transactional;	トランザクション管理が正常に動作せず、コミット・ロールバック処理やデータの整合性に影響する。
postgresql	42.2.9	推奨	42.7.15へ更新する。BOM管理バージョンは42.7.11だが、後続の脆弱性修正版を推奨する。	import org.postgresql.Driver;	PostgreSQLへの接続に失敗する。DBを使用する業務機能が正常に動作しない。

上記の推奨バージョンは、公式BOM、各ライブラリのリリース情報、互換性情報に基づく。Maven Central +6

※ import例は現在のライブラリを使用する場合の代表例であり、依存ライブラリが提供する関連APIも含む。実際のソースコードで使用されていることを確認したものではない。

2. バージョンアップに伴いimport文の変更が想定されるライブラリ

以下のライブラリについては、build.gradleの修正だけではなく、Javaソースコードの修正が必要になる可能性がある。

ライブラリ	変更前のimport文	変更後のimport文
Jackson databind	import com.fasterxml.jackson.databind.ObjectMapper;	import tools.jackson.databind.ObjectMapper;
Jackson core	import com.fasterxml.jackson.core.JsonParser;	import tools.jackson.core.JsonParser;
Jackson yaml	import com.fasterxml.jackson.dataformat.yaml.YAMLMapper;	import tools.jackson.dataformat.yaml.YAMLMapper;
Jackson jsr310	import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;	削除（Jackson 3の標準機能に統合）
spring-retry	import org.springframework.retry.annotation.Retryable;	import org.springframework.resilience.annotation.Retryable;
springdoc-openapi-ui	import org.springdoc.core.GroupedOpenApi;	import org.springdoc.core.models.GroupedOpenApi;
thymeleaf-spring5	import org.thymeleaf.spring5.SpringTemplateEngine;	import org.thymeleaf.spring6.SpringTemplateEngine;
JAXB	import javax.xml.bind.JAXBContext;	import jakarta.xml.bind.JAXBContext;
jakarta.transaction-api	import javax.transaction.Transactional;	import jakarta.transaction.Transactional;

※ Jackson 3でも com.fasterxml.jackson.annotation は引き続き使用される。

※ Spring独自の org.springframework.transaction.annotation.Transactional は、Jakarta Transactionsの名前空間変更による修正は不要。

※ Spring Retryなどは、import文の変更に加えて、アノテーションの引数や処理内容の修正も必要になる可能性がある。GitHub +2

3. バージョンアップ後の重点動作確認項目

ライブラリの更新に伴い、以下の機能について重点的に動作確認を実施することを推奨する。

ライブラリ	動作確認項目	確認優先度
jcl-over-slf4j	ログ出力	中
aspectjrt / aspectjweaver	AOPによる共通処理	中
logstash-logback-encoder	JSONログ出力・ログ収集	中
Jackson	APIリクエスト・レスポンス、JSON変換、日付変換	高
spring-retry	エラー発生時のリトライ処理	高
httpclient5	外部API通信、SSL通信、タイムアウト	高
commons-lang3	文字列操作、NULL判定	中
protobuf-java	データ変換、関連するシステム間通信	高
spring-boot-devtools	開発時の自動再起動	低
springdoc-openapi-ui	Swagger UI表示	中
springdoc-openapi-starter-webmvc-ui	API仕様書生成	中
thymeleaf-spring5	HTML生成、画面表示、メール本文生成	中
mybatis-spring-boot-starter	DB参照・登録・更新・削除	高
spring-security-core	認証・認可・アクセス制御	高
hibernate-validator	正常値・異常値の入力チェック	高
JAXB	XML変換、XMLを利用した外部連携	高
jakarta.transaction-api	コミット・ロールバック	高
postgresql	DB接続・SQL実行	高

4. 対応要否の集計

必須

6件

条件付き

5件

推奨

6件

不要

1件

調査対象：全18行

特に対応が必要なライブラリは以下の6行となる。

ライブラリ名	対応内容
springdoc-openapi-ui	削除
springdoc-openapi-starter-webmvc-ui	バージョンアップ
thymeleaf-spring5	後継ライブラリへの置き換え
mybatis-spring-boot-starter	バージョンアップ
spring-security-core	バージョンアップ
hibernate-validator	バージョンアップ

5. 調査根拠URL

対象	根拠URL
Spring Boot 4.1.0公式BOM	https://central.sonatype.com/artifact/org.springframework.boot/spring-boot-dependencies/4.1.0
Spring Boot移行ガイド	https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide
Spring Framework 7	https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.0-Release-Notes
jcl-over-slf4j	https://www.slf4j.org/legacy.html
AspectJ	https://github.com/eclipse-aspectj/aspectj
logstash-logback-encoder	https://github.com/logfellow/logstash-logback-encoder/releases
Jackson	https://spring.io/blog/2025/10/07/introducing-jackson-3-support-in-spring/
spring-retry	https://docs.spring.io/spring-framework/reference/7.0/core/resilience.html
httpclient5	https://hc.apache.org/news.html
commons-lang3	https://commons.apache.org/proper/commons-lang/security.html
protobuf-java	https://protobuf.dev/support/cross-version-runtime-guarantee/
spring-boot-devtools	https://docs.spring.io/spring-boot/4.1/reference/using/devtools.html
springdoc-openapi-ui	https://springdoc.org/v2/migrating-from-springdoc-v1.html
springdoc-openapi-starter-webmvc-ui	https://springdoc.org/faq.html
Thymeleaf	https://central.sonatype.com/artifact/org.springframework.boot/spring-boot-thymeleaf/4.1.0
MyBatis	https://github.com/mybatis/spring-boot-starter/releases
Spring Security	https://docs.spring.io/spring-security/reference/7.0/migration/index.html
Hibernate Validator	https://hibernate.org/validator/releases/
JAXB	https://jakarta.ee/specifications/xml-binding/4.0/
Jakarta Transactions	https://jakarta.ee/specifications/transactions/2.0/
PostgreSQL	https://jdbc.postgresql.org/security/

6. 調査結果のまとめ（上司への報告用）

Spring Boot 4.1.0へのバージョンアップに伴い、既存の依存ライブラリ18行について、公式BOMおよび各ライブラリの互換性情報を基に調査を実施した。

調査の結果、対応必須が6件、条件付きで対応が必要なものが5件、バージョンアップ推奨が6件、対応不要が1件となった。

特に、Spring BootおよびSpring Frameworkとの依存関係が強いSpring Security、MyBatis、Hibernate Validator等については、優先的に対応する必要がある。

また、Jackson、Thymeleaf、JAXB等については、依存ライブラリの変更に加え、Javaソースコードの修正が必要となる可能性がある。

今後は、各ライブラリの実際の適用バージョンおよび利用箇所を確認し、対応範囲を確定する。その後、バージョンアップおよび関連機能の動作確認を実施する。

調査上の留意事項

* 現在バージョンは最初の写真2枚に記載されている値を使用している。Gradleによる依存解決後のバージョンとは異なる場合がある。
* import例、障害発生時の影響、確認優先度は一般的な利用方法を想定したものである。
* 現時点ではソースコード全体、依存関係ツリー全体、実際の動作について未確認であるため、対応要否は一次判定とする。

