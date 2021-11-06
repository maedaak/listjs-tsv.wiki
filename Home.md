# list.jsとjekyllによる静的な図書館関係本リスト「１万件」チャレンジ

## 概要
GitHub PagesでList.jsとJekyllを使うにあたり、どの程度の規模まで耐えることができるかテストを行った。

## 使用データ
NACSIS-CATの総合目録データベースのCC-BY書誌情報を使用。
そのままだとRDFでありJekyllで処理できないため、大学図書館員のための図書館システム開発練習用データ( https://mbc.dl.itc.u-tokyo.ac.jp/data4librarysystem/ )の図書書誌TSVから、先頭１万件を抽出して使っている。

## TSVファイルをjekyllで処理するにあたり気づいたこと
Windowsのローカル環境のJekyllで試してから、GitHub Pagesに適用した。
その際に、Jekyllでエラーがでたので次の前処理を行っている。
- 半角の" (ダブルクォーテーション）を全角に変更
-- TSVのパースに影響があるように見えた
-- ただしく問題を回避する方法はありそうだが、今回はまず動かすことを優先している。
- 改行コードをLFに変更

## 現状の評価
- レスポンスは１万件でも問題ない
- d3.jsとlist.jsをシンプルに使えている
- HTMLのテンプレートはlist.jsのものであるが、利用は容易である

## 作りこみ
現在はList.jsの基本的な機能をもとに、次の作りこみを行っている。
- ヒット件数の表示
- iOS Safari対応
- 大量リストに合わせ、ページネーション表示のパラメータ調整
- 大量リストに合わせ、searchDelay の値を750に
- ファジー検索プラグインを追加、これによりアルファベットの大文字小文字に関係なくマッチするようになった
- filterを使った絞り込み（言語に適用）

## 今後の拡張
- 検討中

## 参照
### code4lib japan 2021ライトニングトーク
- 発表資料 https://www.slideshare.net/genroku/web-listjs-jekyll-github-pages
- GitHub Pagesで作ったサンプルページ https://maedaak.github.io/listjs_jikyll-test