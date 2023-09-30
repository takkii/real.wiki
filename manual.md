### Env

> Unofficial Rubyist's, Deoplete plugins.

> raise, python version below 3.5.

※ When supporting Python4, we will update the conditional branch after doing the user test.

![real_complete](https://github.com/takkii/photo/blob/main/images/real_deoplete.gif)

※ real-time → ruby-complete to changes.

> :h real@ja

Show Japanese help

> :h real@en

Show English help

```markdown
cd $HOME

# Set the config when adding a list with a csv file.
git clone git@github.com:takkii/config.git

# There is an autorun file in the repository.
git clone git@github.com:takkii/real.git

cd real

# install
ruby install.rb

# uninstall
ruby uninstall.rb

# Create real_log folder, Log when real crashes.
ruby log_folder.rb

# Use Vim-Plug.
Plug 'takkii/real'
Plug 'takkii/config'

※ Config in load.yml. Search Two PATH, Home Folder and vim-plug to Neovim env.
```

※ Update Logs: 2023/05/26