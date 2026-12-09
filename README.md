# my_text

aaa
Confluenceにコピーしやすいように、ライブラリごとに調査根拠となるURLをまとめます。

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
