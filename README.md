# 書籍画像のアップロード・管理方式の検討結果

## 1. 検討目的

書籍管理アプリにおける書籍画像の登録・編集・表示・削除について、実装方式を検討する。

一般的なベストプラクティスに加え、今回のシステム規模、セキュリティ要件、実装の容易さ、保守性を考慮して方式を選定する。

## 2. 前提条件

| 項目 | 内容 |
|---|---|
| フレームワーク | Next.js（App Router） |
| ホスティング | AWS Amplify Hosting |
| バックエンド | Next.js Route Handler |
| 認証基盤 | Amazon Cognito |
| データベース | Amazon RDS（PostgreSQL） |
| 画像保存先 | Amazon S3 |
| 想定利用者数 | 50人未満 |
| アクセス制限 | AWS WAFによるIP制限 |
| 画像の用途 | 書籍の表紙画像 |
| 画像枚数 | 書籍1件につき1枚（想定） |
| 選定方針 | なるべくシンプルな構成とする |

## 3. 機能仕様

- 書籍登録・編集画面で画像を選択できる。
- 選択した画像をアップロード前にプレビューできる。
- 登録・更新前に画像の変更・削除ができる。
- 登録・更新ボタン押下時に画像をアップロードする。
- キャンセル時はS3およびRDSを更新しない。
- 登録済みの画像を詳細画面・編集画面で表示できる。
- 画像差し替え時は不要となった旧画像を削除する。
- 書籍削除時は紐づく画像も削除する。

画像の選択・プレビューはブラウザ内で処理する。

## 4. 検討方式

### 案A：Route Handler経由

ブラウザから書籍情報と画像ファイルをmultipart/form-data形式でRoute Handlerへ送信する。

Route Handlerで画像を検証し、AWS SDKを利用してS3に保存した後、書籍情報とS3キーをRDSへ登録する。

**メリット**

- ブラウザからの登録リクエストが1回で済む。
- サーバー側で一連の登録処理を管理できる。
- 画像保存前にファイル本体を検証できる。
- 署名付きアップロードURLの発行・管理が不要。
- S3への直接アップロードに関するCORS設定が不要。
- 既存のAWS WAFによるIP制限を適用できる。

**デメリット**

- Amplify Hostingのリクエストサイズ制限を受ける。
- アプリケーションサーバーの処理負荷が増加する。
- 登録・更新APIをmultipart/form-data形式に変更する必要がある。

### 案B：署名付きURLによる一時保存領域経由

Route Handlerで署名付きURLを発行し、ブラウザからS3の一時保存領域へ直接画像をアップロードする。

書籍登録・更新APIにて一時画像を検証し、正式保存領域へ保存した後、書籍情報とS3キーをRDSへ登録する。

未登録の一時画像はS3ライフサイクルによって自動削除する。

**メリット**

- Amplify Hostingへの画像送信時のリクエストサイズ制限を回避できる。
- アプリケーションサーバーのアップロード受信負荷を軽減できる。
- 既存の書籍登録・更新APIをJSON形式のまま利用できる。
- 一時画像をライフサイクルによって自動削除できる。
- 正式保存領域への直接書き込みを防止できる。

**デメリット**

- 署名付きURL発行APIが必要となる。
- フロントエンドで複数のリクエストを制御する必要がある。
- 発行済みS3キーの検証が必要となる。
- 一時保存領域と正式保存領域の管理が必要となる。
- 画像検証・正式保存の処理が増加する。
- S3への直接通信に対するIP制限・CORS設定が必要となる。

### 案C：Cognito IDプールによる直接アップロード

Cognitoユーザープールによる認証後、Cognito IDプールから一時的なAWS認証情報を取得する。

ブラウザからAmplify StorageやAWS SDKを利用してS3へ直接アップロードする。

**メリット**

- Amplify Hostingへの画像送信時のリクエストサイズ制限を回避できる。
- 署名付きアップロードURL発行APIが不要となる。
- IAMポリシーによってAWSリソースへのアクセス権限を制御できる。

**デメリット**

- Cognito IDプールを追加する必要がある。
- ブラウザに一時的なAWS認証情報を発行する必要がある。
- IAMによるアクセス権限の設計が必要となる。
- 書籍に対する業務上の操作権限とS3へのアクセス権限を整合させる必要がある。
- S3への直接通信に対するIP制限・CORS設定が必要となる。
- 画像の検証、登録確定、孤立画像の削除を別途設計する必要がある。

## 5. 方式比較

