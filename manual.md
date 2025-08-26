<div align="right">
   <p>Select Language / English / <a href="https://github.com/takkii/real/wiki/Japanese">Japanese</a></p>
</div>

### Specification

```markdown
・ raise, python 3.4 and below, 4.x or higher.

・ UNIX environment is recommended, support pynvim 0.5.0.

・ real project no longer depends on config project.

・ real is independent project.
```

~~ported, pake and pake.py from the go_straight project.~~

※ When supporting Python4, we will update the conditional branch after doing the user test.

![real_ruby_method](https://github.com/takkii/photo/blob/main/images/real_ruby_method.gif)

※ real-time → ruby-complete → ruby-method to changes → current python version

> :h real@ja

Show Japanese help

> :h real@en

Show English help

> :helptags ~/real/doc

_$HOME/real, PATH._

Created, help tag manually.

```markdown
# Use Vim-Plug, Please :PlugInstall
Plug 'takkii/real'
Plug 'takkii/dict'

# development mode.
cd $HOME
git clone git@github.com:takkii/real.git

# Create/Delete log folder
cd real/tools
ruby cleaner.rb

# Add, init.vim
set runtimepath+=~/real

# In real project.
pip3 install -r requirements.txt
```

※ Update Logs: 2025/08/26