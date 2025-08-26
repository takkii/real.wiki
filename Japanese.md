<div align="right">
   <p>言語を選択 / <a href="https://github.com/takkii/real/wiki/manual">英語</a> / 日本語 </p>
</div>

### 仕様

```markdown
・例外発生、Python 3.4以下、4.x以上。

・UNIX環境推奨、pynvim 0.5.0対応。

・realプロジェクトはconfigプロジェクトに依存しなくなりました。

・realは独立したプロジェクトです。
```

~~go_straight プロジェクトからpakeとpake.pyを移植しました。~~

※ Python4対応時、ユーザーテストを行った上で更新いたします。

![real_ruby_method](https://github.com/takkii/photo/blob/main/images/real_ruby_method.gif)

※ real-time → ruby-complete → ruby-method → current python version

表示する単語を変更しました。

> :h real@ja

日本語のヘルプを表示します。

> :h real@en

英語のヘルプを表示します。

> :helptags ~/real/doc

_$HOME/real, PATH._

手動でヘルプタグを作成します。

#### ユーザ向け 

```markdown
# init.vim等に追加後、:PlugInstallを実行。
Plug 'takkii/real'
Plug 'takkii/dict'
```

#### 開発者用

```markdown
cd $HOME
git clone git@github.com:takkii/real.git

# ログフォルダーを作成/削除します。
cd real/tools
ruby cleaner.rb

# init.vim等に追加
set runtimepath+=~/real

# realプロジェクト内で依存ライブラリ解消
pip3 install -r requirements.txt
```

※ 更新履歴 : 2025/08/26