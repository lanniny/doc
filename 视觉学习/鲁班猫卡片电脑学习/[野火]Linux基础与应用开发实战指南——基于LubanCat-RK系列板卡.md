# Linux基础与应用开发实战指南

## Linux系统简介

Linux系统由Linus Torvalds （林纳斯·托瓦兹）于1991年发布在新闻组的内核发展而来， 由于它在发布之初就免费和自由传播，支持多用户、多任务及多线程，且兼容POSIX标准， 支持运行当时主流系统Unix的一些工具软件，使得它吸引了众多的使用者和开发者，逐渐发展壮大至今。

![未找到图片](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/linuxb002.jpg)

Linux系统的完整构成

人们制作发行版通常用于特定的用途，构建哲学理念不一，侧重点有所不同，因而Linux发行版可谓百花齐放。 其中以Debian、Suse及Fedora派系的发行版最为常见。对于基础用户来说，常常会困惑于安装某些软件时， 软件的安装帮助会针对不同派系的Linux给出不同的安装指令， 这实际是由于不同Linux派系之间使用不同的包管理软件（可理解为使用不同的软件商店），这无伤大雅。 常见的Linux发行版关系见下图。

![未找到图片](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/linuxb003.jpg)

### Debian派系

Debian派系下主要包含Debian、Ubuntu等发行版。

Debian的特色在于其海量的**软件支持和apt-get**软件包管理系统，而且其支持的硬件平台非常全面， 包括x86、AMD、MIPS、ARM、POWERPC等。

Ubuntu衍生自Debian，由于其易用性，可以说是最成功的Linux桌面版， 且它的成功已经开始漫延至其服务器版本，目前还推出了Ubuntu Core版本针对物联网等小型设备领域， 非常有发展前景。本书将采用Ubuntu作为开发主机的系统环境。

Debian和Ubuntu官网有非常丰富的使用教程，而且中文支持也很好， 推荐初学者多多浏览其中的内容，尤其是Debian。

