Welcome to the MySQL-HA-Cluster wiki!

本MySQL HA架构包含三部分：
1. MySQL主从集群
2. ProxySQL中间件
3. MHA高可用

MySQL版本采用了5.7， 由于MHA的高可用切换方式有可能造成事务丢失，启用mysql5.7的增强半同步可进一步降低丢数的概率。

ProxySQL是一款高性能数据库中间件，支持MySQL，PXC， MariaDB等流行数据库。相关技术文档可参考官方[wiki](https://github.com/sysown/proxysql/wiki)

MHA也是很传统但非常优秀的高可用切换脚本，其[官方文档](https://github.com/yoshinorim/mha4mysql-manager/wiki)有详细的介绍，这里只对我们的使用配置方式进行介绍。