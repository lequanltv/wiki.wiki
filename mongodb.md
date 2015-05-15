### Mongodb component

**Export MongoDB**

> mongorestore  mongodump  --db vocab

**Import MongoDB**

> mongorestore  --db vocab dump/vocab


### Câu lệnh truy vấn CSDL

**Tìm nhưng bản ghi không có trường "parent"**

> $cond["where"]= array("parent"=>array('**$exists**'=> false));

**$in**

> $cond["where"]= array("parent"=>array('**$in**'=> arrId));