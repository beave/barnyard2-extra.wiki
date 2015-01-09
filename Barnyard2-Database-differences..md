In order for Barnyard2 to store Unified2 "Extra Data" an new table had to be created.  That tables schema is as follows:

```> CREATE TABLE extra (id INT AUTO_INCREMENT NOT NULL,```
```>                     sid INT(10) NOT NULL,```
```>                     cid INT(10) NOT NULL,```
```>                     type INT(10) NOT NULL,```
```>                     datatype INT(10) NOT NULL,```
```>                     len INT(10) NOT NULL,```
```>                     data MEDIUMTEXT NOT NULL,```
```>                     PRIMARY KEY (id),```
```>                     KEY `event` (sid,cid));```

