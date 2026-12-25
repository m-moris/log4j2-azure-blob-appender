# Azure Blob Appender 

[![Apache License, Version 2.0, January 2004](https://img.shields.io/github/license/apache/maven.svg?label=License)](https://www.apache.org/licenses/LICENSE-2.0.txt)
[![Maven Central](https://img.shields.io/maven-central/v/io.github.m-moris/log4j2-azure-blob-appender)](https://search.maven.org/search?q=a:log4j2-azure-blob-appender)

Azure Storage Blob にログを出力する log4j2用のカスタムアペンダーです。ストレージアカウントやキーをなどを直接指定する方法と、Azure App Service  (WebApps) のアプリケーション診断ログを利用する方法があります。

## What's New

** 2025/02 **

依存ライブラリのバージョンを更新しました

**重要 2024/03**

マネージドIDに対応しました。内部的に `DefaultAzureCredential` を利用しています。

**更新 2024/03**

- 依存ライブラリの更新
- JDKバージョンを8から11に変更しました

**重要 2022/4/28**

ツール内部で利用している Azure SDK BLOBのバージョンを、V8系からV12系にアップデートしました。特にインタフェースに変更はありません。

それとともにツールバージョンを、V2系にしました。

## WebAppsモード

AApp Service には、アプリ診断ログ機能がありますが、これは .NET アプリケーションでのみ有効で、Javaから利用できませんが、これを解決することができます。ただし実行環境がWindowsの場合のみです。

[アプリの診断ログの有効化 - Azure App Service | Microsoft Docs](https://docs.microsoft.com/ja-jp/azure/app-service/troubleshoot-diagnostic-logs)

### 仕組み

App Service のアプリ診断ログを有効にすると、`DIAGNOSTICS_AZUREBLOBCONTAINERSASURL` 環境変数にSAS付きのStorage URLが設定されます。Azure Blob Appender はこのBLOBに追記するようにログを出力します。

参照する環境変数は以下の通りです、逆に言えば以下の環境変数が設定されていれば利用できます。

* `DIAGNOSTICS_AZUREBLOBCONTAINERSASURL`
* `WEBSITE_SITE_NAME`
* `WEBSITE_INSTANCE_ID`

Linux ベースの WebAppsには、アプリ診断ログ機能が用意されていないので利用できませんが。ただし、該当の環境変数を設定しておけば、動作すると思います。

## 一般モード

構成ファイルにストレージアカウントやキーを直接指定する方法です。

### 設定すべき項目

設定すべき項目は以下の通りです。後述するディレクトリ構造で出力するためPrefix1/Prefix2の指定が必要です。

ストレージキーで認証を利用する場合は以下の3つの値が必要です。

* ストレージアカウント
* ストレージアカウントキー
* コンテナ名

マネージドIDで認証を利用する場合は以下の1つの値が必要です。

* コンテナ名を含むBLOB URI （例 `https://{your-storage-account-name}.blob.core.windows.net/logs`）

階層を指定するための2つの値が必要です。

* Prefix1 
* Prefix2

## BLOBのディレクトリ

どちらのモードでも、Blob パスの日付と時刻には Appender 生成時の JVM の既定タイムゾーンと書式ロケールを使います。夏時間の切り替えは、そのタイムゾーンの規則に従います。

WebAppsモードでは、 .NET アプリの診断ログと同じ構造で出力します。

`{WEBSITE_SITE_NAME}/yyyy/mm/dd/HH/{WEBSITE_INSTANCE_ID}_applicationLog.txt`

一般モードでは以下となります。

`{Prefix1}/yyyy/mm/dd/HH/{Prefix2}_applicationLog.txt`

同じ時間内に Blob が Azure の上限（50,000 ブロック）に達すると、同じディレクトリの
`_applicationLog.1.txt`、`_applicationLog.2.txt` の順に追記先を切り替えます。
次の時間は連番なしの名前から始まります。どちらのモードでも、ログ収集の対象には連番付きファイルを含めてください。

log4j2の構成ファイルでは環境変数を参照できるので、実行する環境に適切な値を設定できます。

## 構成ファイル

設定する属性は以下の通り。

| 属性          | 型      | 意味                                                                   |
| ------------- | ------- | ---------------------------------------------------------------------- |
| webapps       | boolean | `true`ならWebAppsモードで、以下の設定は無視される。デフォルトは`false` |
| accountName   | string  | ストレージアカウント名。webappsが`false`なら有効                       |
| accountKey    | string  | ストレージアカウントキー。同上                                         |
| containerName | string  | BLOBコンテナの名前。同上                                               |
| containerUri  | string  | BLOBコンテナのURI。同上                                                |
| prefix1       | string  | Prefix1。同上                                                          |
| prefix2       | string  | Prefix2。同上                                                          |

containerUriが優先される。

### 定義のサンプル

WebAppsモード
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="info">
    <Appenders>
        <AzureBlobAppender name="azureblob" webapps="true">
            <PatternLayout pattern="[%-5level] %d{yyyy-MM-dd HH:mm:ss.SSS} [%t] %c{1} - %msg%n" />
        </AzureBlobAppender>
    </Appenders>
    <Loggers>
        <Root level="info">
            <AppenderRef ref="azureblob" />
        </Root>
    </Loggers>
</Configuration>
```


一般モード

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="info">
    <Appenders>
        <AzureBlobAppender name="azureblob" 
                           accountName="<<yourstorageaccount>>>"
                           accountKey="<<yourstorageaccountkey>>"
                           containerName="<<yourblobstoragecontainername>>"
                           containerUri="<<yourblobstoragecontaineruri>>"
                           prefix1="${sys:COMPUTERNAME}"
                           prefix2="foobar">
            <PatternLayout pattern="[%-5level] %d{yyyy-MM-dd HH:mm:ss.SSS} [%t] %c{1} - %msg%n" />
        </AzureBlobAppender>
    </Appenders>
    <Loggers>
        <Root level="info">
            <AppenderRef ref="azureblob" />
        </Root>
    </Loggers>
</Configuration>
```

## テスト

### Azurite を使った統合テスト

Docker Compose、Maven、JDK 11 以降を用意し、以下を実行します。

```bash
bash scripts/test-azurite.sh
```

`compose.yaml` を使って Azurite を `--skipApiVersionCheck` 付きで起動し、
正常起動を待ってから `mvn -Pazurite verify` で単体テストと統合テストを実行します。
実行ごとに別の Compose プロジェクトと空いているループバックポートを使用します。
成功・失敗にかかわらずコンテナを削除し、テストデータはメモリ内だけに保持します。
Azure アカウントや `azureconfig.json` は不要です。

統合テストでは保存内容、既存 Blob の保持、削除後の復旧、並行書き込み、
コンテナ SAS 認証を検証します。`azurite` Maven プロファイルでは、
実 Azure に接続する既存テストを除外します。

エミュレータを手動で管理する場合は、以下を実行します。

```bash
docker compose up -d --wait
mvn -Pazurite verify
docker compose down
```

手動起動時の既定ポートは 10000 です。変更する場合は Compose の
`AZURITE_BLOB_PORT` と Maven の `-Dazurite.port` に同じポートを指定してください。

### 実 Azure を使った統合テスト

既存テストには `src/test/resources/azureconfig.json` の接続情報を設定します。
`azurite` プロファイルなしの `mvn test` では、従来どおりこれらのテストが実行されます。

以上