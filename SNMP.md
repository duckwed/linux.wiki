简单网络管理协议

SNMP通过OID去标识设备设备信息
linux系统：
如果作为被监控端，需要安装agent，作为对外的进程，需要安装net-snmp；UPD:161
如果是作为服务端（NMS），需要安装command级别，能对被监控端进行发送命令，需要安装,net-snmp-utils；UDP:162
rpm -q|grep snmp|less
有snmpd，snmptrapd
如果监控端只是去get，set被监控端，那么只需要安装utils包；如果监控端需要接受被监控端的trap信息，必须安装net-snmp

/etc/snmp/snmpd.conf  agent配置
/etc/sysconfig/snmpd.options  agent 使用
/etc/sysconfig/snmptrapd.options   trap服务端使用，NMS
/usr/share/snmp/mibs  包含了当前主机能使用的mib
SNMPV2-MIB 标准库

service snmpd start
netstat -unlp  161是否监听

发送snmp监控请求，服务端;-v 版本，-c 对应的community值
snmpwalk -v 2c -c public [监控的主机] [获取什么信息]