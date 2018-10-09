Welcome to the commands wiki!

本文档记录平时不经常用到的命令！

  

 
sed在Linux下是个强大的工具，这里主要说替换：

1、替换并输出（不修改源文件）：

sed  's/dog/cat/g' file      ##dog被替换的内容，cat替换的内容

2、备份后直接替换至源文件：

sed -i.bak 's/dog/cat/g' file

3、替换第n行到第m行：

sed 'n,ms/dog/cat/g' file  ##n、m为数字

4、# ## ### 替换内容xxx和***之间的内容：

sed '/A/,/B/s/dog/cat/g' file  ##替换A和B之间的内容

5、一次替换多个多个内容：

sed  -e  's/dog1/cat1/g' -e  's/dog2/cat2/g' file
