#### What is Mongo DB ??
- 대표적인 `NoSQL` 종류의 하나로 `Document` 기반 데이터베이스이다.
- MongoDB는 크게 `Collections`, `Documents`, `Fields`로 구성된다.
- 일반적으로 NoSQL이 RDBMS보다 가용성(속도) 측면에서 좋고 스키마 또한 쉽게 변경 가능하기 때문에 빠른 개발? 에 매우 적합하다.
  (RDBMS는 스키마 설계부터 머리가 아파온다.)

#### 일반적인 RDBMS와 MongoDB 의 구조
|RDBMS|MongoDB|
|----|-------|
|Collections|Tables|
|Documents|Rows|
|Fields|Columns

#### MongoDB CRUD

##### Create (insert)
```py
db.collections.insert_one({key1:value1, key2:value2})

db.collections.insert_many({key1:value1, key2:value2}, {key1:value1, key2:value2})
```

##### Read (find)
```py
# '_id':False : _id는 가져오지 않는다. (Json포맷으로 변환하려면 _id 값은 False로 세팅해줘야 한다.)
db.collections.find_one({'조건1_key':'조건1_value'}, {'_id':False})

list(db.colections.find({},{'_id':False}))
```

##### Update 
```py
# $set: 값 수정 
db.collections.update({'조건1_key':'조건1_value'}, {'$set' : {'수정할_필드':'수정할_값'}})

# $push: 리스트에 값 삽입 
db.collections.update({'조건1_key':'조건1_value'}, {'$push' : {'삽입할_필드(리스트)' : '삽입할_값'}})

# $pull: 리스트에서 값 꺼내기
db.collections.update({'조건1_key':'조건1_value'}, {'$pull' : {'삭제할_필드(리스트)' : '삭제할_값'}})
```

##### Delete
```py
db.collections.delete_one({'조건1_key':'조건1_value'})
```