Debian官网：[https://www.debian.org](https://www.debian.org/)

Ubuntu官网：[https://ubuntu.com](https://ubuntu.com/)

### 3.2.2. Fedora派系

Fedora派系下包含Fedora、Red Hat Linux、Red Hat Enterprise（RHEL）、CentOS等发行版。

Red Hat Linux是由Red Hat（红帽）发行的个人版本Linux，现已停止开发， 他们转而开发主要应用于服务器领域的Red Hat EnterpriseLinux（RHEL）， 即红帽企业版Linux。使用RHEL的好处是获得安全稳定的技术支持以及企业级的保证， 这正是众多服务器应用场景的核心需求，红帽公司也正是依靠提供这些服务成为了最赚钱的Linux公司。 现红帽公司已被IBM收购。

Fedora发行版是由社区基于RHEL构建的，由Red Hat公司赞助，它大胆采用和验证最新的技术， 部分经验证的技术会被加入至RHEL。因而Fedora与RHEL是被互惠互利关系。 从另一个角度看，Fedora也被认为是RHEL的小白鼠版本。

CentOS全名为Community Enterprise Operation System， 即社区企业操作系统，它由红帽遵循开源协议公开的RHEL源代码构建而成， 它们的区别在于CentOS提供免费的长期升级和更新服务，使用CentOS相当于使用RHEL而不寻求红帽的技术支持， CentOS在我国的小型服务器领域应用非常广泛。

### 3.2.3. Open SUSE派系

SUSE派系下包含SUSE、SUSE Linux Enterprise Server（SLES）、openSUSE等发行版， 它们的关系类似于Fedora， Red Hat Enterprise Linux（RHEL） 和CentOS的关系。 相对RedHat专长x86架构的计算机来说，SUSE在诞生之初就瞄准大型机，所以SUSE在大型服务器领域占有一席之地。

### 3.2.4. 麒麟

由于军政系统对信息安全要求严格，我国基于Linux内核构建了中标麒麟、优麒麟、银河麒麟等发行版， 其特色主要在于自主、风险可控。

## Linux命令行

[7. Linux命令行 — [野火\]Linux基础与应用开发实战指南——基于LubanCat-RK系列板卡 文档](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/linux_basis/command_line/command_line.html)

我们的LubanCat-RK系列板卡的桌面端有很多功能，我们可以根据图形化界面去完成大部分工作， 日常的基础应用都可以通过它的图形界面完成， 但界面做得再完善，还是有很多操作无法通过界面完成的，因为绝大部分程序本身根本就不提供界面， 或者界面只提供一小部分常用操作。但是几乎所有的程序都能通过命令行来调用运行， 并且通过命令行提供丰富的操作选项。尤其是做开发时，不要总想着有IDE，有当然好， 但我们要接受只能使用命令行的处境，实际上，用多了就习惯了。

Linus Torvalds（林纳斯）在其自传中提到，他在编写Linux操作系统内核的时候， 首要目标就是让Linux系统能兼容正常运行Unix下的Shell程序。因为Shell是命令行解释器， 他的Linux系统若能兼容Unix的Shell，那么大部分类Unix的程序也很容易做到兼容了。

在早期的Unix系统与用户就是通过Shell进行交互的，如下图所示，Shell对外接受用户输入的命令， 对内通过“系统调用”传递给内核，内核执行操作后把输出通过Shell呈现给用户，也就是说， Shell就是一个中间人。而Shell的英文原意是“壳”的意思，也是为了把它与内核区分开来。

![未找到图片](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/comman002.png)

在平时的交流中，有时我们会说打开Shell、终端（Terminal）或控制台（Console）， 严格来说它们实际上不是同一种的东西，但只要明白，当我们说打开Shell、终端或控制台的时候， 通常就是为了使用命令行控制系统。它们的严格区分如下，了解下即可：

- Shell：指命令行解释器，常见的解释器有bash，sh，在Ubuntu系统默认用的是bash解释器， 所以有时说bash也是指命令行。
- 终端（Terminal）：通常指用来运行Shell的程序，视场景的不同有不一样的名称， 如Ubuntu系统自带的叫本地终端，嵌入式开发板常常提供串口进行输入输出的串口终端， 通过网络访问的ssh终端。
- 控制台（Console）：特指某些终端，通常是指它的物理形态，如带键盘和显示器的物理设备。

### 命令提示符

当我们打开终端后，我们可以看到终端本身显示了一行字符，而且按回车后会重复出现：

![未找到图片](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/comman1.png)

```
root@lubancat:~#
```

实际上这行提示符分成以下几个部分：

- root ：“@”符号的左侧，它表示的是当前登录用户，上图使用的是 root用户登录。
- @ ：分隔符号，可理解为at，表示root用户at主机lubancat上。
- lubancat ：当前系统的主机名。
- “:” ：分隔符号。
- “~” ：冒号后表示用户当前所在的目录，此处的波浪线表示当前用户的家目录， root用户的家目录为 `/root` ,普通用户的目录在 `/home/（用户名）`
- “#”：命令提示符，Linux 用这个符号标识登录的用户权限等级。如果是超级用户， 提示符就是“#”，如果是普通用户，提示符就是“$”。

### 命令行体验

在终端中输入如下命令，注意如果使用的是中文输入法，要记得把它切换成英文模式。 另外，在以下命令中的波浪号“~”也是英文符号，还要注意终端中所有的内容都是区分大小写的：

```
# 在后面的说明中，#号表示注释，它后面的内容不要输入到终端中
# 从下面开始是你要在终端中输入的命令（不包括#号后的内容）：

cd /home    # 切换到/home目录
pwd         # 显示当前目录
cd ~        # 切换至家目录，~代表家目录，不同用户家目录不一样
pwd         # 显示当前目录
touch hello # 创建叫hello的文件
touch abc.c # 创建叫abc.c的文件
ls          # l是字母L的小写，不要把l输入成数字1或字母i的大写
ls -l       # 同上，两个l都是字母L的小写
```

- cd /home ：执行 “cd”命令，并以“/home”作为参数，表示切换至/home目录，命令执行后，我们 可以看到命令提示符已从 **root@lubancat:~#** 变为 **root@lubancat:/home#** 即其中的波浪符号“~”已变成“/home”。
- pwd：执行“pwd”命令，表示输出当前所在目录，可看到它的输出为“/home”，与命令提示符中的是一致的。
- cd ~ ：再次执行 “cd”命令，并以“~”作为参数，表示切换至“~”目录，命令执行后， 我们可以看到命令提示符中的路径已由“/home”变回“~”。
- pwd：再次执行“pwd”命令，输出当前所在目录，可看到它的输出为/root， 是当前用户的家目录，与命令提示符中的“~”表示的意思是一致的。
- touch + 文件名 创建文件
- ls ：执行“ls”命令，（注意这是字母L的小写， 不是数字1也不是字母i的大写），该命令表示列出当前目录下的内容
- ls -l ：执行“ls”命令，并带“ -l ”（同样地，注意这是L的小写，不是数字1也不是字母i的大写）选项， 该选项表示以列表的形式列出目录下的详细内容，可看到它比普通的ls命令多了很多内容，具体我们后面再分析。

### 命令的格式与帮助

####  命令的格式

通过以上的一些命令示例，我们大致可以归纳一下命令的格式：

```
commmand [-option] [argument]
```

命令的组成一般分三部分，每部分之间使用空格隔开，说明如下：

- command：命令名，如前面的cd命令，pwd命令，ls命令。
- -options：命令的选项，使用 `-` 开头的或 `--` 开头，如前面示例 `ls -l` 中的 `-l` 选项， 命令会根据具体的选项执行不同的操作。使用 - 时一般是选项的简写， 一些选项可以同时使用， `ls -la` 等价于 `ls -l -a` ，即同时使用“l”和“a”选项。 而 `--` 一般后面带选项的全名，如 `ls -a` 等价于 `ls --all` 。
- argument：命令参数，如前面cd命令中以“/home”可“~”参数作为路径名。

在命令格式中，使用“[ ]”括起来的内容表示它不是要求必需的，例如前面使用时cd命令时没有带选项， 使用pwd命令不带选项及参数。

#### 命令的帮助

Linux下系统本身就支持数不清的命令，不同的命令又带不同的选项， 输入的参数往往又有不同的意义，除了丢下一句“用多了就会记住”这不负责任的说法外， 使用命令其实还是有一些门道的。

每个命令都会带有一个 `-h` 或者 `--help` 的参数，可以用来打印一些帮助说明。 比如，如果现在不知道ls的选项a有什么用法，那么就可以执行下面的命令：

```
ls --help
```

### 自动补全

有些时候我们一时想不起命令的全称是什么，这时候就可以用到命令行的自动补全功能。就是键盘上神奇的“Tab”键。

假如我们知道有个命令是以“whic”开头，但想不起全称， 那么我们可以在终端输入“whic”然后按一下**“Tab”**键（在键盘上字母Q的左边），它会自动补全命令为“which”。

所以按一下“Tab”键时如果只有一个匹配的内容时它会自动补全，按两下“Tab”键则会列出所有的匹配项。

“Tab”键除了用来补全命令名，还可以自动补全路径，如我们使用cd命令输入“/home”参数时， 先输入“/ho”然后按下“Tab”键，它会把“/ho”自动补全为“/home”路径名， 这在使用命令行时是频繁使用的技巧，能减少我们的输入，而且不容易出错。

```
#创建一个新文件
touch embedfire

#输入cat em
#按下Tab键，会自动补全文件名
```

### 命令的退出与取消

在应用中我们有时会想要中止命令的执行，或者命令输入到一半的时候觉得输错了不想继续， 这时我们都可以通过**“Ctrl”+“c**”的组合键来结束。

### 命令究竟是什么

命令究竟是什么，当我们敲下命令“ls”后，Shell究竟做了什么事情。 在 [《Linux文件目录/bin目录》](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/linux_basis/linux_dir/linux_dir.html#bin) 小节中提到， /bin目录下包含了很多命令，如下图所示，可看到ls、lsblk、lsmod、mkdir等命令程序。

![image-20250406010139237](https://gitee.com/lanniny/image/raw/master/img/image-20250406010139237.png)

在终端中，我们使用which命令可以查看指定命令的路径，如查看ls、pwd、cd命令：

```
# 在后面的说明中，#号表示注释，它后面的内容不要输入到终端中

which ls    # 查看使用的是哪个ls命令
which pwd   # 查看使用的是哪个pwd命令
which sudo  # 查看使用的是哪个sudo命令
which cd    # 查看使用的是哪个cd命令
```

我们在Shell中输入ls命令与输入/bin/ls的作用是一样的，当我们输入Shell时， 它会到预定的目录下查找有没有该程序，如果有就使用命令选项及参数调用该程序执行， 并把程序的输出再呈现出来。而这个预定的目录我们可以通过如下命令来查看：

```
echo $PATH     # echo是输出命令，而"$PATH"是一个变量，表示输出变量内容
```

“$PATH”是终端使用的路径环境变量，它使用“: ”进行分隔，表示Shell将会在这些路径下寻找命令程序， 在其中我们可以看到/bin路径。也就是说，“$PATH” 路径环境变量让我们输入命令时省去了输入完整路径的麻烦， 而命令的本质大都是在文件系统中的一些应用程序。

### 常用命令

#### pwd命令

显示当前所在的文件夹位置

```
pwd
```

![未找到图片](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/comman31.png)

####  cd命令

cd命令是change dir的简写，它可以把终端当前所在的路径切换至目标路径。该命令的格式如下：

```
cd [目录名]
```

格式说明中 “目录名”就是要切换至的路径，若目录名称省略，则切换至当前用户的 home 目录 。

除某些有特殊要求的应用程序，Linux自带的所有命令在终端运行时，“目录名”都可以使用绝对路径或相对路径。

例如当前终端所在的路径为“/home/embedfire”，那么以下两个命令是等价的：

```
# 在后面的说明中，#号表示注释，它后面的内容不要输入到终端中
# 假如当前目录为/home/embedfire

cd test
cd /home/embedfire/test
```

它们都表示切换至“/home/embedfire/test”目录，这其中的“test”是相对路径， 而“/home/embedfire/test”是绝对路径。

特别地，我们需要知道目录的如下表示：

- “~”：波浪号，表示为当前用户的 home 目录
- “.”：一个英文句号，表示当前目录
- “..” ：两个英文句号，表示当前目录的上一级目录
- “/” ：斜杠符号，表示为根目录
- “-” ：减号，不是目录，但作为cd命令的参数时可以返回上一次cd切换前的目录。

我们尝试执行以下命令，进行目录切换实验，注意其中的embedfire是当前的用户名， 具体请根据自己的用户名进行修改。

```
#在后面的说明中，#号表示注释，它后面的内容不要输入到终端中
cd /           # 切换至根目录
ls             # 列出当前目录的内容（根目录）
cd -           # 返回至上一次的目录（家目录）
cd ..          # 切换至上一级目录
ls             # 列出当前目录的内容（home目录）
cd /home/cat/  # 切换至cat家目录
```

注意以上命令中，命令名cd与路径名之间是有空格的，实际上包括以后使用的所有命令中， 命令名，命令选项以及命令参数之间都是要使用空格分隔开的。

#### mikdir 命令 

mkdir命令是make directory的简写，它可以在文件系统中创建一个新的目录。其命令格式如下：

```
mkdir [-p] 目录名
```

命令格式中的“目录名”就是要创建的目录路径，“-p”选项可以不输入，若使用了“-p”选项， 当创建的目录名包含的上级目录不存在时，它会自动创建所有不存在的目录。

我们尝试执行以下命令：

```
#在后面的说明中，#号表示注释，它后面的内容不要输入到终端中
ls                   # 列出当前目录的内容，此时没有testdir目录
mkdir testdir        # 创建目录testdir
ls                   # 列出当前目录的内容，发现多了testdir
mkdir other/test     # 创建目录other/test，因为other不存在，报错
mkdir -p other/test  # 使用 -p 选项创建目录other/test
ls                   # 列出当前目录的内容，发现other目录
ls other             # 列出other目录的内容，发现test目录
```

#### touch命令

touch命令可以创建不存在的文件，或者touch通过参数修改目录或文件的日期时间， 就是触摸一下，更新它的时间。

它的命令格式如下：

```
touch 文件名
```

####  ls命令

ls命令是list的简写，在前面我们已经频繁使用，它是Linux下最常用的指令， 功能为显示指定目录下的内容（文件及子目录），还可以查看文件大小，修改日期等等信息。

ls命令格式如下：

```
ls [选项] [目录]
```

当“目录”参数省略时，它会列出当前目录的内容。

除了基本的显示，ls命令还有以下常用选项：

- -a： 显示所有文件及目录 (ls内定将文件名或目录名称开头为“.”的视为隐藏档，不会列出)
- -l ：注意这是字母L的小写，除文件名称外，将文件型态、权限、拥有者、文件大小等信息详细列出
- -t ：将文件依建立时间之先后次序列出
- -A： 同 -a ，但不列出 “.”(当前目录) 及 “..”(父目录)
- -R ：若目录下有文件，则该目录下的文件也会列出，即递归显示

尝试执行如下命令：

```
#在后面的说明中，#号表示注释，它后面的内容不要输入到终端中
ls          # 列出当前目录的内容
ls -a       # 显示当前目录下的所有内容
ls -A       # 显示当前目录下除“.” 及 “..”外的所有内容
```

从上图可以看到，缺省参数下的ls命令只能列出非隐藏的文件或者文件夹， 而ls -a或者ls -A这两条命令会把所有文件，包括隐藏文件在内的都罗列出来。 在linux中，以点“.”开头命名的文件在系统中被视为隐藏文件。不过ls -a 和 ls -A这两个命令的执行结果， 区别在于是否列出“.”和“..”。

除此之外，在终端上罗列出来的文件是白色的字体，而文件夹是淡蓝色的字体，以此来区分文件和文件夹。

特别地，有时我们需要查看文件的详细信息，可以使用“-l”参数，我们尝试执行以下命令：

```
ls -l
```

可以看到如下图 参数l的执行结果， 得到当前目录下所有文件所占用的空间总和以及一个7个字段的列表。

#### cat命令

cat命令是concatenate的简写，译为串联，即它可以把两个内容串联起来， 我们通常使用它在终端下输出文件的内容进行查看。

```
cat 文件名
```

```
cat /etc/hostname
```

#### echo命令

echo命令的功能是在终端上打印一段文字，也可以把终端的变量内容打印出来。

```
echo "字符串"
echo 字符串
echo $变量名
```

使用echo命令时，带双引号和不带双引号的效果是一样的， 使用引号时，要注意用英文符号。

我们尝试执行如下命令：

```
#在后面的说明中，#号表示注释，它后面的内容不要输入到终端中
echo "test"    # 打印字符串test
echo test      # 打印字符串test
echo $PATH     # 打印环境变量PATH
echo "$PATH"   # 打印环境变量PATH
```

![未找到图片](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/comman22.png)

#### 输出重定向到文件

在上面看到命令执行后都是输入到终端显示，有时我们希望把命令执行的结果保存到文件进行分析，这时我们可以使用 输出重定向到文件的控制符“>”或“>>”，其中“>”会直接用输出覆盖原文件， 而“>>”则把输出追加到原文件的末尾。

使用格式如下：

```
命令 > 文件名
命令 >> 文件名
```

重定向时文件不存在会自动创建。

尝试执行如下命令：

```
#在后面的说明中，#号表示注释，它后面的内容不要输入到终端中
echo test > file.txt    # 把echo test的输出重定向至file.txt文件
cat file.txt            # 查看file.txt文件的内容
echo abc > file.txt     # 把echo abc 的输出重定向至file.txt文件
cat file.txt            # 查看file.txt文件的内容
echo 123456 >> file.txt # 把echo 123456的输出重定向追加至file.txt文件
cat file.txt            # 查看file.txt文件的内容
ls > file.txt           # 把ls命令的输出重定向至file.txt文件
cat file.txt            # 查看file.txt文件的内容
```

上图演示了echo命令和ls命令的输出重定向至文件file.txt中，重定向执行命令后输出不会显示在终端上。

![未找到图片](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/comman23.png)

####  rm命令

rm命令是remove的简写，它的功能是删除一个或多个文件或目录。

其命令格式如下：

```
rm [选项] 一个或多个文件/文件夹名
```

使用rm命令删除内容时，文件是会被直接永久删除的，它并不会放到回收站中再确认。 所以在使用rm命令前，一定要考虑清楚。 特别是如果你使用的是系统管理员账户或者通过后面介绍的sudo命令获取了系统权限， 那么只需要一句命令就可以实现删库跑路，酿成大祸！

它支持的选项如下：

- -i：删除文件或文件夹前，终端会逐一询问确认
- -r：将目录及其包含的子目录或文件全部删除
- -f：忽略不存在的文件，无需逐一确认

虽然rm命令使用不当很容易造成严重后果，但不能因噎废食，而且趁我们现在的系统是刚安装的， 没有什么重要内容，在家目录进行操作通常也不会影响到系统的正常运行， 所以大可以放心去运行以下命令进行实验：

\#先创建一些试验文件给后面删除

#### su命令

```
su + 用户名
输入该用户的密码，即可切换用户
```

#### sudo命令

udo命令是switch user do的简写，意思是切换用户去做某件事情。

在Linux中，有一个名为root的超级用户。它可以做任何事情，权力越大，责任越令，从而使当前用户获得root权限， 并执行其后的命令。着你的输入而显示星号（*）！自信地在键盘上敲入密码，然后按回车即可。们直接尝试用rm命令删除， 也会提示权限不足，再增加sudo后即可删除。而且可以发现这时不需要再次输入密码了， 也就是说认证成功后能维持一段时间，但是使用命令时，还是要添加sudo操作。

有时我们在执行命令时忘记添加sudo前缀，执行失败提示时才想起要加sudo， 这时可以使用“sudo !!”的方式使用sudo权限重新执行上一条命令。

```
#在后面的说明中，#号表示注释，它后面的内容不要输入到终端中
cd /home             # 切换至/home目录
touch test.txt       # 提示没有权限

sudo !!              # sudo加两个感叹号，重新使用sudo权限执行上一条命令
```

#### cleat命令

终端执行各种命令后会保留之前的内容在屏幕上，如果觉得碍眼，可以直接运行clear命令清除：

```
clear
```

#### reboot/poweroff命令

在终端上，reboot/poweroff命令来控制系统的重启与关机。直接使用如下命令即可：

```
reboot
poweroff
```

## 用户与文件

### 用户及用户组

Linux操作系统同样也是多用户操作系统，其中具有管理其他用户和计算机的全部资源的用户， 称为root。

安卓系统，实质上也是基于Linux，安卓手机上常常提到的root权限， 也就是获取最高的权限，就跟电脑获取超级管理员的权限是一样的。

在Linux中，每个用户都有一个特定的编号——UID，用于标识一个系统用户。Linux将标号0的uid分配给root用户， 它可以分配给每个用户不同的权限，因此每个用户可进行的操作也不同。

我们可以通过id命令来查看当前用户的UID值（关于如何使用命令在下一章介绍，此处先了解）：

```
id
```

![image-20250406021202062](https://gitee.com/lanniny/image/raw/master/img/image-20250406021202062.png)

上图中的gid用于标识当前用户所在的分组（Group），每个用户可以对应多个分组。 就像学校里面有音乐社，动漫社，文学社等社团，每个学生可以参加多个社团， 这样才能够接触到各种各样有趣的东西。Linux系统拥有多个分组，每个用户分组就相当社团， 用户如果是多个用户组的成员，就可以访问其他分组对应的文件， 前提是该分组的文件允许其他用户访问，这就需要了解另一个知识点：文件权限。

![未找到图片4|](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/usergr2.png)

### 文件

Linux一切皆文件

Linux的文件属性，可以分为读权限、写权限、执行权限。

读权限以及写权限，为读取文件内容的权限和修改文件内容的权限。望文生义即可，这里不过多赘述

关于执行权限，是指可以加载到内存中，并由操作系统加载程序执行的文件。在Windows操作系统中， 我们接触最多的应该是后缀为.exe的文件。但是对于Linux来说，它并不是通过后缀名来识别文件类型的， 如果我们想要执行某个可执行文件，则需要为其添加执行权限，即勾选前面的“允许作为程序可执行文件”。

除此之外，关于Linux文件权限，还需要分三种情况：文件拥有者（owner），分组成员（groups）以及其他分组成员（other）。 如本示例中的文件允许文件拥有者cat对该文件的内容进行读写操作， 而对于cat分组以及其他分组的用户则只能阅读该文件，并不能对该文件进行修改。 如果我们想修改其他分组的文件，我们可以修改该文件分组所拥有的权限。

我们可以以cat用户登录系统，然后创建一个新文件

```

#如果是root就切换为普通用户
su cat
#输入密码

#切换目录
cd /home/cat

#查看文件的权限
ls -l
```

![image-20250406143454647](https://gitee.com/lanniny/image/raw/master/img/image-20250406143454647.png)

- 可以看到文件和文件夹的开头都有一串字符字符，下面给大家分析一下

各个字段的说明如下：

- 第一字段：文件属性

  文件属性共有十个字符，第一个字符代表文件的类型，字符“-” 表示该文件是一个普通文件； 字符“d”是dirtectory(目录)的首字符，表示该文件是一个目录;字符“I”，表示该文件是个链接文件。

  后面的九个字符，每三个为一组，分别表示文件拥有者的权限、文件所属组拥有的权限以及其他用户拥有的权限。 字符“r”代表的是读（read）权限，字符“w”代表的是写（write）权限，字符“x”代表的是执行（execute）权限。

- 第二字段：链接占用的节点/子目录的个数

  第二字段的含义，主要取决该文件的类型，如果是文件的话，则表示该文件所具有的硬链接数。 某个文件的第二字段如果等于1的话，代表没有其他指向该文件的硬连接。

  根据 Linux 系统存储文件的特点，链接的方式可以分为两种，分别是硬链接和软链接（符号连接）。 软链接，类似于Windows操作系统的快捷方式。而硬链接，则是相当于把该文件复制一份， 同时加上自动更新。当我们修改了硬链接文件的内容，源文件也会被修改。 当为某个文件创建硬链接时，该字段的值便会加1。可以使用ln命令创建软链接和硬链接， 当前只要知道有这回事即可，先不要纠结软链接和硬链接的概念。

  对于文件夹来说，第二字段则表示该文件夹下有多少个子目录。空文件夹的话， 该值默认等于2，这是因为包含了“.”和“..”子目录。

- 第三字段和第四字段：文件拥有者和文件所在的组

![未找到图片4|](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/usergr4.png)

可以看到该文件夹的拥有者，即现在登录的用户拥有所有的执行权限的， 而其他用户以及和他一个组的用户就只有读的权限(超级用户除外)

超级用户创建的文件也同样如此

```
#使用超级用户创建文件按
sudo touch hello

#查看文件属性
ls -l
```

![未找到图片4|](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/usergr5.png)

```
#查看文件
cat hello

#写文件
echo cat > hello
```

![未找到图片4|](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/usergr6.png)

- 可以看到读是正常的，因为没有内容，所以没有打印出其他内容
- 写错误，可以看到并没有权限写内容

#### chmod命令

该命令可以用来修改文件的权限

我们从上面的文件权限可以知道，文件的权限由三部分组成， 每个部分都对应着三种文件权限，可读，可写，可执行该命令可以用来修改文件的权限

我们从上面的文件权限可以知道，文件的权限由三部分组成， 每个部分都对应着三种文件权限，可读，可写，可执行

`rwx` 在二进制的数值中可以看成

- r:100–4
- w:010–2
- x:001–1

因此，如果文件的权限是rwx,它的数值表达为7，如果是rw,数值表达为6

如果想要修改该文件的所有权限就可以用以下命令

```
#修改所有权限
sudo chmod xxx 文件
```

例如 xxx = 777 那么文件权限就变成了 `-rwxrwxrwx`

![未找到图片4|](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/usergr7.png)

例如 xxx = 666 那么文件权限就变成了 `-rw-rw-rw-`

![未找到图片4|](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/usergr9.png)

除了以上方法，chmod还有一个可以单独给用户，组，其他用户设置权限的方法

```
#单独增减权限
sudo chmod [ugoa][+-][rwx] 文件
```

[ugoa]

- u:使用者
- g:用户所在的组
- o:其他用户
- a:所有用户

[+-]

- +:增加权限
- -:移除权限

[rwx]

- r:读
- w:写
- x:执行

```
#给所有用户移除可执行的权限
sudo chmod a-x hello

#给其他用户减少可写的权限
sudo chmod o-w hello

#给root用户减少可写的权限
sudo chmod u-w hello

#给root用户增加可写的权限
sudo chmod u+w hello
```

![未找到图片4|](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/usergr8.png)

## linux文件目录

### 家目录

- 当我们使用普通登录用户（cat）登录LubanCat-RK系列板卡时会进入家目录 `/home/cat`
- 当我们使用root用户登录LubanCat-RK系列板卡时会进入 `/root` 目录,root用户家目录就是 `/root`
- cat用户的家目录的内容仅有Desktop的内容，该内容是桌面系统所用到的文件夹

![未找到图片02|](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/ld4.png)

Debian和Win10希望用户使用时个人的内容都存放在个人目录，主要是为了与系统核心文件区分开来， 因为他们通常不希望普通用户修改系统相关的内容，而且人个目录分开也便于系统升级。

不过按照大多数人使用Windows的习惯，通常会另外新建磁盘来专门存储不同的内容， 如D、E、F、G编号分别为软件盘、工作资料盘、游戏盘、视频盘等。 而当我们希望在Debian下尝试复制这种习惯时，发现它并没有列出众多的磁盘， 它所有的内容都位于根目录下。

### 根目录

根目录是Linux下所有文件和目录的起点，它的路径用斜杠符号“/”来表示。

我们可以使用以下命令查看根目录下的文件

```
#在板卡上的终端执行以下命令查看
ls /
```

![../../_images/ld1.png](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/ld1.png)

可以看到，上图中这些文件或文件夹都位于“/”目录下， 而它们的路径分别为“/bin、/boot、/dev、/opt、/root”等。

特别地，前面说明的家目录（个人目录）路径为“/home/用户名/”，见下图， 图中的例子目录是 **/home/cat** 。也就是说，在Debian系统下，普通用户的个人目录都在“/home”下， 并且按照用户名命名，如果系统下有多个用户A、B、C并且它们都有个人目录的话， 那么它们的个人目录路径默认就是“/home/A”，“/home/B”，“/home/C”。在这方面， 跟Windows系统是类似的，在Windows系统下，个人目录默认是“C:/Users/A”，“C:/Users/B”，“C:/Users/C”。

![../../_images/ld6.png](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/ld6.png)

对于Linux开发者来说，必须要了解根目录的内容，这也是大部分人觉得Linux的不友好之处。 如果我们把/home的个人目录排除掉，实质上Linux的根目录与Windows系统C:/Windows目录的功能类似， 都是系统核心的文件，只是对于Windows用户通常不需要了解系统文件目录罢了。 如果仅把Linux系统用于普通的桌面应用，实际上也不需要多么了解它的根目录内容。

但是当我们利用Linux系统进行开发或用于服务器时，一般需要给系统安装各种软件工具， 又或者需要对系统和工具进行配置，常常不可避免地要修改根目录下的文件内容。 如软件工具默认安装在/usr/bin目录，软件工具的配置文件可能位于/etc目录， 甚至系统的日常使用如插入U盘或光盘，又发现它们不会像Windows有独立的盘符可以访问， 而是默认挂载在/media或/mnt目录下。

### 根目录结构

![未找到图片08|](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/linuxd008.png)

所以如果一个计算机中如果有多个硬盘，也不会呈现出Windows下的C、D、E盘的结构， 强行复制Windows下习惯的话，可以在根目录下创建C、D、E目录， 然后把磁盘C、D、E挂载在/C、/D或/E目录下，即它们仍然从属于“/”根目录，不过在Linux下通常不会这么用。

目录树只是一个管理上的概念，它本身并不跟硬件挂钩的，例如这些文件之所以是存储在磁盘中， 是因为在安装系统时，已经把整个根目录“挂载”在了磁盘上。所谓挂载就是把存储器的分区与某个目录对应起来， 对该目录进行访问时，相应的操作会被映射到其挂载的存储器分区， 而这些存储器包括磁盘、光盘、U盘、NAND FLASH等。

不同的发行版对根目录的理解不同，但它们大都遵守文件层次标准 （FHS， Filesystem Hierarchy Standard），所以根目录下的各个子目录内容和功能大致如下表所示。

| 目录        | 目录放置的内容                                               |
| ----------- | ------------------------------------------------------------ |
| bin         | 存放系统命令的目录，如cat，cp，mkdir命令                     |
| boot        | 存放开机启动过程所需的内容，如开机管理程序grub2              |
| dev         | 所有设备文件的目录（如声卡、硬盘、光驱）                     |
| etc         | 系统的主要配置文件                                           |
| home        | 用户家目录数据的存放目录                                     |
| lib         | 存放sbin和bin目录下命令所需的库文件                          |
| lib32/lib64 | 存放二进制函数库，支持32位/64位                              |
| lost+found  | 在EXT3/4系统中，当系统意外崩溃或意外关机时，会产生一些碎片文件在这个目录下面，系统启动fcsk工具会检查这个目录，并修复已损坏的文件。 |
| media       | 用于挂载光盘，软盘和DVD等设备                                |
| mnt         | 同media作用一样，用于临时挂载存储设备                        |
| opt         | 第三方软件安装存放目录。                                     |
| proc        | 进程及内核信息存放目录，不占用硬盘空间。                     |
| root        | root用户的家目录                                             |
| run         | 是一个临时文件系统，存储系统启动以来的信息。当系统重启时，这个目录下的文件应该被删掉或清除。 |
| sbin        | root用户使用的命令存放目录                                   |
| srv         | 一些网络服务所需要的数据文件                                 |
| sys         | 同proc目录，用于记录CPU与系统硬件的相关信息                  |
| tmp         | 程序运行时产生的临时文件存放目录                             |
| usr         | 系统存放程序的目录，类似于在windows下的文件夹programefiles   |
| var         | 存放内容常变动的文件目录，如系统日志文件                     |

下面我们对根目录下的内容进行详细说明，在阅读这些说明时，请亲自打开对应的目录查看，以建立初步印象。

#### /bin目录

```
 /bin目录
```

/bin目录是/binary的缩写，它包含众多普通用户可用的命令。而命令的本质就是可执行程序， 即二进制bin文件。熟悉Linux命令后，回头再来本目录看看，会发现ls、cp、cat等命令， 都可以在此处找到，如下图。

![image-20250406145337610](https://gitee.com/lanniny/image/raw/master/img/image-20250406145337610.png)

![未找到图片12|](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/ld7.png)

#### /sbin目录

/sbin目录是/system bin的缩写，它的功能类似/bin ，不过它存储的一般是系统程序， 一般需要使用管理员权限才能使用。如显示系统已加载的模块命令lsmod、对存储器分区进行格式化的mkfs等。

#### /etc

/etc目录是/etcetera的缩写，据说原始的Unix设计是在该目录存放些零碎的内容， 但现在该目录现在已发展成存放系统的各种配置文件，非常重要。如用户信息文件/etc/passwd， 系统初始化文件/etc/rc等，系统依据这些配置运行。在给系统安装某些软件或服务后， 常常需要修改/etc目录下的文件进行配置。

#### /root

/root是超级用户的目录，在Ubuntu下默认为空。

#### /home目录

/home即前面介绍的家目录。

####  /lib目录

/lib目录是/library的缩写，根文件系统上的程序所需的共享库，存放了根文件系统程序运行所需的共享文件。 如C语言标准库，这些文件包含了可被许多程序共享的代码，以避免每个程序都包含有相同的子程序的副本， 故可以使得可执行文件变得更小，节省空间。如代码A和代码B都使用到C语言标准库的printf和malloc函数， 那么它们就可以共用文件系统上的C库内容， 代码A和代码B自身就不需要把C库的这部分内容添加到自己发布的程序包中了。 关于这部分在GCC章节的静态/动态编译将会有讲解。

#### /dev目录

/dev目录存放了设备文件，即设备驱动程序，用户通过这些文件访问外部设备。 比如，用户可以通过访问/dev/mouse来访问鼠标的输入，就像访问其他文件一样。

#### /proc目录

/proc目录通常包含了内核导出到用户空间的内核信息，通过访问该目录下的文件可以查看这些信息。

#### /sys目录

与/proc目录类似，/sys目录用于把内核的设备驱动导出到用户空间，可通过访问sys目录及其下的文件， 来查看甚至控制内核的一些驱动设备。

#### /tmp目录

/tmp目录存放程序在运行时产生的信息和数据。但在引导启动后， 运行的程序最好使用/var/tmp来代替/tmp，因为前者可能拥有一个更大的磁盘空间。

#### /boot目录

/boot目录存放引导加载器(bootstrap loader)使用的文件，如lilo，核心映像也经常放在这里， 而不是放在根目录中。但是如果有许多核心映像，这个目录就可能变得很大，这时使用单独的 文件系统会更好一些。

#### /mnt目录

/mnt目录是系统管理员临时挂载(mount)文件系统的安装点。/mnt下面可以分为许多子目录， 例如/mnt/dosa可能是使用 msdos文件系统的软驱， 而/mnt/exta可能是使用ext2文件系统的软驱，/mnt/cdrom光 驱等等。

在Linux 系统中，挂载（mount）是将存储设备（如硬盘分区、光盘、USB 设备、网络共享等）连接到
系统的文件系统中的过程。挂载后，用户可以通过文件路径访问存储设备上的数据，所有设备的文件最终都被
组织到同一个目录树中。
挂载是一个非常重要的功能，使用非常频繁。它指将一个设备(通常是存储设备，可以挂载光盘、硬盘、磁
带、光盘镜像文件等）挂接到一个已存在的目录上，那么，你访问这个目录就是访问这个设备（这个目录可以
不为空，但挂载后这个目录下以前的内容将不可用）。
需要理解的是，Linux操作系统将所有的设备都看作文件，它将整个计算机的资源都整合成一个大的文件目
录。我们要访问存储设备中的文件，必须将文件所在的分区（挂载的硬盘）挂载到一个已存在的目录上，然后
通过访问这个目录来访问存储设备。
挂载需要有挂载源 (设备）和挂载点 (目录)

[【Linux系统】Linux系统管理：挂载（mount）_linux 挂载-CSDN博客](https://blog.csdn.net/qq_39725309/article/details/144401222)

#### /media目录

/media目录通常是一些自动挂载的设备目录，如光盘和U盘，部分系统会自动挂载到这个目录下， 然后通过自动挂载的目录可以访问对应的设备。

#### /usr目录

曾经的 /usr 还是用户的家目录，存放着各种用户文件 —— 现在已经被 /home 取代了（例如 /usr/someone 已经改为 /home/someone）。 现代的 /usr 只专门存放各种程序和数据，用户目录已经转移。虽然 /usr 名称未改， 不过其含义已经从“用户目录”变成了“unixsystem resource”(Unix 系统资源)。值得注意的是， 在一些 unix 系统上，仍然把 /usr/someone 当做用户家目录，如 Minix。

- /usr/bin : 所有可执行文件，如 gcc，firefox 等（指不包含在 /sbin 和 /bin 内的）；
- /usr/include : 各种头文件，编译文件等时需要使用；
- /usr/include/’package-name’ : 程序特定的头文件；
- /usr/lib : 所以可执行文件所需要的库文件；
- /usr/scr：源代码，Linux内核的源代码就放在该目录下

## 文本编辑器

### Vi/Vim编辑器

大部分Linux系统中都会自带Vi编辑器已方便用户在终端上编辑文件， 而Vim是Vi的升级版本，它在Vi的基础上进行了改进和增加了很多特性，是一个功能更强大、高度可定制的文本编辑器。 比如支持代码折叠、插件、多国语言支持、垂直分割视窗、拼字检查、上下文相关补完，标签页编辑等功能。 热爱Vim编辑器的用户，能把它玩出花来，甚至直接把它打造成IDE。

在对Linux服务器进行运维或控制嵌入式开发板的时候，绝大部分情况下我们只能使用终端， 而在终端编辑文件时使用Vi/Vim编辑器几乎是最好的选择， 所以即使它上手不易，但我们也绝不能逃避学习。对新手来说， 要求能熟练使用Vi/Vim编辑器对文件进行基本的读写修改。

#### Vim使用演示

##### 安装Vim

在Ubuntu下，可使用apt安装Vim编辑器，执行如下命令进行安装：

```
sudo apt install vim
```

##### 打开Vi/Vim

安装后使用vi或vim命令都可以打开，它们的基础使用方法是一样的：

```
vi       #若系统安装了vim，该命令会自动打开vim软件
vim      #打开vim软件
```

也可以使用如下命令创建或打开文件：

```
vi 文件名   #若文件存在则打开，文件不存在则创建
vim 文件名
```

##### 退出Vim

由于Vim是在终端下使用，没有图形界面的，所以对它的所有控制都只能通过命令来实现，包括退出。 对于新手来说如何退出Vim都是个问题。

最简单粗暴的Vim退出方式是使用“Ctrl”+“z”直接强制退出。

此处我们通过Vim的命令行模式退出Vim的步骤来体验它的“一般模式”和“命令行模式”。

打开Vim后，请按如下步骤进行操作，注意若开启了输入法，要先把输入法设置成英文：

1. 按下退出键“Esc”，Vim会进入到“一般模式”。
2. 输入英文冒号“:”，Vim会进入到“命令行模式”。
3. 输入强制退出命令“q!”，即字母“q”及英文叹号“!”。
4. 按回车执行命令，会退出Vim，返回到终端。

##### 输入内容

初次使用Vim时，想要在编辑器输入内容也并非易事， Vim打开后默认是在“一般模式”的， 键盘的输入都会被当成一般命令而不是文本的内容，即在该模式下的所有输入就如同在其它常用编辑器中按了快捷键。 运气好按了进入“插入模式”的快捷键，后续的输入才会被当成文本内容。

可通过以下步骤进入到“插入模式”输入内容并保存文件：

1. 按下退出键“Esc”进入“一般模式”。
2. 输入一般命令“i”，即直接按字母“i”，进入“插入模式”，如下图所示。
3. 随意输入一些内容。
4. 按下退出键“Esc”再次进入“一般模式”。
5. 输入英文冒号“:”，Vim会进入到“命令行”模式。
6. 输入保存退出命令“wq”。
7. 按回车执行命令，会退出Vim，返回到终端。

#### Vim的三种模式

经过以上的使用演示，我们体验到了Vim编辑器的三种工作模式：

- 一般模式（normal mode）：一般模式用来浏览文本，查找内容，但是不可以编辑，在该模式下的键盘输入会被当成快捷键， 如复制粘贴等。打开Vim时，默认是工作在一般模式。
- 插入模式（insert mode）：插入模式下具有普通编辑器的功能，该模式下的键盘输入会被当成文本内容。
- 命令行模式（command-line mode）：命令行模式支持保存、退出、替换等命令，以及Vim的高级功能。

我们在使用Vim时，常常会在这三种模式之间进行切换，切换方式可以参考下图。

![未找到图片18|](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/editor018.png)

上图的意义就是：

- 在任意模式下，我们可以通过按键“Esc”进入到一般模式。
- 在一般模式下，通过按键“a” “i” “o” “O” “r” “R”等可进入到插入模式。
- 在一般模式下，通过按键“:”可进入到命令行模式。

####  插入模式

Vim提供多个快捷键来从一般模式进入插入模式，见下表。进入插入模式之后，就可以正常地编辑文本了， 使用方向键来移动光标，回车键进行换行，操作方式与Windows记事本没有什么区别。

表 进入/退出插入模式的快捷键

| 快捷键 | 功能描述                                            |
| ------ | --------------------------------------------------- |
| i      | 在当前光标所在位置插入文本                          |
| a      | 在当前光标所在位置的下一个字符插入文本              |
| o      | 在光标所在位置后插入新行                            |
| r      | 替换当前光标所在位置的字符                          |
| R      | 可以替换当前光标所在位置之后的字符，按下“Esc”则退出 |
| ESC    | 退出插入模式                                        |

#### 一般模式

在任意模式下按按键“Esc”可进入到一般模式。下表列出了一般模式下常用的快捷键。 在一般模式下，可以进行复制，粘贴，删除，查找替换某个关键字等。

表 一般模式快捷键

| 快捷键                 | 功能描述             |                                                              |
| ---------------------- | -------------------- | ------------------------------------------------------------ |
| 光标移动               | k / ↑                | 光标向上移动                                                 |
|                        | j / ↓                | 光标向下移动                                                 |
|                        | h / ←                | 光标向左移动                                                 |
|                        | l / →                | 光标向右移动                                                 |
|                        | PageUp               | 向上翻页                                                     |
|                        | PageDown             | 向下翻页                                                     |
|                        | nG                   | 跳转到第n行                                                  |
| 文本查找与替换         | /word                | 在文件中搜索关键字word                                       |
|                        | n                    | 查找下一个关键字                                             |
|                        | N                    | 查找上一个关键字                                             |
|                        | :1,$s/word1/word2/gc | 将文本中的所有关键字word1用word2进行替换，需要用户进行确认。（使用:1,$s/word1/word2/g则直接全部替换）。这实际是运行在命令模式。 |
| 撤销重做               | u                    | 撤销上一步的操作，等价于Windows的Ctrl+Z                      |
|                        | Ctrl+r               | 重做上一步的操作。                                           |
| 删除、剪切、复制、粘贴 | d                    | 删除光标所选的内容                                           |
|                        | dd                   | 删除当前行                                                   |
|                        | ndd                  | 删除光标后n行                                                |
|                        | x                    | 剪切光标选中的字符                                           |
|                        | y                    | 复制光标所选的内容                                           |
|                        | yy                   | 复制当前行                                                   |
|                        | nyy                  | 复制当前行后n行                                              |
|                        | p                    | 将复制的数据粘贴在当前行的下一行                             |
|                        | P                    | 将复制的数据粘贴在当前行的上一行                             |
| 区块操作               | v                    | 选择多个字符                                                 |
|                        | V                    | 可以选择多行                                                 |
|                        | ctrl+v               | 可以选择多列                                                 |

#### 命令行模式

在一般命令模式下，按下键盘的冒号键“:”，就可以进入命令行模式，继续输入要执行的命令按回车即可执行。

表 命令行模式快捷键

| 快捷键       | 功能描述                                           |
| ------------ | -------------------------------------------------- |
| w            | 保存文档                                           |
| w <filename> | 另存为以<filename>为文件名的文档                   |
| r <filename> | 读取文件名为filename的文档                         |
| q            | 直接退出软件，前提是文档未做任何修改               |
| q!           | 不保存修改，直接退出软件                           |
| wq           | 保存文档，并退出软件。                             |
| set nu       | 在行首加入行号                                     |
| set nonu     | 不显示行号                                         |
| set hlsearch | 搜索结果高亮显示                                   |
| ! command    | 回到终端窗口，执行command命令，按回车键可切回vim。 |

#### 用Vi/Vim软件编写简单的sh脚本

到此为止，Vim的基本操作就介绍完了，最后我们尝试用Vim编写一个输出hello world的脚本，熟悉Vim的操作。

在终端中执行行下列命令：

```
vim hello_world.sh
```

然后进入插入模式（在一般模式下按“i”键），输入下列代码后， 保存文件并退出（退出插入模式，进入命令行模式后，输入wq并回车），注意以下内容全为英文符号。

```
echo "helloworld,this is a script test!"
```

此脚本文件中的echo命令的作用是将其后面的文本内容直接输出到终端上。

Vim退出后回到终端，通过source命令运行刚刚编写的脚本文件：

```
#给予运行权限
sudo chmod u+x hello_world.sh
```

可以看到终端会输出“helloworld,this is a script test!”字样。

## Shell脚本文件详细解释

Shell脚本文件（通常以`.sh`为扩展名）是包含一系列Shell命令的文本文件，用于在Unix/Linux系统环境中自动执行任务。下面我将详细解释其各个方面：

### 基本概念

1. **定义**：Shell脚本是使用Shell命令语言编写的程序，由Shell解释器（如Bash、Zsh等）逐行执行。
2. **用途**：自动化重复任务、系统管理、程序安装、文件处理等。
3. **扩展名**：虽然`.sh`是常见扩展名，但并非必需（Linux系统不依赖扩展名判断文件类型）。

### 脚本组成要素

1. **Shebang（#!）**：首行指定解释器，例如：
   
   ```bash
   #!/bin/bash
   ```
   或
   ```bash
   #!/usr/bin/env bash
   ```
   
2. **注释**：以`#`开头的行是注释，不会被执行。

3. **命令**：与在终端直接输入的命令相同。

4. **变量**：
   
   ```bash
   name="value"  # 定义变量
   echo $name    # 使用变量
   ```
   
5. **控制结构**：如条件判断、循环等。

### 示例脚本分析

```bash
#!/bin/bash
# 这是一个简单的Shell脚本示例

# 定义变量
GREETING="Hello, World!"

# 打印变量
echo $GREETING

# 条件判断
if [ -f "/etc/passwd" ]; then
    echo "密码文件存在"
else
    echo "密码文件不存在"
fi

# 循环示例
for i in {1..5}; do
    echo "计数: $i"
done
```

### Shell脚本的特点

1. **解释性**：无需编译，直接由Shell解释执行
2. **灵活性**：可以调用系统命令、其他程序和脚本
3. **轻量级**：适合快速开发小型自动化任务
4. **可移植性**：遵循POSIX标准的脚本可在不同Unix-like系统运行

### 创建和执行脚本的步骤

1. 创建文件：`vim script.sh`
2. 添加可执行权限：`chmod +x script.sh`
3. 执行脚本：
   - `./script.sh`（需要可执行权限）
   - `bash script.sh`（不需要可执行权限）
   - `source script.sh`（在当前Shell环境中执行）

Shell脚本是Linux/Unix系统管理员和开发人员的强大工具，通过组合简单的命令可以实现复杂的功能自动化。

## **使用LubanCat开发C程序**

### 本章代码及文章获取

本项目通过Git开源，用户可以在GitHub和Gitee下载本项目相关源码：

**代码** ：

- GitHub仓库地址：https://github.com/LubanCat/lubancat_rk_code_storage.git
- Gitee 仓库地址：https://gitee.com/LubanCat/lubancat_rk_code_storage.git

[1. 本章代码及文章获取 — [野火\]Linux基础与应用开发实战指南——基于LubanCat-RK系列板卡 文档](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/linux_app/git_code/git_code.html)

### 程序 编译

本章以Linux下使用GCC编译Hello World程序来讲解Linux C编程的相关流程和概念。 我们可以在电脑上的linux系统以及LubanCat-RK板卡上编译C语言程序

在Windows下开发C程序代码可以用Visual Studio，开发MCU的程序可以使用Keil、IAR等IDE集成开发环境；而在Linux下也有类似的IDE，如eclipse、Clion等。在这些环境下开发通常我们按照它们预定的步骤建立工程模板，再编写具体的代码，直接点击对应的编译、运行按钮即可完成操作。

在开发大型应用程序特别是调试的时候，使用IDE是非常好的选择， IDE的一个特点是它把各种常用操作封装成图形界面供用户使用，但如同学习Shell命令行的原因一样，在图形界面之下还潜藏着海量的功能，在Linux下的日常开发中常常直接使用命令行来操作，编译时配合其它命令行工具的时候简单快捷，而且非常直观，有利于了解编译的原理。

本章通过解构hello world程序在Linux下的编译运行过程， 掌握GCC、readelf、ldd工具的基本使用，便于理解开发流程以及后期建立编译工具链是要做什么事情。 了解各编译步骤及其生成的文件，这对后期编写Makefile及使用其它工具大有好处。 了解程序的链接过程有利于明白为什么某些程序需要 依赖特定的文件，从而方便专门定制Linux文件系统。

### GCC编译工具链

GCC编译工具链（toolchain）是指以GCC编译器为核心的一整套工具，用于把源代码转化成可执行应用程序。它主要包含以下三部分内容：

- gcc-core：即GCC编译器，用于完成预处理和编译过程，例如把C代码转换成汇编代码。
- Binutils ：除GCC编译器外的一系列小工具包括了链接器ld，汇编器as、目标文件格式查看器readelf等。
- glibc：包含了主要的 C语言标准函数库，C语言中常常使用的打印函数printf、malloc函数就在glibc 库中。

在很多场合下会直接用GCC编译器来指代整套GCC编译工具链。

####  GCC编译器

GCC（GNU Compiler Collection）是由 GNU 开发的编程语言编译器。 GCC最初代表“GNU C Compiler”，当时只支持C语言。 后来又扩展能够支持更多编程语言，包括 C++、Fortran 和 Java 等。 因此，GCC也被重新定义为“GNU Compiler Collection”，成为历史上最优秀的编译器， 其执行效率与一般的编译器相比平均效率要高 20%~30%。

LubanCat-RK系列板卡预装了gcc编译器，如果在你的系统中没有gcc，使用下列方法联网安装

```
sudo apt install gcc
```

查看gcc的版本以及所在的位置

```
#在板卡上执行如下命令
gcc -v          #查看gcc编译器版本
which gcc       #查看gcc的安装路径
```

### Binutils工具集

Binutils（bin utility），是GNU二进制工具集，通常跟GCC编译器一起打包安装到系统，它的官方说明网站地址为： https://www.gnu.org/software/binutils/ 。

在进行程序开发的时候通常不会直接调用这些工具，而是在使用GCC编译指令的时候由GCC编译器间接调用。下面是其中一些常用的工具：

- as：汇编器，把汇编语言代码转换为机器码（目标文件）。
- ld：链接器，把编译生成的多个目标文件组织成最终的可执行程序文件。
- readelf：可用于查看目标文件或可执行程序文件的信息。
- nm ： 可用于查看目标文件中出现的符号。
- objcopy： 可用于目标文件格式转换，如.bin 转换成 .elf 、.elf 转换成 .bin等。
- objdump：可用于查看目标文件的信息，最主要的作用是反汇编。
- size：可用于查看目标文件不同部分的尺寸和总尺寸，例如代码段大小、数据段大小、使用的静态内存、总大小等。

系统默认的Binutils工具集位于/usr/bin目录下，可使用如下命令查看系统中存在的Binutils工具集：

```
#在Ubantu上执行如下命令
ls /usr/bin/ | grep linux-gnu-
```

### glibc库

glibc库是GNU组织为GNU系统以及Linux系统编写的C语言标准库，因为绝大部分C程序都依赖该函数库，该文件甚至会直接影响到系统的正常运行，例如常用的文件操作函数read、write、open，打印函数printf、动态内存申请函数malloc等。

在Ubuntu系统下，libc.so.6是glibc的库文件，可直接执行该库文件查看版本，在主机上执行如下命令：

```
#在Ubantu上执行如下命令
#以下是Ubuntu 64位机的glibc库文件路径，可直接执行
/lib/aarch64-linux-gnu/libc.so.6
```

图中表示本系统中使用的glibc是2.31版本，是由GCC 9.4.0版本的编译器编译出来的。

学习C语言的时候，可能有同学特别好奇printf、malloc之类的函数是如何实现的， 但是在Windows下的C库是不开源的，无法查看，而在Linux下， 则可以直接研究glibc的源代码，甚至加入开发社区贡献自己的代码，glibc的官网地址为： https://www.gnu.org/software/libc/ ，可在该网站中下载源代码来学习。

为了更直观地感受GCC编译工具，请跟着以下的步骤来打开新世界的大门吧。

### GCC编译过程

#### 基本语法

GCC使用的命令语法如下：

gcc [选项] 输入的文件名

常用选项：

- -o：小写字母“o”，指定生成的可执行文件的名字，不指定的话生成的可执行文件名为a.out。
- -E：只进行预处理，既不编译，也不汇编。
- -S：只编译，不汇编。
- -c：编译并汇编，但不进行链接。
- -g：生成的可执行文件带调试信息，方便使用gdb进行调试。
- -Ox：大写字母“O”加数字，设置程序的优化等级，如“-O0”“-O1” “-O2” “-O3”， 数字越大代码的优化等级越高，编译出来的程序一般会越小，但有可能会导致程序不正常运行。

##### 编译过程

若不了解程序的编译过程，那么GCC的编译选项会让人一头雾水。下面以X86_64平台下Ubuntu的编译过程为例进行初步讲解， ARM平台下Debian的编译过程也是类似的，不再进行分析。

GCC编译选项除了-g和-Ox选项，其它选项实际上都是编译的分步骤，即只进行某些编译过程。

```
#直接编译成可执行文件
gcc hello.c -o hello

#以上命令等价于执行以下全部操作
#预处理，可理解为把头文件的代码汇总成C代码，把*.c转换得到*.i文件
gcc -E hello.c -o hello.i

#编译，可理解为把C代码转换为汇编代码，把*.i转换得到*.s文件
gcc -S hello.i -o hello.s

#汇编，可理解为把汇编代码转换为机器码，把*.s转换得到*.o，即目标文件
gcc -c hello.s -o hello.o

#链接，把不同文件之间的调用关系链接起来，把一个或多个*.o转换成最终的可执行文件
gcc hello.o -o hello
```

GCC 编译工具链在编译一个C源文件时需要经过以下 4 步：

1. 预处理，在预处理过程中，对源代码文件中的文件包含(include)、 预编译语句(如宏定义define等)进行展开，生成.i文件。 可理解为把头文件的代码、宏之类的内容转换成更纯粹的C代码，不过生成的文件以.i为后缀。
2. 编译，把预处理后的.i文件通过编译成为汇编语言，生成.s文件，即把代码从C语言转换成汇编语言，这是GCC编译器完成的工作。
3. 汇编，将汇编语言文件经过汇编，生成目标文件.o文件，每一个源文件都对应一个目标文件。即把汇编语言的代码转换成机器码，这是as汇编器完成的工作。
4. 链接，最后将每个源文件对应的.o文件链接起来，就生成一个可执行程序文件，这是链接器ld完成的工作。

![gcc编译过程](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/gcchel006.jpg)

#### 预处理阶段

使用GCC的参数“-E”，可以让编译器生成.i文件，参数“-o”，可以指定输出文件的名字。

具体执行命令如下：

```
#预处理，可理解为把头文件的代码汇总成C代码，把*.c转换得到*.i文件
gcc -E hello.c -o hello.i
```

直接用编辑器打开生成的hello.i，可以看到如下的内容

```
# 1 "hello.c"
# 1 "<built-in>"
# 1 "<command-line>"
# 31 "<command-line>"
# 1 "/usr/include/stdc-predef.h" 1 3 4
# 32 "<command-line>" 2
# 1 "hello.c"
# 1 "/usr/include/stdio.h" 1 3 4
# 27 "/usr/include/stdio.h" 3 4
# 1 "/usr/include/x86_64-linux-gnu/bits/libc-header-start.h" 1 3 4
# 33 "/usr/include/x86_64-linux-gnu/bits/libc-header-start.h" 3 4
# 1 "/usr/include/features.h" 1 3 4
# 424 "/usr/include/features.h" 3 4
# 1 "/usr/include/x86_64-linux-gnu/sys/cdefs.h" 1 3 4
# 427 "/usr/include/x86_64-linux-gnu/sys/cdefs.h" 3 4
# 1 "/usr/include/x86_64-linux-gnu/bits/wordsize.h" 1 3 4
# 428 "/usr/include/x86_64-linux-gnu/sys/cdefs.h" 2 3 4
# 1 "/usr/include/x86_64-linux-gnu/bits/long-double.h" 1 3 4
# 429 "/usr/include/x86_64-linux-gnu/sys/cdefs.h" 2 3 4
# 425 "/usr/include/features.h" 2 3 4
# 448 "/usr/include/features.h" 3 4
# 1 "/usr/include/x86_64-linux-gnu/gnu/stubs.h" 1 3 4
# 10 "/usr/include/x86_64-linux-gnu/gnu/stubs.h" 3 4
# 1 "/usr/include/x86_64-linux-gnu/gnu/stubs-64.h" 1 3 4
# 11 "/usr/include/x86_64-linux-gnu/gnu/stubs.h" 2 3 4
# 449 "/usr/include/features.h" 2 3 4
# 34 "/usr/include/x86_64-linux-gnu/bits/libc-header-start.h" 2 3 4
# 28 "/usr/include/stdio.h" 2 3 4
# 1 "/usr/lib/gcc/x86_64-linux-gnu/7/include/stddef.h" 1 3 4
# 216 "/usr/lib/gcc/x86_64-linux-gnu/7/include/stddef.h" 3 4
# 216 "/usr/lib/gcc/x86_64-linux-gnu/7/include/stddef.h" 3 4
typedef long unsigned int size_t;
# 34 "/usr/include/stdio.h" 2 3 4
# 1 "/usr/include/x86_64-linux-gnu/bits/types.h" 1 3 4
# 27 "/usr/include/x86_64-linux-gnu/bits/types.h" 3 4
# 1 "/usr/include/x86_64-linux-gnu/bits/wordsize.h" 1 3 4
# 28 "/usr/include/x86_64-linux-gnu/bits/types.h" 2 3 4
typedef unsigned char __u_char;
typedef unsigned short int __u_short;

...中间省略部分内容...

int main(void)
{
printf("hello, world! This is a C program.\n");
for(int i = 0; i < 10; i++)
{
printf("output i = %d\n", i );
}
return 0;
}
```

文件中以“#”开头的是注释，可看到有非常多的类型定义、函数声明被加入到文件中， 这些就是预处理阶段完成的工作，相当于它把原C代码中包含的头文件中引用的内容汇总到一处。 如果原C代码有宏定义，还可以更直观地看到它把宏定义展开成具体的内容（如宏定义代表的数字）。

#### 编译阶段

GCC可以使用-S选项，让编译程序生成汇编语言的代码文件（.s后缀）。 在这个过程，GCC会检查各个源文件的语法，即使我们调用了一个没有定义的函数，也不会报错。

具体命令如下，生成的hello.s文件可直接使用编辑器打开。

```
#编译，可理解为把C代码转换为汇编代码，把*.i转换得到*.s文件
gcc -S hello.i -o hello.s

#也可以直接以C文件作为输入进行编译，与上面的命令是等价的
gcc -S hello.c -o hello.s
```

编译生成的hello.s文件内容如下：

```
      .arch armv8-a
        .file        "hello.c"
        .text
        .section     .rodata
        .align       3
.LC0:
     .string "hello, world! This is a C program."
     .align  3
.LC1:
     .string "output i=%d\n"
     .text
     .align  2
     .global main
     .type   main, %function
main:
.LFB0:
     .cfi_startproc
     stp     x29, x30, [sp, -32]!
     .cfi_def_cfa_offset 32
     .cfi_offset 29, -32
     .cfi_offset 30, -24
     mov     x29, sp
     adrp    x0, .LC0
     add     x0, x0, :lo12:.LC0
     bl      puts
     str     wzr, [sp, 28]
     b       .L2
.L3:
     ldr     w1, [sp, 28]
     adrp    x0, .LC1
     add     x0, x0, :lo12:.LC1
     bl      printf
     ldr     w0, [sp, 28]
     add     w0, w0, 1
     str     w0, [sp, 28]
.L2:
     ldr     w0, [sp, 28]
     cmp     w0, 9
     ble     .L3
     mov     w0, 0
     ldp     x29, x30, [sp], 32
     .cfi_restore 30
     .cfi_restore 29
     .cfi_def_cfa_offset 0
     ret
     .cfi_endproc
.LFE0:
     .size   main, .-main
     .ident  "GCC: (Ubuntu 9.4.0-1ubuntu1~20.04.1) 9.4.0"
     .section        .note.GNU-stack,"",@progbits
```

#### 汇编阶段

GCC的参数“c”表示只编译(compile)源文件但不链接，会将源程序编译成目标文件（.o后缀）。计算机只认识0或者1，不懂得C语言，也不懂得汇编语言，经过编译汇编之后，生成的目标文件包含着机器代码，这部分代码就可以直接被计算机执行。一般情况下，可以直接使用参数“c”，跳过上述的两个过程，具体命令 如下：

```
#汇编，可理解为把汇编代码转换为机器码，把*.s转换得到*.o，即目标文件
gcc –c hello.s –o hello.o

#也可以直接以C文件作为输入进行汇编，与上面的命令是等价的
gcc –c hello.c –o hello.o
```

*.o是为了让计算机阅读的，所以不像前面生成的*.i和*.s文件直接使用字符串来记录， 如果直接使用编辑器打开，只会看到乱码，如下图。

Linux下生成的*.o目标文件、*.so动态库文件以及下一小节链接阶段生成最终的可执行文件都是elf格式的， 可以使用“readelf”工具来查看它们的内容。

请亲自尝试执行如下命令：

```
#在hello.o所在的目录执行如下命令
readelf -a hello.o
```

从readelf的工具输出的信息，可以了解到目标文件包含ELF头、程序头、节等内容， 对于*.o目标文件或*.so库文件，编译器在链接阶段利用这些信息把多个文件组织起来， 对于可执行文件，系统在运行时根据这些信息加载程序运行。

链接分为两种：

- 动态链接，GCC编译时的默认选项。动态是指在应用程序运行时才去加载外部的代码库， 例如printf函数的C标准代码库*.so文件存储在Linux系统的某个位置， hello程序执行时调用库文件*.so中的内容，不同的程序可以共用代码库。 所以动态链接生成的程序比较小，占用较少的内存。
- 静态链接，链接时使用选项“–static”，它在编译阶段就会把所有用到的库打包到自己的可执行程序中。 所以静态链接的优点是具有较好的兼容性，不依赖外部环境，但是生成的程序比较大。

请尝试执行如下命令体验静态链接与动态链接的区别：

```
#在hello.o所在的目录执行如下命令
#动态链接，生成名为hello的可执行文件

gcc hello.o –o hello

#也可以直接使用C文件一步生成，与上面的命令等价
gcc hello.c -o hello

#静态链接，使用--static参数，生成名为hello_static的可执行文件
gcc hello.o –o hello_static --static

#也可以直接使用C文件一步生成，与上面的命令等价
gcc hello.c -o hello_static --static
```

在Ubuntu下，可以使用ldd工具查看动态文件的库依赖，尝试执行如下命令：

```
#在hello所在的目录执行如下命令
ldd hello
ldd hello_static
```

可以看到，动态链接生成的hello程序依赖于库文件linux-vdso.so.1、libc.so.6 以及ld-linux-aarch64.so.1，其中的libc.so.6就是我们常说的C标准代码库， 我们的程序中调用了它的printf库函数。

### HelloWorld进阶版-1

```
#C语言端
int main(int xxx , char **xxxx)

#命令端执行
./hello aaa bbb ccc
```

在main函数里，也是具有传参的，传的参数全部都会保存下来

- **int xxx** :保存参数的个数,上例中xxx = 4
- - `char **xxxx`：保存传入的参数的指向字符串数组的指针，
  - argv[0]=”./hello”
  - argv[1]=”aaa”
  - argv[2]=”bbb”
  - argv[3]=”ccc”

###  HelloWorld进阶版-2

增加选项配置，像我们平常用的ls命令， 我们可以在后面加入不同的选项就可以实现不一样的功能

使用编辑器新建一个名为hello_opt.c的文件，输入如下面的示例代码并保存至hello_opt.c目录下。

```
#include <stdio.h>
#include <getopt.h>
#include <stdlib.h>
#include <string.h>
//打印帮助信息
void usage(const char *argv_0)
{
	printf("\nUsage %s: [-option] \n", argv_0);
	printf("[-a] hello!\n");
	printf("[-b] i am lubancat\n");
	printf("[-c<str>] str\n");;
	printf("[-d<num>] printf num of '*' (num<100)\n");
	printf("[-h] get help\n");
	exit(1);
}


//打印n个*号
void d_option(char *num_str)
{
	int num,i;
	int ge,shi;
	shi = (char)num_str[0] - 48 ;
	ge = (char)num_str[1] - 48 ;
	num = shi*10+ge;
	for(i = 0 ;i <num;i++ )
		printf("*");
	printf("*\n");
}


int main(int argc,char **argv)
{
    int i;
	int opt;
	//轮询获取选项
	while((opt = getopt(argc, argv, "c:d:abh")) != -1) {	//字母后面带冒号的需要有参数的
		switch (opt) {
		case 'a':
			printf("hello!\n");
			break;

		case 'b':
			printf("i am lubancat\n");
			break;

		case 'c':
			if(optarg)
				if(optarg[0] == '-')
					usage(argv[0]);
				else
					printf("%s\n",optarg);
			else
				usage(argv[0]);
			break;

		case 'd':
			if(optarg)					//后面没有参数
				if(optarg[0] == '-')	//后面不能跟'-'
					usage(argv[0]);
				else
					if(strlen(optarg) < 3)		//不超过100
						d_option(optarg);
					else
						usage(argv[0]);
			else
				usage(argv[0]);
			break;
			
		default:
			usage(argv[0]);
			break;
		}
	}

    return 0;
}
```

该程序主要依赖<getopt.h>的库，getopt函数

## Linux系统下的程序

前面的章节主要是借助它来给大家介绍GCC编译工具链，并没有涉及太多Hello World程序的核心。 这里可能你会疑惑:Hello World程序有啥核心？但是如果你对Hello World程序掉以轻心，那你就错了。

如此简单的一个程序，却带领了无数的人进入了编程的世界。只不过越简单的事物背后往往蕴含着复杂的机制。 如果我们深入思考一个简单的“Hello World程序”，就会发现很多问题看似简单， 但是实质上我们并没有一个非常清晰的思路，准确来说，应该大部分人脑海中都有一些模糊的印象， 但是真正深入到细节中去的时候，可能又模糊不清了。

尤其是单片机转过来学习Linux开发的学员，因为对单片机下的“Hello World程序”有了非常底层的认识， 所以在学习Linux系统开发的时候，经常不自觉地套用单片机下的“Hello World程序”的知识，来理解Linux 系统的“Hello World程序”，却不知两个程序之间的运行机制已经截然不同。

**“Hello World程序”是一个典型的案例，我们搞懂它在Linux系统下的运行机制，对我们以后开发其他程序， 有非常好的借鉴意义。尤其是当你的程序编译链接出错的时候，可以清晰地判断问题出现在哪个环节。 而不用再一脸懵逼地复制各种报错的信息，到谷歌百度中苦苦寻找解决方法。**

下面以“裸机下的Hello World”为比较对象，给大家扒一扒“Linux系统下的Hello World”。 **在接下来的分析内容里面，大家重点把握整个执行流程。在没有对Linux系统有深入研究之前， 千万不要陷进去其中的大部分细节。在学习初期，掌握宏观思想已经很不错了， 足以指导我们以后进一步学习其他内容**。

### 裸机下的Hello World

在单片机中，实现Hello World程序的步骤并不复杂，下面的这张图片基本上涵括了全部的开发过程，非常清晰:

![未找到图片](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/helloworld1.png)

- 第一步；进行源代码的编写，其中关键的点在于printf函数的实现，它需要依赖单片机的串口驱动程序。
- 第二步: 借助一些集成开发环境进行程序的编译。一键编译，无需学习编译链接相关知识。
- 第三步: 借助烧录工具烧录到具体芯片上。一键烧录，无需学习芯片的flash和各种各样启动方式。
- 第四步: 上电启动板卡，串口输出“Hello World”字符串。

### Linux系统下的Hello World

上面谈到了裸机开发Hello World，其实它也涉及到很多编译链接和烧录的知识，但是因为裸机程序不是本章节的重点， 在这里不适合展开来讲。而我们Linux系统下的Hello World，则是因为它的借鉴意义非常强， 对我们以后进一步学习其他课程起到很好的指导作用，所以在这里会尽可能详细剖析它整体的工作原理。

我们先来看Linux系统下，Hello World程序的流程图，如下所示:

![未找到图片](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/helloworld2.png)

总体上整个程序的编译执行过程，可以按图片从上到下的顺序，分为四大部分的内容：

- 第一部分，上面浅绿色外框部分为程序的编译。
- 第二部分，浅黄色外框部分为Linux内核提供的服务。
- 第三部分，橘色外框部分为glibc库提供的服务。
- 第四部分，浅灰色外框部分，为用户程序。

下面针对每个子步骤做进一步的讲解:

1. 预处理hello.c,主要是处理程序里面的文件包含、处理宏定义、条件编译。
2. 把c文件编译成为汇编文件(.s)，其中进行了词法分析，语法分析，语义分析、生成中间代码、对代码进行优化等工作。
3. 把汇编文件(.s)编译成可重定位文件(.o)。
4. 把可重定位文件(.o)链接成为可执行文件，其中链接可分为静态链接和动态链接

- 静态链接:在编译阶段就会把所有用到的库打包到自己的可执行程序中,其优点是具有较好的兼容性，不依赖外部环境，但是生成的程序比较大。
- 动态链接:在应用程序运行时，链接器去加载外部的共享库，并完成共享库和动态编译程序之间的链接。不同的程序可以共用代码库，节省内存空间。

1. 控制台输入./hello命令后，Shell会创建一个新的进程来执行该程序。fork()函数就是用于创建一个新的进程的。这里的进程可以先简单理解为程序的容器。
2. exeve()函数可以理解为向上一步新建的进程，填充一个可执行程序(hello)。
3. sys_execve()函数为linux系统调用,被exeve()函数调用，这里的系统调用可以理解为是操作系统系统开放给用户的最底层接口。
4. do_exeve()函数是sys_execve()函数的核心。
5. load_elf_binary()函数会去文件系统中读取hello程序到内存，然后判断它是否是动态链接的可执行程序，如果不是，则进一步判断是否是静态链接的文件。
6. ld-linux-xx.so是glibc库中的动态连接器。如果hello程序是动态链接程序，该动态链接器会去加载共享库，并完成共享库和程序的链接工作， 然后准备真正开始执行hell程序。

1. 相反，如果hello程序是静态编译的程序，则无需再加载链接共享库，直接开始准备执行hello程序。
   - 第10和11步分别执行之后.都会开始执行hello程序，_start是程序的真正入口，而该符号在glibc中。也就是说程序的真正入口在glibc。
2. __libc_start_main()也是glibc中的函数，用于在执行用户程序前进行一些初始化工作。
3. 调用用户程序中的mian()函数，开始执行printf打印函数。
4. 程序执行完了之后，调用glibc库中的_exit()函数，来结束当前进程。

整个过程粗略分析完了，对比裸机和linux系统下的“Hello World”,很明显可以看到操作系统为我们做了大量的工作， 甚至为了节省内存空间，还把程序的链接这种非常基础性的工作，交给了glibc中的动态连接器来完成。 避免静态链接的那种低效的开发方式，这是裸机开发难以做到的。

大家可能会对里面的内容有很多陌生的地方，也可能有很多疑惑的地方， 但是这里面的内容实在没有办法展开来讲，每个子步骤的后面都是一个庞然大物。如果在这个地方耗费过多精力， 势必会大大耽误学习的进度。对于深入高阶的内容，还是需要循序渐进的。

但是另一方面，脑海中有了程序执行的整体轮廓之后，我们以后的学习和编程， 就有了指导和前进的方向。我们对程序开发过程中，进行的每个步骤就了然于胸。这才是我们这个章节的意义所在。

## Makefile简介

### Makefile是什么

回顾一下我们前面几个章节，我们使用到的示例代码只有一个hello.c文件，非常简单，所以直接执行下面的指令进行编译也非常方便。

```
gcc hello.c -o hello
```

但是随着我们课程逐渐深入，以后在我们的项目工程中，势必会有越来越多的C文件和H头文件。 当一个工程中有很多C源文件和H头文件时，再直接使用编译器指令就非常麻烦了，光输入文件名都会影响心情， 比如下面的例子:

**编译多个文件**

```
gcc hello.c aaa.c bbb.c -o hello
```

而且哪怕你只是修改一个文件，也需要重新编译所有的文件，白白浪费了很多开发时间。 要解决这个问题，最好的方式就是把工程的编译规则写下来，让编译器自动加载该规则进行编译。 解决方法就是使用make和Makefile，这两个工具是搭配使用的，下面给大家介绍一下:

- **make工具**：它可以帮助我们找出项目里面修改变更过的文件，并根据依赖关系，找出受修改影响的其他相关文件，然后对这些文件按照规则进行单独的编译，这样一来，就能避免重新编译项目的所有的文件。
- **Makefile文件**：上面提到的规则、依赖关系主要是定义在这个Makefile文件中的，我们在其中合理地定义好文件的依赖关系之后，make工具就能精准地进行编译工作。

它们的关系如下图所示:

![未找到图片](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/make001.png)

从我们上面的介绍，大家可以知道，我们管理一个项目工程，实质上就是管理项目文件间的依赖关系。 所以我们在学习和使用Makefile的时候，一定要牢牢抓住它这种面向依赖的思想， 心里一定要谨记，**Makefile中所有的复杂、晦涩的语法都是更好地为解决依赖问题而存在的**。 理解了它的本质目的之后，我们以后在学习它的过程中就不用死记硬背各种语法了， **只要想想这个本质目的，你会觉得一切都是那么地顺理成章**。

是否真正驾驭Makefile的标志，就在于脑海中是否清晰地知道目标和依赖的关系。当你的大脑能够像make工具一样， 准确无误地解释执行Makefile的时候，就是一个Makefile高手了。我们就是要奔着这个目标去的。

这里再多介绍一下，当工程复杂度再上一个台阶的时候，会觉得手写Makefile也很麻烦， 那个时候可以用CMake、autotools等工具来帮忙生成Makefile。实际上Windows系统下很多IDE工具内部也是使用类似Makefile的方式组织工程文件的， 只不过被封装成图形界面，对用户不可见而已。

### Makefile概览

Makefile对于一个嵌入式Linux开发人员来说，怎么强调它的重要性都不为过。虽然它跟程序员的编程能力并不直接挂钩， 但是它所体现出来的是一种工程能力，**这种工程能力恰恰就是专业程序员和业余程序员的一个分水岭**。因为在Linux开发环境下， 我们并没有太多的集成开发环境IDE，也就是说程序的所有控制权全部在于开发者，你势必要对底层软件的编译、链接、 装载有着相当深入的了解，才能说真正地驾驭了你的程序。虽然前面的章节已经简单介绍了部分底层相关内容，但是还不够深入， 我们以后的课程还要更加深入。

而且我们以后的课程也会陆续讲解Uboot移植开发、Linux内核移植开发和其他的一些开源项目，倘若我们Makefile基础不够扎实， 那么很可能怎么着手分析项目都不知道。程序的架构组织都梳理不清楚，就更别谈修改程序功能了。如下图:

![未找到图片](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/make002.png)

接下来我们先整体了解Makefile的相关语法，这里要提前跟大家说清楚一点，Makefile经过多年发展，虽然功能非常强大， 但是也留下了沉重的历史包袱，我们没有办法详细介绍make的每一个详细知识点(也没有必要)，借鉴于以往的开发经验， 我们总结了80%常用的Makefile知识点，定位在为以后研究Uboot、Linux kernel和其他开源项目打下结实的基础。 虽然这个目标难度还是比较大的，要学习的知识点也不少，不过我们会通过一系列难度逐步迭代的小实验， 来帮助大家无痛学会Makefile。

我一直提倡：学习知识之前，要现在脑海中初步建立知识点的整体框架，以此来指导进一步的学习。 接下来我们先整体看一下要学习Makefile的知识点，如下图所示:

![未找到图片](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest/_images/make003.png)

图里面的知识点不少，我们在这里先不深入学习具体语法，而是告诉大家每一个语法的出现是为了解决什么问题， 我们从左上角开始讲起:

1、 基础语法– 描述目标和依赖的特定格式，Makefile的核心。

2、 变量– 记录特定的信息，避免重复输入原始信息。尤其是手动输入原始信息很长时，特别好用。

3、 分支判断– 灵活控制多个不同的编译过程，方便兼容不同属性。

4、 头文件依赖– 监控头文件的变化，头文件也是程序的关键内容。

5、 隐含规则– 利用Makefile的一些默认规则，可以减少编写Makefile的工作量。

6、 自动化变量– 利用Makefile的默认的自动化变量，可以减少编写Makefile的工作量。

7、 模式规则– 灵活使用正则表达式，可以减少编写Makefile的工作量。

8、 函数– 使用Makefile的各种函数，可以更方便地实现Makefile的功能。

了解完Makefile的知识点，从上面的分析可以知道，Makefile的核心在于基础语法，用来描述目标和依赖的关系。 其他语法的目的，是为了减少我们编写Makefile工作量，让我们能够以更加优雅、更加简洁、更好维护的方式来实现Makefile的功能。 这跟我们程序开发是很相似的，不止要实现功能，还要兼顾程序的可读性、拓展性、可维护性等等。