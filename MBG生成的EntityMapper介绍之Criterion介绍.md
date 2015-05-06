###Criterion介绍
####1、作用：
 Criterion用于处理赋值时使用的对象，譬如（值，betweenValue，数据列表，类型处理，是否有值等先关信息）
####2、属性：
* condition     查询条件   `自定义拼接内容`
* value         查询值     `=` `>` `<` etc
* secondValue   第二个值   `between and`
* noValue       无值      `null`  `not null`
* singleValue   单个值    `like`
* betweenValue  两值之间  `between and`
* listValue     数值列表  `in`
* typeHandler   类型处理  

#### 3、构造器
* Criterion(String condition) 传入自定义的sql语句
```java
        protected Criterion(String condition) {
            super();
            this.condition = condition;
            this.typeHandler = null;
            this.noValue = true;
        }
```
* Criterion(String condition, Object value, String typeHandler)，传入自定义的sql语句，以及类型处理
```java
        protected Criterion(String condition, Object value, String typeHandler) {
            super();
            this.condition = condition;
            this.value = value;
            this.typeHandler = typeHandler;
            if (value instanceof List<?>) {
                this.listValue = true;
            } else {
                this.singleValue = true;
            }
        }
```
* Criterion(String condition, Object value)传入自定义sql语句与值
```java
  protected Criterion(String condition, Object value) {
            this(condition, value, null);
        }
```
