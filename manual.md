### 環境構築

```markdown
cd $HOME

# 本体
git clone git@github.com:takkii/real.git

# 辞書
git clone git@github.com:takkii/config.git

# 本体に移動
cd real

# インストール (configレポジトリ + 依存ライブラリ)
ruby install.rb

# アンインストール (configレポジトリ + 依存ライブラリ)
ruby uninstall.rb

# Use Vim-Plug.
Plug 'takkii/real'
```

_以上_