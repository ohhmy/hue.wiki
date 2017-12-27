# docker下配置hue
---

**最好把hosts文件中的localhosts 对应ip改成你宿主的ip**

## 连hdfs:
1. 在 /etc/hosts加入节点的ip地址
2. 在hdfs配置文件的hdfs-site.xml,添加property
```xml
<property>
  <name>dfs.webhdfs.enabled</name>
  <value>true</value>
</property>
```
3. 在hdfs配置文件中的core-site.xml, 添加property
```xml
<property>
  <name>hadoop.proxyuser.hue.hosts</name>
  <value>*</value>
</property>
<property>
  <name>hadoop.proxyuser.hue.groups</name>
  <value>*</value>
</property>
```
4. 然后修改配置：
```ini
[hadoop]
 
  [[hdfs_clusters]]
 
    [[[default]]]
 
      # Enter the filesystem uri
      fs_defaultfs=hdfs://localhost:8020
 
      # Use WebHdfs/HttpFs as the communication mechanism.
      # Domain should be the NameNode or HttpFs host.
      webhdfs_url=http://localhost:50070/webhdfs/v1
```
## 连hive
## 连MySQL
最好使用自带的，用jdbc没连成功
## 连solr(dashboard):  
 需要自己安装solr  
