下面仅列举一些常用的命令的参数，可用`COMMAND --help` 查看更多的`COMMAND`的用法。

注：全大写的单词代表命令中用户需替换的字符

## 登录节点
```
ssh USERNAME@SERVER       远程登录SERVER，用户名为USERNAME
```

## 查看节点的系统信息
```
lscpu  显示CPU的全面性能
cat /proc/cpuinfo   显示CPU信息
cat /proc/version   显示操作系统信息
date  显示系统日期
free -g     显示所在节点CPU内存使用情况
du -H     显示所在节点文件的大小
...
```

## 文件和目录
```
cd /home    进入 /home 目录
cd ..       返回上一级目录 
cd ../..    返回上两级目录 
cd          进入个人的主目录 
cd ~        进入个人的主目录 
cd -        返回上次所在的目录 
pwd         显示工作路径 
ls          查看目录中的文件 
ls -a       显示隐藏文件 
ls *[0-9]*  显示包含数字的文件名和目录名 
mkdir DIR   创建一个叫DIR的目录
vi FILE     创建一个叫FILE的文件
rm -r DIR   删除一个叫DIR的目录
rm FILE     删除一个叫FILE的文件
cp FILE1 FILE2     创建文件FILE2，并将FILE1的内容复制到其中
ln -s FILE LINK    创建一个指向FILE文件的软链接LINK
ln FILE LINK       创建一个指向FILE文件的物理链接LINK 
less FILE          查看FILE内容
more FILE          查看长文件FILE内容
head FILE          输出文件前10行
tail FILE          输出文件末10行
cat FILE1 FILE2    将FILE2内容粘贴到FILE1所有行下面，输出
paste FILE1 FILE2  将FILE2内容粘贴到FILE1所有列后面，输出
sort -k2 FILE      将FILE按第二列排序
uniq FILE          将FILE中不同的行输出
comm -1 FILE1 FILE2   比较FILE1和FILE2内容，删除FILE1所含内容输出
...
```

## 文件搜索命令
`find`, `grep`, `awk`,`sed`功能强大，options众多，需系统学习。
```
find DIR FILE       在DIR中系统搜索文件FILE
grep PATTERN FILE   将FILE中所有含PATTERN的行输出
awk   方便对FILE行和列进行一系列查找和输出操作
sed   查找，替换，限制搜索行范围等
...
```

## 文件下载
```
wget URL   下载URL中的文件，如wget http://molpopgen.org/software/msstats/msstats-0.3.1.tar.gz 为下载名为msstats-0.3.1.tar.gz的压缩包
curl 
...
```
注：对于特大文件的下载，查看相应平台详细介绍，可能有快捷通道。

## 文件传输
```
scp FILE USERNAME@SERVER:~/DIR    将FILE远程传输到USERNAME@SERVER 下面的~/DIR 目录下
scp -r DIR1 USERNAME@SERVER:~/DIR2   将DIR1目录远程传输到USERNAME@SERVER 下面的~/DIR2 目录下
rsync 
...
```
注：对于特大文件的传输，查看相应平台详细介绍，可能有快捷通道。


## 打包和解压文件
```
打包
bzip2 FILE           压缩文件FILE
gzip FILE            压缩文件FILE
rar a FILE.rar FILE1 FILE2 DIR    将FILE1,FILE2,DIR 同时打包为FILE.rar文件
tar -cvf FILE.tar FILE1 FILE2 DIR   将FILE1,FILE2,DIR 同时打包为FILE.tar文件
tar -cvfj FILE.tar.bz2 DIR          将DIR打包为FILE.tar.bz2文件
tar -cvfz FILE.tar.gz DIR           将DIR打包为FILE.tar.gz文件
zip -r FILE.zip FILE1 FILE2 DIR     将FILE1,FILE2,DIR 同时打包为FILE.zip文件
...

解压
unzip FILE.zip        解压FILE.zip
bunzip2 FILE.bz2      解压FILE.bz2
gunzip FILE.gz        解压FILE.gz
rar x FILE.rar        解压FILE.rar
unrar x FILE.rar      解压FILE.rar
tar -xvf FILE.tar -C DIR     解压FILE.rar到目录DIR
tar -xvfj FILE.tar.bz2       解压FILE.tar.gz2
tar -xvfz FILE.tar.gz        解压FILE.tar.gz
...
```

