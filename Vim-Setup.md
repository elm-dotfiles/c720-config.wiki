#Vim configuration
Here I explain every step of my vim setup.  

## Neobundle

Install NeoBundle:  
```
sudo apt-get install curl 
cd ~/Downloads
curl https://raw.githubusercontent.com/Shougo/neobundle.vim/master/bin/install.sh > install.sh
sh ./install.sh
```

Initialize/add to ~/.vimrc the stuff found [here](https://github.com/Shougo/neobundle.vim).  

***

## Plugins
A list of the plugins I installed and what they do, and how to configure them.  
### Syntastic
Add the following to the package section of ~/.vimrc:  
```
NeoBundle 'scrooloose/syntastic'		" syntax checking
```
Add the following lines at the bottom of ~/.vimrc: 
```
" syntastic default config
let g:syntastic_always_populate_loc_list = 1
let g:syntastic_auto_loc_list = 1
let g:syntastic_check_on_open = 1
let g:syntastic_check_on_wq = 0
```

Add these lines to the bottom for my preferred syntax checkers: 
```
" syntastic checkers
let g:syntastic_javascript_checkers = ['eslint'] 
let g:syntastic_sql_checkers = ['sqlint']
let g:syntastic_html_checkers = ['jshint']
let g:syntastic_jade_checkers = ['jade_lint']
let g:syntastic_JSON_checkers = ['jsonlint']
let g:syntastic_Markdown_checkers = ['mdl']
let g:syntastic_LESS_checkers = ['lessc']
let g:syntastic_python_checkers = ['flake8']
let g:syntastic_r_checkers = ['lint']
```

Install sqlint:
```
sudo gem install rake rspec bundler pg_query
sudo gem install sqlint
```

Install eslint, jshint, less, jade-lint:
```
sudo npm install eslint -g
sudo npm install jshint -g
sudo npm install jade-lint -g
sudo npm install less -g
```

Install flake8:
```
sudo pip install flake8
```

***

## Miscellaneous
Add the following lines to ~/.vimrc:  
- `let mapleader = ","` to change the mapleader to ,  
- `set number` to add line numbers