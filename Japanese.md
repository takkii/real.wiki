<div align="right">
   <p>言語を選択 / <a href="https://github.com/takkii/real/wiki/manual">英語</a> / 日本語 </p>
</div>

### 仕様

```markdown
・例外発生、Python 3.4以下、4.x以上。

・go_straight プロジェクトからpakeとpake.pyを移植しました。

・UNIX環境推奨、pynvim 0.5.0対応。

・realプロジェクトはconfigプロジェクトに依存しなくなりました。

・realは独立したプロジェクトです。
```

※ Python4対応時、ユーザーテストを行った上で更新いたします。

![real_ruby_method](https://github.com/takkii/photo/blob/main/images/real_ruby_method.gif)

※ real-time → ruby-complete → ruby-method

表示する単語を変更しました。

> :h real@ja

日本語のヘルプを表示します。

> :h real@en

英語のヘルプを表示します。

> :helptags ~/real/doc

_$HOME/real, PATH._

手動でヘルプタグを作成します。

#### Vim-Plugを使用、ユーザ向け 

```markdown
# :PlugInstallを実行してください。
Plug 'takkii/real'

# 単語リストを生成します。
cd ./.neovim/plugged/real/dict/
ruby ./ruby_method.rb

# ログフォルダーを作成します。
ruby ./tools/log_folder.rb
```

#### 開発者用

```markdown
cd $HOME
git clone git@github.com:takkii/real.git

# init.vimに追加
set runtimepath+=~/real

# realプロジェクト内で依存ライブラリ解消
pip3 install -r requirements.txt

# 開発者環境 (辞書生成)
ruby ./dev/copy_install.rb

# 開発者環境 (辞書移動)
ruby ./dev/move.rb

# 開発者環境 (辞書削除)
ruby ./dev/remove.rb
```

※ 更新履歴 : 2024/02/27