◎：有利、○：問題なし、△：追加対応・懸念あり

| 比較観点 | 案A：API経由 | 案B：署名付きURL | 案C：IDプール |
|---|---|---|---|
| 実装の容易さ | ◎ | △ | △ |
| 保守性 | ◎ | ○ | △ |
| フロントエンドの処理 | ◎ | ○ | ○ |
| AWS設定の容易さ | ◎ | △ | △ |
| 異常系処理の容易さ | ◎ | ○ | △ |
| Cognitoとの連携 | ◎ | ◎ | ◎ |
| IP制限の容易さ | ◎ | △ | △ |
| 不正なS3キー指定への対策 | ◎ | ○ | △ |
| 不正な画像上書きへの対策 | ◎ | ◎ | △ |
| ファイル検証の容易さ | ◎ | ◎ | ○ |
| S3とRDSの整合性管理 | ○ | ○ | △ |
| 未登録画像の自動削除 | △ | ○ | △ |
| アプリサーバーの負荷 | △ | ○ | ◎ |
| 大容量アップロードへの対応 | △ | ◎ | ◎ |
| スケーラビリティ | ○ | ◎ | ◎ |
| プレビュー対応 | ◎ | ◎ | ◎ |
| 総合評価 | ◎ | ○ | △ |

※今回のシステム要件に基づく相対評価。

※案Bの自動削除は一時保存領域が対象となり、正式保存領域に残った孤立画像は別途対応が必要。

※IP制限の評価はアップロード経路を対象とする。

## 6. 選定結果

**第一候補：案A（Route Handler経由）**

**代替候補：案B（署名付きURLによる一時保存領域経由）**

### 案Aの選定理由

- 想定利用者数が50人未満である。
- 書籍の表紙画像であり、大容量ファイルを扱う必要性が低い。
- ブラウザ側で画像の圧縮・リサイズが可能である。
- 書籍登録・更新APIで一連の処理を管理できる。
- S3への直接アクセスに関する追加の権限設計が不要となる。
- AWS WAFによる既存のIP制限を適用できる。
- 実装・テスト・保守における複雑さを抑えられる。

署名付きURLによる直接アップロードは一般的な設計方式であるが、今回のシステム規模では、サーバー負荷の軽減やスケーラビリティよりも実装・保守・セキュリティ管理の簡素化を優先する。

ただし、Amplify Hostingのリクエストサイズ制限については実環境で技術検証を実施し、問題がないことを確認したうえで正式採用とする。

### 案Bを代替候補とする理由

Amplify Hostingのリクエストサイズ制限などによって案Aの実現が困難な場合に採用を検討する。

署名付きURLによる直接アップロードには、登録中断による孤立画像の発生や、URL再利用による上書きなどの懸念がある。

そのため、一時保存領域と正式保存領域を分離し、S3ライフサイクルを利用する方式を候補とする。

### 案Cを優先しない理由

今回の画像は利用者個人の所有物ではなく、部内で共有する書籍に紐づくデータである。

画像管理のためだけにCognito IDプールを追加するメリットが小さく、IAMや業務上の操作権限に関する設計が複雑になるため、優先度を下げる。

## 7. 案Aの実装方針

### フロントエンド

1. 利用者が画像を選択する。
2. ファイル形式・サイズをチェックする。
3. ブラウザ内で画像を圧縮・リサイズする。
4. 加工後の画像を保持し、プレビューする。
5. 登録・更新ボタン押下時にFormDataを生成する。
6. 書籍情報と画像ファイルをRoute Handlerへ送信する。

### バックエンド

1. Cognitoによる認証・認可を確認する。
2. multipart/form-dataを解析する。
3. 書籍情報および画像ファイルを検証する。
4. S3キーをUUID等で生成する。
5. AWS SDKを利用して画像をS3へ保存する。
6. 書籍情報とS3キーをRDSへ登録する。
7. 更新時はDB更新成功後に不要となった旧画像を削除する。
8. 処理結果をブラウザへ返却する。

### API設計

| API | HTTPメソッド | リクエスト形式 |
|---|---|---|
| 書籍登録 | POST | multipart/form-data |
| 書籍更新 | PUT | multipart/form-data |
| 書籍一覧取得 | GET | 従来どおり |
| 書籍詳細取得 | GET | 従来どおり |
| 書籍削除 | DELETE | 従来どおり |

画像アップロード専用APIは追加せず、既存の書籍登録・更新APIに画像保存処理を組み込む。

### リクエストデータ

