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





 
