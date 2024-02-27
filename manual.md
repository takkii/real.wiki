<div align="right">
   <p>Select Language / English / <a href="https://github.com/takkii/real/wiki/Japanese">Japanese</a></p>
</div>

### Specification

```markdown
・ raise, python 3.4 and below, 4.x or higher.

・ ported, pake and pake.py from the go_straight project.

・ UNIX environment is recommended, support pynvim 0.5.0.

・ real project no longer depends on config project.

・ real is independent project.
```

※ When supporting Python4, we will update the conditional branch after doing the user test.

![real_ruby_method](https://github.com/takkii/photo/blob/main/images/real_ruby_method.gif)

※ real-time → ruby-complete → ruby-method to changes.

> :h real@ja

Show Japanese help

> :h real@en

Show English help

> :helptags ~/real/doc

_$HOME/real, PATH._

Created, help tag manually.

#### Show English help

```markdown
# Use Vim-Plug, Please :PlugInstall
Plug 'takkii/real'

# create a word list.
cd ./.neovim/plugged/real/dict/
ruby ./ruby_method.rb

# Create log folder
ruby ./tools/log_folder.rb

# development mode.
cd $HOME
git clone git@github.com:takkii/real.git

# Add, init.vim
set runtimepath+=~/real

# In real project.
pip3 install -r requirements.txt

# Develop env (dictionary generate)
ruby ./dev/copy_install.rb

# Develop env (dictionary move)
ruby ./dev/move.rb

# Develop env (dictionary delete)
ruby ./dev/remove.rb
```

※ Update Logs: 2024/02/26