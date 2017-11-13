```
$ mkdir vim-cvs
$ cd vim-cvs
$ rsync -av rsync://vim.cvs.sourceforge.net/cvsroot/vim .
$ cd vim
$ mkdir tmp
$ cvs2git --blobfile=tmp/blob.dat --dumpfile=tmp/dump.dat --username=cvs2git --keep-cvsignore --encoding=utf-8 --fallback-encoding=utf-8 vim
$ cd ../../
$ mkdir vim-cvs2git
$ cd vim-cvs2git
$ git init
$ cat ../vim-cvs/vim/tmp/blob.dat ../vimcvs/vim/tmp/dump.dat | git fast-import
```