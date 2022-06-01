- [[Home]]
---
# Design Document
## 実装
### 構成
#### ディレクトリ毎の意味分け
- `(root)/` -> workflowで実行
- `src/` -> 処理の一連の流れ（1Actionでやるべきことが全部記述されている）
- `models/` -> オブジェクト指向のモデル．issueやarticleなどの状態を持つ．なるべく疎結合になるように気を付ける．
- `functions/` -> 関数群．状態を持たず，任意の場所で実行可能．モデル内部でも使用して良い．

#### ソースファイル
- [x] `closed.py`
    - issue closedで実行するプログラム。制御ラベルの種類によって`src/*.py`から実行する関数を選ぶ．
- [ ] `deleted.py`
    - issue deletedで実行するプログラム。記事の削除関数を実行する．
- [x] `src/article.py`
    - 記事更新プログラム．YAMLフロントマターとMarkdownからなる内容を解析し，`front/src/contents/articles/[slug]/index.md`他画像などを更新する．
- [x] `src/delete.py`
    - 記事削除プログラム．Issue idに対応するslugの記事／画像などを削除する．
- [ ] `src/fixed.py`
    - 固定ページの更新プログラム．`fixed/[name]`のissueラベルで起動．YAMLを解析して`front/src/contents/fixed/[name].json`他画像などを更新する．
- [x] `src/config.py`
    - Configの更新プログラム．`front/src/contents/etc/config.json`他画像などを更新する．
- [x] `models/issue.py`
    - issueを読み取って保持するモデル．issueのみで完結する処理を担当する．
- [x] `models/article.py`
    - 記事情報を管理するモデル．articleはissueから作成することも，`contents/article/*`から読み取ることも可能．`article.save()`で保存可能．
- [x] `models/config.py`
    - configを管理するモデル．`front/src/contents/etc/config.json`の情報をアップデートして保存する．
- [x] `models/consts.py`
    - パスやラベル名などの定数を管理する．テスト／本番で値を変えられる．
- [x] `functions/tags.py`
    - タグを管理する．`front/src/contents/etc/tags.json`の情報をアップデートして保存する．
- [ ] `functions/fixed.py`
    - fixedに関する処理．`front/src/contents/fixed/**.json`とかをアップデートする．
- [x] `functions/related/__init__.py`
    - `Article[]`を入力すると記事の関連度を計算して`front/src/contents/etc/related_articles.json`を更新する．
- [x] `functions/related/models/**/__init__.py`
    - tf-idfなどの文章ベクトル化モデル
- [x] `functions/related/models/**/tokenizer.py`
    - 形態素解析器
- [x] `functions/images.py`
    - 画像のDLやリサイズなどの関数群．
- [x] `functions/yaml_frontmatter.py`
    - issue bodyからのyaml frontmatterの抽出・辞書型として読み込んで返還
- [x] `functions/url.py`
    - URLのパースなどを行う
- [x] `functions/utils.py`
    - 簡単な関数の置き場．`format_time()`とか
- [x] `functions/ogp/external_ogp.py`
    - 外部記事OGPのDLを行い，`front/src/contents/etc/external_ogp.json`を更新する．
- [x] `functions/ogp/generate_ogp_image.py`
    - OGP画像を生成する関数．テーマやタイトルなどを引数として受け取りデザインを選択し，画像を保存する．
- [x] `functions/ogp/design/**/__init__.py`
    - OGP画像を実際に生成する関数．デザインしたPILデータを返す．  
      `design/**`は`git submodule`で簡単に追加できるようにする
- [x] `functions/ogp/design/common/abstract.py`
    - OGPデザインの抽象クラス
- [x] `functions/ogp/design/common/__init__.py`
    - OGP画像生成のための便利な関数

### フロント側ディレクトリ構成
- `front/src/pages/` ページ
- `front/src/components/` コンポーネント
- `front/src/lib/` 関数など
    - `front/src/lib/fs/` jsonなどの読み込み
    - `front/src/lib/consts.js` basePathなどの定数を管理する．
- `front/src/contents/`
    - `front/src/contents/articles/[slug]/index.md` 
    - `front/src/contents/fixed/[name].json`
    - `front/src/contents/etc/tags.json`
    - `front/src/contents/etc/config.json`
    - `front/src/contents/etc/related_articles.json`
    - `front/src/contents/etc/external_ogp.json`
- `front/src/public/static/`
    - `front/src/public/static/images/articles/[slug]/[md5].webp`
    - `front/src/public/static/images/external_ogp/[md5].webp`
    - `front/src/public/static/images/thumbnail/[slug].jpg`
    - `front/src/public/static/images/fixed/[name]/[field_name].webp`
    - `front/src/public/static/images/config/[field_name].webp`
    - `front/src/public/static/favicon.ico`

### フロー
1. Issueの操作を検知。
    - closed
    - deleted
1. workflowが起動．アクションの種類ごとにプログラムを実行。
1. `closed.py` ⇒ ラベルなどから適切なプログラムを(`src/**`から関数を選択し)実行  
   `deleted.py` ⇒ 記事の削除プログラム(`src/delete_article.py`)を実行
1. `src/**`には一連の処理を担うmainプログラムを配置
