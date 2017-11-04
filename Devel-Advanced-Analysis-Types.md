
atype_id | Analysis
------------ | ------------
1|DESeq
2|PCA
3|DEseq2
4|ATDP
5|MANorm
6|GeneLists


```sql
CREATE TABLE `atype` (
  `id` int(11) NOT NULL AUTO_INCREMENT,  -- will be UID and varchar(36)
  `name` varchar(200) NOT NULL,
  `description` varchar(2000) DEFAULT NULL,
  `imgsrc` varchar(300) DEFAULT NULL,
  `sort` int(11) DEFAULT NULL,
  `implemented` int(1) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=utf8;
```