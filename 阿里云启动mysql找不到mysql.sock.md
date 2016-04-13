连接数据库报错

`
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/tmp/mysql.sock' (2)
`

排查中发现，socket路径下面没有mysql.sock文件。之后`sudo service mysql start`，重启mysql服务。解决问题。

可以在`/etc/my.conf`文件中查看socket的路径设置。

socket是连接数据库的套接字文件。