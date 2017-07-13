# 作業一覧  
1. 既存の実装の整理  
   1. 不要なsource codesの削除  
   1. refactor  
   1. 英語コメントの追加  
   1. 障害修正（Issueに登録すること）  
1. Home-app の処理詳細（login時のcell address ending "/"問題）  
1. ~~UnitManagerのTootip一覧の作成（対応必要部分と説明を洗い出し）~~  
1. UnitManagerのtableの見た目を改善する。  
DataTablesの導入を調査中。
1. これからの複数言語の対応  
   - 主にBrowserで使用するの管理画面の場合、Djangoなどのtemplate frameworkを導入する。  
   - Deviceで使用するのユーザー画面の場合、下記の軽量のlibraryを導入する。  
       - Bootstrap i18n?  
       - [jQuery i18n](https://phraseapp.com/blog/posts/jquery-i18n-what-every-developer-ought-to-know/)  
       - [i18next](https://www.i18next.com/)  