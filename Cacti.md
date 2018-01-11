CACTIEZ的集成版 (Cacti版本: 0.8.7g, 插件平台版本: 2.8)

图形模板：定义图怎么绘制，展示数据
数据模板：定义如何从其他主机获取数据，怎么保存，保存在什么文件
主机模板：针对多个监控相同内容的主机，设置同一类的主机，即归类的图形模板；

cacti如何获取数据？
snmp,ssh-script;

取数据，主机模板---->保存数据，数据模板---->展示数据，图形模板套用在主机模板。

搭建LAMP
/web/vhosts/cacti
vi /etc/httpd/extra/httpd-vhosts.conf

cacti-0.8.8 之前的版本需要安装插件框架，默认不支持插件；
cacti-0.8.8a 修复8.8的bug及默认安装了插件框架；

tar xf cacti-0.8.8a.tar.gz -C /web/vhosts/
ln -sv cacti-0.8.8a cacti
service httpd restart

cd cacti
mysqladmin -uroot -p create cactidb
mysql -u root -p cactidb < cacti.sql 导入cacti的数据执行脚本
不要让cacti用管理员去连接数据库，创建个单独的用户
mysql -e "GRANT ALL ON cactidb.* TO cactiuser@localhost IDENTIFIED BY 'cactiuser'"
mysqladmin flush-privileges

cd /cacti/include
vi config.php
修改数据库名称和路径（'/'）
cacti默认每个5分钟去获取数据，通过执行php脚本，这个过程不能让管理员执行，需要建立普通用户
周期性地执行获取数据，所以建立用户
useradd cacituser
rra保存rrd文件
log保存日志文件
chown -R cactiuser:cactiuser rra/ log/
ls -l
#LAMP源码编译安装的需要手工修改路径
默认admin，admin

cacti页面
收集方法：
1.数据查询：xml格式数据收集方法，包含了多个命令或脚本
2.数据输入方法：命令或脚本，只需要制定如何获取数据，获取的数据经过处理后，要按规定的格式输出；
TAG:data TAG:data
input：30 output：40

让cacti定义一个默认的周期性计划，靠的是poller.php实现，poller脚本本身一定要执行起来
但是poller.php是用php写的，只能单线程，性能弱，所以用spine，多线程。

如何定义一个周期性的任务计划
echo '*/5 * * * * /usr/local/php/bin/php /web/vhost/cacti/poller.php' &>/dev/null > /var/spool/cron/cactiuser
以cactiuser的身份用php命令每隔5分钟去执行cacti目录下的Poller.php脚本,null表示不要发邮件，这些内容输入到cron/cactiuser：给这个用户创建周期性计划
检查验证：crontab -u cactiuser -e;

cacti页面
管理
图片管理
图形树：将同一个机房或区域的主机放在一起
数据源：
设备：定义管理的设备、主机

**数据收集方法**，将收集到的数据**套用数据模板**（关联数据收集方法），再将**数据模板**应用到**主机**，就有了**数据源**，之后可以绘图
图形模板应用到数据上，就有图了。

目前系统里已经有一些模板，但是不一定适合我们，可以定制模板，可以去cacti的论坛里面，<脚本和模板>可以直接下载
用“导入模板”使用，https://forums.cacti.net/

whichis snmpnetstat 
snmpnetstat -v 2c -c mypublic -Can -Cp tcp localhost 获取本地的端口状态信息
举例：需要知道远程主机的tcp-establish个数
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
vi tcp tcpconn.sh
#!/bin/bash
#$1:hostname or ip  #希望用户直接用脚本进行参数传递的，先定义下
#$2:snmp community
SNMPNETSTAT=/usr/bin/snmpnetstat    #引用全路径
$SNMPNETSTAT -v 2c -c $2 -Can -Cp tcp $1   #查看tcp的端口连接状态，如上
wq!
chmod +x tcpconn.sh
./tcpconn.sh localhost mypublic  测试下
再次处理，我们需要知道establish的个数
$SNMPNETSTAT -v 2c -c $2 -Can -Cp tcp $1 | grep　-i 'established' | wc -l
说明
grep -i 忽略大小写
wc -l 统计前面输入的个数
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
输出的数据必须赋予标签,即 **标签:数字**,编辑脚本
ESTABLISHED='$SNMPNETSTAT -v 2c -c $2 -Can -Cp tcp $1 | grep　-i 'established' | wc -l'

echo -n 'established:$ESTABLISHED'

# ./tcpconn.sh localhost mypublic  测试下
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
脚本可以用之后，要让cacit用起来，需要输入data input method,<一系列获取数据的脚本>
cp tcpconn.sh /web/vhosts/cacti/scripts/

cacti管理页面
收集方法
——>数据查询
——>数据收集方法
--add--name:SNMP-tcp connections
--input type script/command
input string : /bin/bash <path_cacti>/scripts/tcpconn.sh <hostname> <snmp_community>
save
input fields
--add ,hostname or ip  , 
       hostname      create
--add ,SNMP community    create
output fields  --->标签
--add 
field  : established
friendly name : TCP_Establish，update rrd field
create！可以在数据输入方法找到新建了

**定义数据模板-add**
name SNMP-TCP-connections
data source
name--|host_description|-TCP_Connections  #引用device描述
data input method ,选snmp-tcp-connection
associdated rra's 
date source active
internal data source Name:tcp-established
U
65535
gauge
--create

Data sources————关联device
add---选择数据模板和主机device
