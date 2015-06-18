h1. Persona Container APIs （Cell APIs)

{{>toc}}

h2. Overview

Persona Container API はPersona Container である Cell が標準的にサポートするAPIです。 Persona Container APIは大別して以下２つに分類されます。

* Cell Level APIs
* Box Level APIs

Cell Level API は、Cellにアクセスする人やアプリケーションを認証するための認証機構、Cellが認識すべき他のCellを登録したり関係を定義したりしてソーシャルグラフを構築するための機能、アプリケーションデータを保管するBoxの生成・管理を行う機能、Cell間のメッセージングやCell内のイベント処理を管理する機能、これらAPI群に対するアクセス制御を設定する機能等から構成されます。一方、Box Level APIは、アプリケーションがデータを格納・参照・更新する機能群を中心に、これらに対するアクセス制御設定などを担います。


様々なPCS実装での相互接続性を確保するため、この仕様は将来的にはPersona Container APIとして標準化する可能性があります。

h2. Cell Level APIs

h3. Overview

Cell Level API は、前述のとおり、Cellにアクセスする人やアプリケーションを認証するための認証機構、ソーシャルグラフを構築するための機能、Boxの生成・管理を行う機能、メッセージやイベント処理の機能、これらAPI群に対するアクセス制御を設定する機能等から構成されます。これら機能群の多くはRESTベースでリレーショナルデータ操作を行う標準であるODataプロトコルで操作可能な制御オブジェクトという形で実装しています。

h3. Authentication（認証）

* [[v1fd_auth_api|OAuth2 Token Endpoint（OAuth2 Token エンドポイント）]]
* [[V1fd_ImplicitFlow_auth_api|OAuth2 Authorization Endpoint（OAuth2 認可エンドポイントAPI(__authz)）]]
* [[v1fd_auth_proppatch|auth_proppatch（ULUUT昇格設定PROPPATCH）]]
* [[v1fd_password_api|Password Change(パスワード変更)]]

h3. Box Manipulation（Box操作）

* [[v1fd_get_box_url|Box Discovery(Box URL取得)]]
* [[v1fd_box_import|Box Installation(Box インストール)]]
* [[V1fd_bar_file|bar_File(barファイル)]]

h3. Access Control（アクセス制御）

*  [[v1fd_acl_cell|Cell ACL]]
*  [[v1fd_propfind_cell|Cell PROPFIND]]
*  [[v1fd_proppatch_cell|Cell PROPPATCH]]

h3. Messaging 

* [[v1fd_outmessage|Sending Message(メッセージ送信)]]

h3. Event（イベント）


* [[v1fd_event_description|Overview]]

h4.  Event Manipulation (イベント操作)

* [[v1fd_event_create|外部イベント受付]]
* [[v1fd_event_bus_connection|イベントバス接続]](Not Implemented Yet)
* [[v1fd_event_listener_create|イベントリスナ登録]](Not Implemented Yet)
* [[v1fd_event_listener_list|イベントリスナ一覧取得]](Not Implemented Yet)
* [[v1fd_event_listener_delete|イベントリスナ削除]](Not Implemented Yet)

h4. Event Logging（イベントのロギング）

* [[V1fd_event_log_propfind|LogFile_Propfind(ログファイル情報取得)]](Not Implemented Yet)
* [[V1fd_event_log_get|LogFile_Get(ログファイル取得) ]]
* [[V1fd_event_log_delete|LogFile_Delete(ログファイル削除)]](Not Implemented Yet)
* [[Log_setting_get|ログ設定取得]](Not Implemented Yet)
* [[Log_setting_update|ログ設定更新]](Not Implemented Yet)

h3. Cell Control Objects（Cell 制御オブジェクト）

Cell制御オブジェクトは他Cellとの関係・アクセス制御・メッセージなどCell制御に必要なデータを扱うオブジェクト群で、すべてのCellが独立して個々に保持しています。各CellはCell制御オブジェクトを扱うOData空間を以下URLに持っており、Cell制御オブジェクトの操作はODataインターフェースで行います。

<pre>
{cell url}/__ctl/
</pre>

制御オブジェクトへの操作によりCellの振る舞いを変えたり、また、Cellの状態変化をCell制御オブジェクトを通して知ることができます。

