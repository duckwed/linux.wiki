Welcome to the linux wiki!
建组
groupadd user
建用户关联组
useradd -g user learnA
为什么要这么建用户？因为此时建立的用户，它的home目录属性是属于learnA的，而不是root

useradd learnA
cd /home
ls -l 查看learnA的文件属性会属于root

chown learnA:user learnA ,修改文件夹的属性

如果建立一个文件夹，允许其他用户可读不可写
mkdir test
chmod 755 test     755分别对应所属主，所属组，其他

分配用户之后，改用户没有执行权限，那么如何按照软件呢，在linux系统中有su和sudo
先来说下sudo，可以设置有限指令操作
以root身份进行输入visudo，为什么要进行别名，因为管理用户不可能管理2个人吧，企业里面肯定一堆，建立组比较方便运维！
User_Alias USER = learnA，learnB

Cmnd_Alias INS =/usr/bin/yum,\
                 !/usr/bin/passwd,/usr/bin/passwd [A-Za-z]*,/usr/bin/passwd root
普通用户也必须要有安装的权限，不然玩个蛋蛋；
因为换行了，所以用了\，！表示禁止执行，不能让普通用户改了root用户密码，那就搞大发了，呵呵！
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
所以平时需要安装软件的时候，回车输入当前普通用户的密码就行！
sudo yum install php 