| 項目 | データ形式 | 内容 |
|---|---|---|
| book | JSON文字列 | タイトル、著者、カテゴリ、保管場所、冊数等 |
| image | バイナリ | 圧縮・リサイズ後の画像ファイル |

既存の書籍情報をJSON文字列としてFormDataに格納することで、既存の型定義やバリデーション処理を可能な限り再利用する。

画像ファイルのBase64変換は、データサイズが約33%増加するため採用しない。

### 画像編集時の処理

| 操作 | S3 | RDS |
|---|---|---|
| 変更なし | 操作なし | 既存キーを維持 |
| 新規追加 | 新画像を保存 | 新しいキーを登録 |
| 差し替え | 新画像保存・旧画像削除 | 新しいキーに更新 |
| 削除 | 旧画像削除 | キーをNULLに更新 |
| キャンセル | 操作なし | 操作なし |

旧画像の削除はDB更新成功後に実施する。

## 8. 画像の保存・表示方式

### 保存

S3には画像ファイル本体を保存し、RDSのbooksテーブルにはS3のオブジェクトキーを保持する。

S3キーの例：

`book-images/550e8400-e29b-41d4-a716-446655440000.jpg`

画像未登録の場合はimage_keyをNULLとする。

画像差し替え時は既存画像を上書きせず、新しいS3キーを発行する。

### 表示

以下の2方式を候補とする。

- 署名付きGET URLによるS3からの直接取得
- Route Handlerを経由した画像取得

署名付きGET URLはアプリサーバーの負荷を軽減できるが、AWS WAFによるIP制限がS3への直接通信には適用されない。

画像取得にも社内ネットワーク限定の要件を適用する場合は、S3バケットポリシーによるIP制限、またはRoute Handler経由の取得方式を検討する。

画像表示方式については別途決定する。

## 9. 画像圧縮・リサイズ方針

Amplify Hostingへのリクエストサイズを抑えるため、ブラウザ側で画像の圧縮・リサイズを行う。

| 項目 | 暫定仕様 |
|---|---|
| 選択可能な画像形式 | JPEG、PNG、WebP |
| 元画像の最大サイズ | 10MiB |
| 保存形式 | JPEG |
| 保存画像の長辺 | 最大1,200px |
| 保存画像の最大サイズ | 1MiB |
| 縦横比 | 維持する |
| EXIF情報 | 保持しない |
| 圧縮タイミング | 画像選択時 |
| プレビュー対象 | 圧縮後の画像 |
| アップロードタイミング | 登録・更新ボタン押下時 |

### 実装方法

- JavaScript標準のCanvas API
- browser-image-compression等の画像圧縮ライブラリ

実装量を抑える観点では、画像圧縮ライブラリの利用を候補とする。

ブラウザ側の画像圧縮は通信量削減および利便性向上を目的とする。セキュリティ対策として、サーバー側でも画像形式・容量・実データの検証を行う。

## 10. 懸念点と対策

| 懸念点 | 対策 |
|---|---|
| Amplify Hostingのリクエストサイズ制限 | ブラウザ側の圧縮・リサイズ、実環境での検証 |
| 不正なファイルのアップロード | サーバー側でファイル本体・形式・容量を検証 |
| S3とRDSのデータ不整合 | DB登録失敗時の補償処理 |
| DBに紐づかない孤立画像 | ログ出力・定期的な確認と削除 |
| 既存画像の消失 | 新画像保存、DB更新、旧画像削除の順に処理 |
| 旧画像の削除失敗 | ログ記録・後から削除 |
| 登録ボタンの連打 | 処理中のボタン非活性化 |
| 同時編集 | 排他制御等を検討 |
| S3への不正アクセス | パブリックアクセスブロック・IAM最小権限 |
| 画像取得時のIP制限 | 画像表示方式と合わせて検討 |

S3とRDSは同一トランザクションで管理できないため、案Aでもデータ不整合への対策は必要となる。

DB登録結果が不明な場合は、実際にDBへ登録されていないことを確認してから新画像を削除する。

## 11. Amplify Hosting・AWS WAFの制約

### Amplify Hosting

- Web Computeの最大レスポンスサイズは5.72MBと公式に記載されている。
- Route Handlerのリクエストボディの具体的な最大サイズは、調査した公式資料では確認できていない。
- 過去にServer Actionで5MBを超える画像の送信時にHTTP 413エラーが発生した事例が存在する。
- Server Actionのデフォルト1MB制限は、今回のRoute Handlerには適用されない。