h4. OData Schema

* [[v1fd_cell_metadata|EDMX（EDMX取得（$metadata））]]
* [[v1fd_cell_servicedocument|AtomPub Service Document（AtomPub サービスドキュメント取得）]]

h4. Cell Control Object APIs

それぞれのCell制御オブジェクトの概要と具体的な操作について、以下表に示します。

|<{background:#F2F2F2;}. *オブジェクト名*|<{background:#F2F2F2;}. *概要*|{background:#F2F2F2;}. *操作*|<{background:#F2F2F2;}. *権限*|<{background:#F2F2F2;}. *備考*|
|<{background:#F2F2F2;}. *Account*|. このセルに属する利用者主体を定義します。|. [[v1fd_account_create|create(登録)]]
[[v1fd_account_get|retrieve（１件取得）]]
[[v1fd_account_update|update（更新）]]
[[v1fd_account_delete|delete（削除）]]
[[v1fd_account_list|search（検索）]]|. auth (参照系はauth-read)|. 特殊ヘッダを介したパスワード変更もここで行うことができます。|
|<{background:#F2F2F2;}. *Box*|. アプリケーション毎のデータ保管の単位を定義します。|. [[v1fd_box_create|create(登録)]]
[[v1fd_box_get|retrieve（１件取得）]]
[[v1fd_box_update|update（更新）]]
[[v1fd_box_delete|delete（削除）]]
[[v1fd_box_list|search（検索）]]|. box (参照系はbox-read)|. ―|
|<{background:#F2F2F2;}. *Role*|. セルにアクセスする利用者主体に付与しうる役割を定義します。|. [[v1fd_role_create|create(登録)]]
[[v1fd_role_get|retrieve（１件取得）]]
[[v1fd_role_update|update（更新）]]
[[v1fd_role_delete|delete（削除）]]
[[v1fd_role_list|search（検索）]]|. auth (参照系はauth-read)|. ―|
|<{background:#F2F2F2;}. *ExtCell*|. セルからみた外部のセルへの参照を外部セルのURL登録によって定義します。|. [[v1fd_extcell_create|create(登録)]] 
[[v1fd_extcell_get|retrieve（１件取得）]]
[[v1fd_extcell_update|update（更新）]]
[[v1fd_extcell_delete|delete（削除）]]
[[v1fd_extcell_list|search（検索）]]|. auth (参照系はauth-read)|. ―|
|<{background:#F2F2F2;}. *Relation*|. セルと外部参照セル（ExtCell）との関係性を定義します。|. [[v1fd_relation_create|create(登録)]]
[[v1fd_relation_get|retrieve（１件取得）]]
[[v1fd_relation_update|update（更新）]]
[[v1fd_relation_delete|delete（削除）]]
[[v1fd_relation_list|search（検索）]]|. social (参照系はsocial-read)|. ―|
|<{background:#F2F2F2;}. *ExtRole*|. 特定の関係にある外部セルにて、特定の役割（Role）を付与された利用者主体を定義します。|. [[v1fd_extrole_create|create(登録)]]
[[v1fd_extrole_get|retrieve（１件取得）]]
[[v1fd_extrole_update|update（更新）]]
[[v1fd_extrole_delete|delete（削除）]]
[[v1fd_extrole_list|search（検索）]]|. auth (参照系はauth-read)|. ―|
|<{background:#F2F2F2;}. *Sent Message（送信メッセージ）*|. セルから送ったメッセージを管理する定義体。|. [[v1fd_outmessage_get|retrieve（１件取得）]]
[[v1fd_outmessage_delete|delete（削除）]]
[[v1fd_outmessage_list|search（検索）]]|. message （参照系はmessage-read）|.―|
|<{background:#F2F2F2;}. *Received Message（受信メッセージ）*|. セルに送られたメッセージを管理する定義体。|. [[v1fd_inmessage_get|retrieve（１件取得）]]
[[v1fd_inmessage_delete|delete（削除）]]
[[v1fd_inmessage_list|search（検索）]]
[[v1fd_inmessage_approve|inmessage_approve（メッセージ承認）]]|. message （参照系はmessage-read）|. 送られたメッセージの未読/既読、承認、拒否を行う事が出来きます|

h4. Cell Control Object links APIs

* [[v1fd_cell_control_object_links_create|$links create($links登録)]]
* [[v1fd_cell_control_object_links_update|$links update($links更新)]](Not Implemented Yet)
* [[v1fd_cell_control_object_links_delete|$links delete($links削除)]]
* [[v1fd_cell_control_object_links_list|$links list($links一覧)]]
* [[v1fd_cell_control_object_navpro_create|navpro create(NavProp経由登録)]]
* [[v1fd_cell_control_object_navpro_list|navpro list(NavProp経由一覧)]]

h2. Box Level APIs

h3. Overview

Box Level API は、アプリケーション等がデータを操作するためのAPIで、WebDAVをベースとしたファイルシステム的な考え方のAPI群です。
通常のファイルシステムと同様にファイルの配置・取得、フォルダ（collection）の作成・管理、ファイルやフォルダの一覧取得、アクセス制御の設定・参照等が可能です。

また以下の特殊コレクションをサポートしているため、ファイル状のデータのみではなく、様々な形態のデータを扱うことができます。

|_.特殊コレクション|_.用途|_.備考|
|OData Service Collection|リレーショナルデータ||
|Engine Service Collection|カスタマイズロジックの走行||
|CALDAV Collection|カレンダーデータ|未実装|
|Link Collection|他のCellや他Boxの特定の領域へのエイリアス|未実装|

これら特殊コレクションはBoxが提供するWebDAV空間上のいかなるパスに作成することもできます。

h3. Box 操作

* [[V1fd_bar_install_progress|Box Metadata(Boxメタデータ取得)]]
* Box Export(barファイルエクスポート)(Not Implemented Yet)
* Box 削除(Not Implemented Yet)

h3. Normal WebDAV Operations

h4. Collection Manipulation

* [[v1fd_webdav_collection_mkcol_davcol|collection_mkcol_davcol(コレクション作成API)]]
* [[v1fd_webdav_collection_move|webdav_move(コレクション移動API)]]
* [[v1fd_webdav_collection_delete|collection_delete(コレクション削除API)]]
* [[v1fd_webdav_collection_propfind|collection_propfind(コレクション設定一覧取得API)]]
* [[v1fd_webdav_collection_proppatch|collection_proppatch(コレクション設定適用API)]]

h4. Files Manipulation

* [[v1fd_webdav_file_create|file_create(ファイル登録API)]]
* [[v1fd_webdav_file_get|file_get(ファイル取得API)]]
* [[v1fd_webdav_collection_move|webdav_move(ファイル移動API)]]
* [[v1fd_webdav_file_delete|file_delete(ファイル削除API)]]
* [[v1fd_webdav_collection_propfind|collection_propfind(ファイル設定取得API)]]
* [[v1fd_webdav_collection_proppatch|collection_proppatch(ファイル設定適用API)]]

h4. ACL Configuration

すべてのファイルやコレクション（特殊コレクションを含む）に対してACL設定が可能です。

* [[v1fd_webdav_collection_acl|ACL Configuration (ACL設定API)]]
* ACL設定 は PROPFINDメソッドで取得できます。

h3. Special Collection: OData Service Collection

h4. Overview

* [[v1fd_userodata_model|userodata_model(ユーザーODataのモデル)]]

h4. Schema Definition

* [[v1fd_userodata_schema_servicedocument|userodata_schema_servicedocument(サービスドキュメント取得)]]
* [[v1fd_userodata_schema_schema|userodata_schema_schema(スキーマ取得（$metadata/$metadata）)]]

h4. Schema APIs

|. |<{background:#F2F2F2;}. *概要*|<{background:#F2F2F2;}. *操作*|<{background:#F2F2F2;}. *権限*|<{background:#F2F2F2;}. *備考*|
|<{background:#F2F2F2;}. *EntityType*|. 同じ意味を持つユーザデータを集約するための、
ODataコレクション内にのみ作成可能なODataオブジェクトです。|. [[v1fd_userodata_entitytype_create|create(登録)]]
[[v1fd_userodata_entitytype_get|retrieve（１件取得）]]
[[v1fd_userodata_entitytype_update|update（更新）]]
[[v1fd_userodata_entitytype_delete|delete（削除）]]
[[v1fd_userodata_entitytype_list|search（検索）]]|. alter-schema  (参照系はread)|. ―|
|<{background:#F2F2F2;}. *AssociationEnd*|. EntityType同士の関係性（Association）のエンドポイント
を定義するためのODataオブジェクトです。|. [[v1fd_userodata_assocend_create|create(登録)]]
[[v1fd_userodata_assocend_get|retrieve（１件取得）]]
[[v1fd_userodata_assocend_update|update（更新）]]
[[v1fd_userodata_assocend_delete|delete（削除）]]
[[v1fd_userodata_assocend_list|search（検索）]]|. alter-schema  (参照系はread)|. ―|
|<{background:#F2F2F2;}. *ComplexType*|. 複数の情報を組み合わせたユーザデータを表すODataオブジェクトです。|. [[v1fd_userodata_complextype_create|create(登録)]]
[[v1fd_userodata_complextype_get|retrieve（１件取得）]]
[[v1fd_userodata_complextype_update|update（更新）]]
[[v1fd_userodata_complextype_delete|delete（削除）]]
[[v1fd_userodata_complextype_list|search（検索）]]|. alter-schema  (参照系はread)|. ―|
|<{background:#F2F2F2;}. *Property*|. 属するEntityTypeのキーと格納されるユーザデータの種別を静的に定義するODataオブジェクトです。|. [[v1fd_userodata_property_create|create(登録)]]
[[v1fd_userodata_property_get|retrieve（１件取得）]]
[[v1fd_userodata_property_update|update（更新）]]
[[v1fd_userodata_property_delete|delete（削除）]]
[[v1fd_userodata_property_list|search（検索）]]|. alter-schema  (参照系はread)|. 動的プロパティについてはユーザOData登録/更新APIにより作成されるためwrite権限があれば、alter-schema権限がなくても作成されます。|
|<{background:#F2F2F2;}. *ComplexTypeProperty*|. ComplexTypeのキーとそこに格納されるデータの種別を定義するODataオブジェクトです。|. [[v1fd_userodata_complextype_property_create|create(登録)]]
[[v1fd_userodata_complextype_property_get|retrieve（１件取得）]]
[[v1fd_userodata_complextype_property_update|update（更新）]]
[[v1fd_userodata_complextype_property_delete|delete（削除）]]
[[v1fd_userodata_complextype_property_list|search（検索）]]|. alter-schema  (参照系はread)|. ―|

h4. Schema links APIs

|. |<{background:#F2F2F2;}. *概要*|<{background:#F2F2F2;}. *操作*|<{background:#F2F2F2;}. *権限*|<{background:#F2F2F2;}. *備考*|
|<{background:#F2F2F2;}. *$links*|.ユーザデータスキーマのリンク情報です。|. [[v1fd_scheme_links_create|create(登録)]]
[[v1fd_scheme_links_update|update(更新)]]
[[v1fd_scheme_links_delete|delete(削除)]]
[[v1fd_scheme_links_list|list(一覧取得)]]|. alter-schema  (参照系はread)|. update(更新)は実装されていません。ステータスコード501を返却します。|
|<{background:#F2F2F2;}. *NavProp*|. ２つのエンティティ型間の関連を表す情報です。|. [[v1fd_scheme_links_navpro_create|create(NavProp経由登録)]]
[[v1fd_scheme_links_navpro_list|list(NavProp経由一覧)]]|. alter-schema  (参照系はread)|. |

|. |<{background:#F2F2F2;}. *[[v1fd_scheme_links_create|links create($links登録)]]*|<{background:#F2F2F2;}. *[[v1fd_scheme_links_update|links update($links更新)]]*|<{background:#F2F2F2;}. *[[v1fd_scheme_links_delete|links delete($links削除)]]*|<{background:#F2F2F2;}. *[[v1fd_scheme_links_list|links list($links一覧)]]*|<{background:#F2F2F2;}. *[[v1fd_scheme_links_navpro_create|navpro create(NavProp経由登録)]]*|<{background:#F2F2F2;}. *[[v1fd_scheme_links_navpro_list|navpro list(NavProp経由一覧)]]*|
|<{background:#F2F2F2;}. *EntityType*|. ― |. [[v1fd_userodata_entitytype_links_update|(Not Implemented Yet)]]|. ― |. [[v1fd_userodata_entitytype_links_list|●●●●●]]|. ―|. [[v1fd_userodata_entitytype_navpro_list|●●●●●]]|
|<{background:#F2F2F2;}. *AssociationEnd*|. [[v1fd_userodata_assocend_links_create|●●●●●]]|. 【update is impossible】|. [[v1fd_userodata_assocend_links_delete|●●●●●]]|. [[v1fd_userodata_assocend_links_list|●●●●●]]|. ―|. [[v1fd_userodata_assocend_navpro_list|●●●●●]]|
|<{background:#F2F2F2;}. *ComplexType*|. ― |. [[v1fd_userodata_complextype_links_update|(Not Implemented. Will Return status code 501.)]]|. ― |. [[v1fd_userodata_complextype_links_list|●●●●●]]|. ― |. ― |
|<{background:#F2F2F2;}. *Property*|. ― |. [[v1fd_userodata_property_links_update| (Not Implemented. Will Return status code 501.)]]|. ― |. [[v1fd_userodata_property_links_list|●●●●●]]|. ―|. ―|
|<{background:#F2F2F2;}. *ComplexTypeProperty*|. ― |. [[v1fd_userodata_complextype_property_links_update|(Not Implemented. Will Return status code 501.)]]|. ― |. [[v1fd_userodata_complextype_property_links_list|●●●●●]]|. ―|. ―|

h4. Data Manipulation APIs

* [[v1fd_userodata_get|userodata_get(エンティティ取得)]]
* [[v1fd_userodata_create|userodata_create(エンティティ登録)]]
* [[v1fd_userodata_update|userodata_update(エンティティ更新)]]
* [[v1fd_userodata_merge|userodata_merge(エンティティ部分更新)]]
* [[v1fd_userodata_delete|userodata_delete(エンティティ削除)]]
* [[v1fd_userodata_list|userodata_list(エンティティ一覧)]]
* [[v1fd_userodata_batch|userodata_batch($batch)]]

h5. Schema Definition

* [[v1fd_schema_get|schema_get(スキーマ取得（$metadata）)]]
* [[v1fd_userodata_servicedocument|userodata_servicedocument(サービスドキュメント取得)]]


h4. Data Manipulation links APIs

* [[v1fd_userodata_links_create|userodata_links_create($links登録)]]
* [[v1fd_userodata_links_update|userodata_links_update($links更新)]](Not Implemented Yet)
* [[v1fd_userodata_links_delete|userodata_links_delete($links削除)]]
* [[v1fd_userodata_links_list|userodata_links_list($links一覧)]]
* [[v1fd_userodata_navprop_create|userodata_navprop_create(NavProp経由登録)]]
* [[v1fd_userodata_navprop_list|userodata_navprop_list(NavProp経由一覧)]]

h3. Special Collection: Engine Service Collection

PCSアプリケーションやCell利用者が作成したサーバサイドロジックを登録しこれを走行させることができます。
はじめに、ユーザロジックをファイルとして登録し、サービスコレクションの設定を行ってパスとの関連付けを行うことで、コレクション配下の任意のパスからのリクエストに対してユーザロジックを走行させることができます。


h4. User Logic Files Manipulations


* [[v1fd_webdav_service_file_create|service_file_create(Serviceコレクションソース作成API)]]
* [[v1fd_webdav_service_file_get|service_file_get(Serviceコレクションソース取得API)]]
* [[v1fd_webdav_collection_move|webdav_move(Serviceコレクションソース移動API)]]
* [[v1fd_webdav_service_file_delete|service_file_delete(Serviceコレクションソース削除API)]]

h4. Service Collection Configuration

* [[v1fd_webdav_collection_proppatch_service|collection_proppatch_service(サービスコレクション設定適用PROPPATCH)]]


h4. Service Execution（サービス実行）


* [[v1fd_service_exec|service_exec(サービス実行)]]

h2. Common Specification （共通仕様）

h3. Limitations（制限）

* [[v1fd_common_limit|API common_limit（APIの各種制限について）]] 【Not fixed yet.】


h3. Cross Domain Access Control

* [[v1fd_xhr2crossdomain|CORS(CORS対応)]]
* [[v1fd_flashcrossdomain|crossdomain Policy File（クロスドメインポリシーファイル）]]
