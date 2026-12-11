+++
title = "SQL"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 1
bookCollapseSection = false
+++

## 数据库开发 {#数据库开发}

---


### win下 {#win下}

[详细解释](https://www.bbsmax.com/A/kjdwDq7wzN/) <br/>

1.  原生接口 <br/>
2.  ODBC <br/>
3.  OLE <br/>
4.  ADO <br/>

---


### linux下 {#linux下}

1.  原生接口 <br/>
2.  ODBC <br/>

---


## sqlserver {#sqlserver}

---


### 优缺点 {#优缺点}

---


### Docker安装sqlserver {#docker安装sqlserver}

[官方文档](https://docs.microsoft.com/zh-cn/sql/linux/quickstart-install-connect-docker?view=sql-server-2017&pivots=cs1-bash) <br/>

1.  搜索镜像 <br/>
    docker search mssql <br/>
2.  安装镜像(这个是官网的) <br/>
    docker pull microsoft/mssql-server-linux <br/>
3.  运行镜像, 创建容器 <br/>
    docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=hack@2020" -p 9988:1433 --name mssql -d microsoft/mssql-server-linux <br/>
    
    注: 如果不指定映射的端口, 则可能随机使用一个端口 <br/>
        密码必须8位数, 否则会创建失败 <br/>
        -p 第一个参数为主机端口, 第二参数为docker容器端口 <br/>
4.  进入容器 <br/>
    docker exec -it mssql bash <br/>
5.  测试sql server命令 <br/>
    /opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P "passwd" <br/>
6.  如果启动失败 <br/>
    docker logs mssql 查看日志信息 <br/>

---


### sqlcmd用法 {#sqlcmd用法}

1.  登录 <br/>
    
    ```text
    /opt/mssql-tools/bin/sqlcmd -S 127.0.0.1 -U SA -P "hack@2020"
    ```
2.  执行语句查询 <br/>
    
    ```text
    select * from sys.databeses
    go
    ```
    
    一定记得使用go <br/>

---


### unicode支持 {#unicode支持}

```text
排序规则会影响字符集
```

-   服务器 排序规则 <br/>
-   数据库 排序规则 <br/>
-   表中的字段 排序规则 <br/>

<!--listend-->

1.  排序规则会影响字符集, 比如排序规则为xx_UTF8, 那么其默认的字符集为unicode <br/>
2.  nchar nvarchar类型会无视排序规则, 直接把改字段变为unicode编码 <br/>
    
    ```text
    使用的时候 记得加N, exp:  N'排序规则'
    ```

---


### client 与 server {#client-与-server}

最理想的状态 <br/>

1.  server 是 unicode编码(只要nchar, nvarchar即可) <br/>
2.  client 是 unicode编码 <br/>
3.  unixodbc 编译的时候, 添加了 utf8的支持 <br/>
    
    ```text
    ./configure --enable-iconv=yes --with-iconv-char-enc=UTF-8
    ```

总结: <br/>
数据库表字段的编码, <br/>
服务器程序运行环境的编码, <br/>
unixodbc编译时候的字符编码 <br/>
三者需要统一, 这样写入数据库的时候 才不会乱码 <br/>

```text
服务器运行环境 locale可以查看
locale -a显示系统支持的字符集
```

---


### 遇到的奇怪的问题 &amp;&amp; 解决思路 {#遇到的奇怪的问题-and-and-解决思路}

简述: 通过odbc 操作sqlserver, 插入中文错误 <br/>
现象: <br/>

1.  读取sqlserver中文正常 <br/>
2.  插入sqlserver中文乱码 <br/>

思路: <br/>

1.  查看sqlserver 的编码集(排序规则) <br/>
2.  查看qy-server的运行环境 <br/>
    
    ```text
    locale
    ```
3.  编译unixodbc的时候是否加入了编码的支持 <br/>
4.  查看odbc的配置文件 <br/>
    
    ```text
    odbcinst -j
    这次的问题在于 odb的配置文件中 有重名的DSN
    ```

---


## mysql {#mysql}

优点: <br/>
缺点: <br/>

1.  没有存储过程 <br/>

---


## ODBC {#odbc}

1.  安装odbc驱动 <br/>
    
    ```text
    建议使用官方源码安装 http://www.unixodbc.org
    ```
    
    下载源码之后 <br/>
    
    ```text
    ./configure --enable-gui=no --enable-iconv=yes --with-iconv-char-enc=UTF-8
    ./configure --enable-gui=no --enable-iconv=yes --with-iconv-char-enc=GB18030
    这里需要添加中文支持, 不然会发生数据库读取中文正常, 写入中文时候乱码
    ```
2.  安装对应的sql的驱动 <br/>
    
    ```text
    这里sql的驱动是 odbc下的sql驱动
    ```
    
    以mssql为例. 在microsoft官网下载 <br/>
3.  查看sql的驱动信息 <br/>
    
    ```text
    debin在 /usr/local/etc/odbcinst.ini
    ```
    
    ```text
    [ODBC Driver 17 for SQL Server]
    Description=Microsoft ODBC Driver 17 for SQL Server
    Driver=/opt/microsoft/msodbcsql17/lib64/libmsodbcsql-17.6.so.1.1
    UsageCount=1
    ```
    说明sql的驱动安装成功 <br/>
4.  编写DSN <br/>
    
    ```text
    debin在 /usr/local/etc/odbc.ini
    ```
    
    ```text
    [MssqlDB]
    Driver = ODBC Driver 17 for SQL Server
    Server = tcp:172.16.238.10,1433
    ```

5.  测试安装 <br/>
    ```text
    # 查看odbc是否已经安装
    odbcinst -j
    
    # 查看驱动是否安装 odbcinst.ini
    odbcinst -q -d
    
    # 查看源是否安装 odbc.init
    odbcinst -q -s
    ```
6.  测试连接 <br/>
    上面安装测试完成之后, 测试连接 <br/>
    ```text
    isql MssqlDB user_name user_passwd -v
    ```
    如果连接成功 <br/>
    ```text
    +---------------------------------------+
    | Connected!                            |
    |                                       |
    | sql-statement                         |
    | help [tablename]                      |
    | quit                                  |
    |                                       |
    +---------------------------------------+
    ```
    连接失败的可能分析 <br/>
    
    -   先确认安装测试的3个命令执行正常 <br/>
    -   确认数据库的密码是否正确 <br/>
        
        ```text
        在数据库的容器中查看$SA_PASSWORD, 与本地的密码比较
        ```

---


## 常用数据库语句 {#常用数据库语句}

```text
sql server
```

1.  查询sql版本 <br/>
    ```text
    select @@version
    go
    ```

2.  查询支持的字符集 <br/>
    
    ```text
    只有2019版本 才支付utf-8字符集
    ```
    
    ```text
    select * from ::fn_helpcollations()
    go
    ```
    查询当前系统的排序规则 <br/>
    
    ```text
    SELECT SERVERPROPERTY('Collation')
    ```
    
    查询排序规则的字符集 <br/>
    
    ```text
    SELECT COLLATIONPROPERTY('Chinese_PRC_Stroke_CI_AI_KS_WS', 'CodePage')
    ```
    
    ```text
    936 简体中文GBK
    950 繁体中文BIG5
    437 美国/加拿大英语
    932 日文
    949 韩文
    866 俄文
    65001 unicode UFT-8
    ```

3.  查询所有的库 <br/>
    ```text
    select * from sys.databeses order by name
    go
    ```
    有时候显示的数据太多, 我们可以只显示需要的比如 <br/>
    ```text
    select name from sys.databeses order by name
    go
    ```
4.  查询当前数据库所有表 <br/>
    1.  方法一 <br/>
        ```text
        select * from sys.objects where type='U'
        go
        ```
        --XType='U':表示所有用户表; <br/>
        --XType='S':表示所有系统表; <br/>
    2.  方法二 <br/>
        ```text
        select * from sys.tables
        go
        ```
5.  查询表中所有的字段 <br/>
    SELECT \* FROM SysColumns WHERE id=Object_Id('TableName'); <br/>

SELECT COLLATIONPROPERTY('Chinese_PRC_CS_AS_WS', 'CodePage') <br/>

SELECT COLLATIONPROPERTY('Chinese_PRC_90_CI_AS_SC_UTF8', 'CodePage') <br/>
SELECT COLLATIONPROPERTY('Latin1_General_100_CI_AI_SC_UTF8', 'CodePage') <br/>
SELECT COLLATIONPROPERTY('SQL_Latin1_General_CP1_CI_AS', 'CodePage') <br/>
SELECT COLLATIONPROPERTY('Chinese_Simplified_Stroke_Order_100_CI_AI', 'CodePage') <br/>

