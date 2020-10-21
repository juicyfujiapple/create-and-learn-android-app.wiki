# 作りながら学ぶAndroidアプリ開発

## まえがき

このドキュメントは私 (juicyfujiapple) が考えたサンプルアプリの仕様に, 開発する上での提案を織り交ぜたものです. 仕様は何段階かに区切られており, 一段階ずつクリアしながら完成形を目指します. 徐々に難易度が上がっていく仕様に沿って一つのアプリを開発することで, Androidアプリ開発における重要トピックに一通り触れることができます. 技術的な解説については基本的に公式ドキュメントを紹介するにとどめます. 

このドキュメントは誰でもコメントをつけられるようにしてあります。意味がわからない部分などあればコメントしてください。	

次のページからアプリの仕様が始まります.


# PageWatcher

## どんなアプリか

気になるwebページが更新されているかどうかを手作業で毎日毎日チェックしているあなたに代わり, 更新をチェックしてお知らせするAndroidアプリ. 

完成形では, ユーザーはチェックしたいWebページのURLと, 注目している見出し文の冒頭部分 (その見出しの文言に変化があれば更新されたとみなす) を入力してアプリに登録し, アプリが閉じられた後も定期的に起動してページを見に行き, 更新があればステータスバーのアイコンと通知でユーザーに知らせる.


## 仕様 Lv.1 - URLと見出しの入力


### ホーム画面のイメージ

あくまでイメージであり、厳密にこの通りでなくても良いが情報の不足があってはならない。例えば「チェックしているページ」はURLと見出し文が2行で表示されてほしい。



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.png "image_tooltip")


上の画面で例に用いたwebサイト (Navigating with... という見出しの位置にあるテキストが更新のチェック対象となる):

 

<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")



### URLと見出しが登録できる機能



*   ホーム画面で, ユーザーはチェックしたいWebページのURLと見出し文を入力し, アプリに登録できる (登録と言ってもアプリを終了したらデータは残らなくてよい)
*   ユーザーが登録ボタンを押すとホーム画面の "チェックしているページ" のリストにURLと見出しが上から追加されていく (画面のイメージの④)
*   ユーザーはこの登録作業を繰り返すことができる


### 提案



*   まずは[Androidエミュレータをダウンロード](https://developer.android.com/studio/run/emulator)（時間がかかる. Pixel 2 API 29 など、GooglePlayService対応のものがいいかもしれない）
*   エミュレータをダウンロードしている間に、公式デベロッパーガイドの [はじめに](https://developer.android.com/guide?hl=ja), [初めてのアプリを作成する](https://developer.android.com/training/basics/firstapp?hl=ja), [アプリの基礎](https://developer.android.com/guide/components/fundamentals?hl=ja) を各自のレベルに合わせて必要な部分を読み, ガイドに沿ってシンプルなアプリを作る. 作ったアプリはそのままPageWatcherに使えそう
*   プロジェクトに変更を加えたり、もとに戻って確認したりを繰り返すことになりそうなので、[プロジェクトにお好みのバージョン管理システム(VCS)サポートを加え](https://developer.android.com/studio/intro#version_control_basics)<span style="text-decoration:underline;">る.</span> 仕様Lv.1のブランチ (gitの場合) を作ってそこで開発を始める
*   登録したページのリストをどう作るかが今回最大の課題です. やり方は二つありそうですが, 公式の情報をたよりに作るのも練習なのでここは a. の方法を選んでください. ただし b. を先に読んでおいたほうが全体がわかりやすくなるかもしれません:
1. (現在推奨、だが日本語ドキュメントは少ない) [RecyclerViewの公式ガイド(難しめ)](https://developer.android.com/guide/topics/ui/layout/recyclerview?hl=ja#java)を読みつつ, 用語が意味不明なので[RecyclerViewの用語集(英語)](https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView?hl=ja#glossary-of-terms:)で確認しつつ, できればそのまま実装してみたり, それでも難しそうなので [RecyclerViewのサンプルを探してAndroidStudioからダウンロード](https://developer.android.com/studio/write/sample-code)し、アプリを走らせてみたり、使えそうなコードを参考にしてみる
2. [ListViewで行く](https://akira-watson.com/android/listview_1.html)


## 仕様 Lv.2 (工事中)



*   登録済みURLの右横のバッテンのボタンを押すと登録を解除できる
*   入力したページがストレージに記録され, アプリを再起動した後も残る \
[Room を使用してローカル データベースにデータを保存する](https://developer.android.com/training/data-storage/room?hl=ja)
*   ユーザーはChromeで好みのWebページを開いているとする. Chromeの設定→シェアボタン→PageWatcher を開き


## 仕様 Lv.3 (工事中)


### Webページの登録



*   登録時, 指定された見出しがページ内に見つからなければ「見出しが見つかりません」とダイアログを表示する
*   登録の際, 見出しのチェックのためにデータ通信が発生しユーザーを待たせることになる. その間アプリが無反応だとユーザーは不安になるので, 「くるくる回るあれ」を表示して通信中だとアピールする


## 仕様 Lv.4 (工事中)


### Webページの登録



*   