### hive导入数据
   1、从本地文件导入数据：
        load data inpath 'file_path'  overwrite into table table_name;
   2、从hadoop里导入数据：
        load data local inpath 'file_path'  overwrite into table table_name;
   3、从hive表里导入数据：
### hive清洗数据
### hive存储数据

[参数文献]
https://cwiki.apache.org/confluence/display/Hive/GettingStarted