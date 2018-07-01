# 方案1：通过预设分区数量，在分区自己的schema中部署id序列表：

每个团队在自己的schema中创建id生成表idtb64，需要注意的是每个schema中部署idtb64时需要指定每个表的id开始值,可以预留20个区：

```
idtb64 (
  `id` bigint(20) unsigned NOT NULL default 0 ,
  step bigint(20) unsigned NOT NULL default 20 ,
  `table` varchar(32) NOT NULL,
  PRIMARY KEY (`table`)
) ENGINE=InnoDB

```
然后在同一个JDBC事务中执行如下SQL，返回最新自增ID，：
```
tran begin

 UPDATE `idtb64` SET `id` = LAST_INSERT_ID(`id` + `step`) where `table`=?
 SELECT LAST_INSERT_ID()

 tran end
```
 假设表order，现在数据库中的最大ID是1234，例如:
 
 在idtb64表中数据：
 

```
 分区1中：order 表开始值，2000，步进20
 	idtb64表中数据：id=2000，step=20,table=order
 分区2中：order 表开始值，2001，步进20
 	idtb64表中数据：id=2001，step=20,table=order
 ...
 
 分区20中：order 表开始值，2020，步进20
 	idtb64表中数据：id=2020，step=20,table=order
```


###  这样在不同的区生成的ID列表，可以看到无重复ID，而且全局是连续的，每个区域相对是递增的具有顺序性:

|分区	|第1个ID值	|第2个ID值	|第3个ID值	|第4个ID值	|第5个ID值|
|---|---|---|---|---|---|
|1|	2001	|2021	|2041	|2061	|2081|
|2|	2002	|2022	|2042	|2062	|2082|
|3|	2003	|2023	|2043	|2063	|2083|
|4|	2004	|2024	|2044	|2064	|2084|
|5|	2005	|2025	|2045	|2065	|2085|
|6|	2006	|2026	|2046	|2066	|2086|
|7|	2007	|2027	|2047	|2067	|2087|
|8|	2008	|2028	|2048	|2068	|2088|
|9|	2009	|2029	|2049	|2069	|2089|
|10|	2010	|2030	|2050	|2070	|2090|
|11|	2011	|2031	|2051	|2071	|2091|
|12|	2012	|2032	|2052	|2072	|2092|
|13|	2013	|2033	|2053	|2073	|2093|
|14|	2014	|2034	|2054	|2074	|2094|
|15|	2015	|2035	|2055	|2075	|2095|
|16|	2016	|2036	|2056	|2076	|2096|
|17|	2017	|2037	|2057	|2077	|2097|
|18|	2018	|2038	|2058	|2078	|2098|
|19|	2019	|2039	|2059	|2079	|2099|
|20|	2020	|2040	|2060	|2080	|2100|



## 方案1：全局部署id序列表：

这个就比较简单了，创建一个全局的rds实例或者schema，部署idtb64表，只需要设定每个表的初始id值，step值为1.


```
idtb64 (
  `id` bigint(20) unsigned NOT NULL default 0 ,
  step bigint(20) unsigned NOT NULL default 1 ,
  `table` varchar(32) NOT NULL,
  PRIMARY KEY (`table`)
) ENGINE=InnoDB

```
然后在同一个JDBC事务中执行如下SQL，返回最新自增ID，：
```
tran begin

 UPDATE `idtb64` SET `id` = LAST_INSERT_ID(`id` + `step`) where `table`=?
 SELECT LAST_INSERT_ID()

 tran end
```

将以上逻辑封装为一个service，然后所有需要ID生成的地方调用此service即可。


**注：**

以上2个方案，不仅仅限于MySQL，任何具有**事务性可持久的**关系型数据库和NoSQL都可以，各位自由发散组合。


