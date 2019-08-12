移动命令行
	mv命令来为文件或目录改名或将文件由一个目录移入另一个目录中。该命令等同于DOS系统下的ren和move命令的组合。它的使用权限是所有用户。
	(1)将/usr/udt中的所有文件移到当前目录(用”.”表示)中：
		$ mv /usr/udt/* .
	(2)将文件test.txt重命名为wbk.txt：
		$ mv test.txt wbk.txt
	（3）把当前目录的一个子目录里的文件移动到另一个子目录里
		mv  文件名/*  另一个目录
	（4）移动当前文件夹下的所有文件到上一级目录
		mv * ../

删除文件命令行
	1. 删除文件夹【rm】
	2. Linux删除目录很简单，很多人还是习惯用rmdir，不过一旦目录非空，就陷入深深的苦恼之中，现在使用rm -rf命令即可。
	3. 直接rm就可以了，不过要加两个参数-rf 即：rm -rf 目录名字
	4. -r 就是向下递归，不管有多少级目录，一并删除
	5. -f 就是直接强行删除，不作任何提示的意思

返回上级文件夹命令行
 cd .. 

解压命令
1. filename.zip的解压: unzip filename. zip.
2. filename.tar.gz的解压: tar -zxvf filename. ...
3. 其它选项和tar.gz解压含义相同 filename.tar.xz的解压: ...
4. 注意J大写 filename.tar.Z的解压: ...
5. 注意Z大写 关于tar的详细命令可以
6. 对于分卷压缩的情况，应按照如下进行，首先合并，然后解压
cat eclipse.tar.gz*>eclipse.tar.gz
tar xzvf eclipse.tar.gz

观测命令
1．命令格式：
watch[参数][命令]
2．命令功能：
可以将命令的输出结果输出到标准输出设备，多用于周期性执行命令/定时执行命令
3．命令参数：
-n或--interval  watch缺省每2秒运行一下程序，可以用-n或-interval来指定间隔的时间。
-d或--differences  用-d或--differences 选项watch 会高亮显示变化的区域。 而-d=cumulative选项会把变动过的地方(不管最近的那次有没有变动)都高亮显示出来。
-t 或-no-title  会关闭watch命令在顶部的时间间隔,命令，当前时间的输出。
4．使用实例：
命令：每隔一秒高亮显示网络链接数的变化情况
watch -n 1 -d netstat -ant
切换终端： Ctrl+x
退出watch：Ctrl+c

查看内存情况
 free -m
可以查看RAM和SWAP的大小和使用情况