## 软件安装
软件的安装根据软件的来源不一，安装方式迥异。常见的来源包括**系统库，C/C++程序，Java程序，Github包，已经安装在系统中的和已编译好的可执行文件**。另外，有些HPC平台没有root access，无权限安装到系统目录下，一般安装在自己的指定目录下。对于有root access的平台，尽量不要安装在系统目录下。若经过评估，是实验室广泛使用的软件，需要咨询管理员来安装。

 - 已编译好的可执行文件

    实验室软件硬盘中积累了许多玉米基因组学领域常用软件的可执行文件，如果版本合适，可直接上传到HPC服务器中。目前已存的软件列表如下
      ```

      ```
    拷贝后的可执行文件往往需修改权限，注意调用PROGRAM的时候，需指定PROGRAM所在的绝对目录~/DIR。
      ```
      chmod +x ~/DIR/PROGRAM
      ~/DIR/PROGRAM --help
      ```

 - 已经安装在系统中的包

    安装软件前可先用如下命令查看软件是否已经由系统管理员安装：
    ```
    module avail
    ```
    若在列表中，可以通过下面的方式load即可：
    ```
    module load PACKAGE
    ```
    注：常见的包如`python`和`R`可能有多个版本已经安装在系统中，若默认的软件版本不适合自己的需求，可以load之前的版本，再运行程序。
    
 - 系统库
    ```
    yum install PACKAGE    下载并安装PACKAGE包（Fedora, RedHat及类似系统）
    rpm -ivh PACKAGE.rpm   安装一个rpm包（Fedora, RedHat及类似系统）
    apt-get install PACKAGE   安装或更新一个PACKAGE包（Debian, Ubutnu已经类似系统）
    dpkg -i PACKAGE.deb    安装或更新一个PACKAGE deb包（Debian, Ubutnu已经类似系统）
    which PACKAGE    显示一个可执行文件PACKAGE的完整路径
    ```
 - C/C++ 程序

    假定软件安装在指定的目录`~/bin`中，常见的程序安装步骤如下：
    ```
    wget http://www.best-software-ever.com/thesis-in-a-box.tar.gz      下载软件
    tar -xvzf thesis-in-a-box.tar.gz   解压缩
    cd thesis-in-a-box    
    ./configure --prefix=/home/<username>/bin     指定安装路径
    make                 编译软件
    make install         安装软件

    ~/bin/thesis-in-a-box --help   测试安装完成，查看软件帮助
    ```
    注：以上是一般的C/C++包安装流程，解压缩文件后往往有README或INSTALL文件，可以先细读，确保上述过程是正确的，有时安装前需要load 一些安装好的包如`gcc`等。此外，上述流程会把二进制文件安装在`~/bin`，如果这个软件需要安装文件到`include/`或者`lib/`，则需要询问全局安装到系统目录下。

 - Java 程序

    JAVA程序的安装相对简单，因为Java本身是跨平台兼容的。Java在计算机和程序之间创造了一层Java虚拟机（Java virtual machine, JVM），使得任何Java可执行文件(`.jar`)都可以运行，只要有`.jar`文件就可以无需编译，在几乎任何平台运行。以`BEAGLE`为例：
    ```
    wget http://faculty.washington.edu/browning/beagle/beagle.jar   下载BEAGLE
    java -Xmx800m -jar beagle.jar data=data.bgl trait=T2D out=example   按照BEAGLE的指导文件设置参数运行BEAGLE
    ```
    由此可见，无需编译可直接运行Java程序。如果源代码含有`build.xml`文件，则只需要在同一目录下运行
    ```
    ant compile jar
    ```
    即可生成`.jar`文件。`ant`（相当于`make`）的更多用法参考http://ant.apache.org/manual/tutorial-HelloWorldWithAnt.html。

 - Github 包

    Github包和其他软件不同在于获取方式，只需要克隆（clone）和下载zip包即可，安装方式需参考解压后的安装指引文件，一般在`README.md`。如果Github包更新版本，需要将之前的zip包删除，重新下载安装。举例说明安装PACKAGE包：
    ```
    cd ~/softwares    将zip包下载到指定目录，如softwares目录下

    git clone https://github.com/USER/PACKAGE.git     通过clone形式下载
    或者
    wget https://github.com/USER/PACKAGE.zip   直接下载zip包
    unzip PACKAGE.zip

    按照安装指示安装PACKAGE
    (optional) 将PACKAGE安装好的二进制文件放入软件安装目录下`~/bin`
    ```

## 更多资源

Linux系统的使用是一个常用常学的过程，一开始可以系统学习基本的命令，使用过程中多用搜索引擎，多总结。下面是初学者的一些免费课程和网站：

http://www.magedu.com/74163.html

http://c.biancheng.net/linux/

