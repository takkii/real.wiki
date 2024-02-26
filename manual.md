### Specification

> raise, python 3.4 and below, 4.x or higher.

> ported, pake and pake.py from the go_straight project.

> UNIX environment is recommended.

※ When supporting Python4, we will update the conditional branch after doing the user test.

![real_complete](https://github.com/takkii/photo/blob/main/images/real_deoplete.gif)

※ real-time → ruby-complete to changes.

> :h real@ja

Show Japanese help

> :h real@en

#### Show English help

```markdown
cd $HOME

# Set the config when adding a list with a csv file.
git clone git@github.com:takkii/config.git

# There is an autorun file in the repository.
git clone git@github.com:takkii/real.git

cd real

# install
ruby ./tools/install.rb

# uninstall
ruby ./tools/uninstall.rb

# Create real_log folder, Log when real crashes.
ruby ./tools/log_folder.rb

# Use Vim-Plug.
Plug 'takkii/real'
Plug 'takkii/config'

※ Config in load.yml. Search Two PATH, Home Folder and vim-plug to Neovim env.
```

※ Update Logs: 2024/02/26