Amplify Hosting固有のリクエストサイズ制限については、実環境で技術検証を実施する。

### AWS WAF

AWS WAFにはリクエストボディの検査サイズ制限が存在する。

- デフォルト：16KiB
- 最大：64KiB

ただし、これはリクエスト全体の受信サイズ制限ではなく、ボディ検査を行う範囲の制限である。

今回のようにIP制限のみを設定する場合は、ボディ検査サイズの超過を理由としたアップロード拒否は発生しない。

## 12. 技術検証項目

| No. | 検証項目 | 確認内容 |
|---|---|---|
| 1 | FormData受信 | 書籍情報と画像を同時に受信できること |
| 2 | リクエストサイズ | 1MiBの画像を正常に受信できること |
| 3 | サイズ上限の余裕 | 2～3MiB程度の画像でも正常に受信できること |
| 4 | Cognito認証 | 認証済み利用者のみ登録できること |
| 5 | S3連携 | SSR Compute RoleでS3に保存できること |
| 6 | RDS連携 | 書籍情報とS3キーを登録できること |
| 7 | 画像圧縮 | 最大1MiB・長辺1,200pxの画像を生成できること |
| 8 | 画質 | 書籍画像として十分な視認性があること |
| 9 | WAF連携 | 許可IPから登録でき、許可されていないIPからのアクセスは拒否されること |
| 10 | 異常系 | S3保存失敗・DB登録失敗時に適切に処理できること |

### 採用条件

Amplify Hostingの実環境において、想定する画像サイズを安定して受信でき、Cognito・WAF・S3・RDSとの連携に問題がないこと。

案Aで実現が困難な場合は、案Bを再検討する。

## 13. 今後の決定事項

- アップロード方式の正式決定
- 画像表示方式の決定
- 画像の最大サイズ・許可形式・解像度
- 画像圧縮ライブラリの採用可否
- サーバー側画像検証の実装方法
- 孤立画像の削除方法
- 同時編集時の制御方法

## 14. 参考資料

### API経由のアップロード実装事例

- [AWS公式：Amazon S3とNext.jsの実装例](https://aws.amazon.com/jp/blogs/news/amazon-s3-vercel-marketplace-v0/)
- [Image Uploads to AWS S3 with Next.js](https://www.samuellau.dev/blog/65b67b3ce459da735d7cca9b)
- [Zenn：CloudflareのR2とNext.jsを使ってファイルをアップロードする](https://zenn.dev/immedio/articles/98528f2b1b3075)

### 署名付きURL・セキュリティ

- [AWS公式：安全なS3アップロード方式の選定](https://aws.amazon.com/blogs/networking-and-content-delivery/implementing-secure-file-uploads-to-amazon-s3-at-the-edge-choosing-the-right-pattern/)
- [AWS公式：署名付きURLのセキュリティ](https://aws.amazon.com/blogs/compute/securing-amazon-s3-presigned-urls-for-serverless-applications/)
- [AWS公式：S3ライフサイクル](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/intro-lifecycle-rules.html)
- [AWS公式：Cognito IDプール](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-integrating-user-pools-with-identity-pools.html)
- [OWASP：File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [Ruby on Rails：Active Storage](https://guides.rubyonrails.org/active_storage_overview.html#purging-unattached-uploads)

### Amplify Hosting・AWS WAF

- [Amplify Hosting Service Quotas](https://docs.aws.amazon.com/ja_jp/amplify/latest/userguide/quotas-chapter.html)
- [Amplify SSRトラブルシューティング](https://docs.aws.amazon.com/ja_jp/amplify/latest/userguide/troubleshooting-SSR.html)
- [Amplify SSR Compute Role](https://docs.aws.amazon.com/ja_jp/amplify/latest/userguide/amplify-SSR-compute-role.html)
- [GitHub：Amplifyでの413エラー事例](https://github.com/vercel/next.js/discussions/60270)
- [AWS WAF：ボディ検査サイズ制限](https://docs.aws.amazon.com/ja_jp/waf/latest/developerguide/web-acl-setting-body-inspection-limit.html)

### フロントエンド実装

- [Next.js公式：Route Handler](https://nextjs.org/docs/app/api-reference/file-conventions/route)
- [MDN：FormData](https://developer.mozilla.org/ja/docs/Web/API/XMLHttpRequest_API/Using_FormData_Objects)
- [MDN：Canvas API](https://developer.mozilla.org/ja/docs/Web/API/Canvas_API)
- [browser-image-compression](https://github.com/Donaldcwl/browser-image-compression)
