## 1 vi编辑器中文乱码

方法一: ESC 进入命令行模式，输入 :set encoding=utf8 即可显示

但是这种设置有一个确定，每次打开文件的时候都需要手动输入。所以我们直接设置下 vimrc 文件，一劳永逸。

方法二

1、输入命令 vim ~/.vimrc 因为是隐藏文件，所有vimrc前还有个点

2、输入代码

```
set fileencodings=utf-8,gb2312,gbk,gb18030
set termencoding=utf-8
set encoding=utf8
```

3、保存并退出，然后执行 source ~/.vimrc 就可以了