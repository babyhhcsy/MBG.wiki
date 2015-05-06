### MBG 生成的example的使用方法

#### 1、测试Mapper的使用：
---
```java
public void test1() {
		try {
			Reader reader = Resources.getResourceAsReader("mybatis-config.xml");
			SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder()
					.build(reader);
			reader.close();
			SqlSession session = null;
			session = sqlSessionFactory.openSession();
			StudentMapper studentMapper = (StudentMapper) session.getMapper(StudentMapper.class);
			Student student = studentMapper.selectByPrimaryKey(1);
			System.out.println(student.getGender());
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
```
mybatis查询的使用步骤:
* 获取`mybatis`的配置信息；
* 通过`SqlSessionFactoryBuilder`来创建`SqlSessionFactory` ；
* 通过`SqlSessionFactory` 来打开`session`数据库的链接；
* 通过`session`来获得`Mapper`的映射对象；
* 根据映射对象获得查询方法

#### 2、StudentExample的使用
---

  通过使用Example可以使用对象的方式来查询数据，譬如：
```java
StudentExample studentExample = new StudentExample();
Criteria criteria = studentExample.createCriteria();
criteria.andGradeNotLike("2011");
```
通过criteria就可以进行拼接查询条件
下面查看一下java的实例：
```java
	@Test
	public void TestExample(){
		try {
			Reader reader = Resources.getResourceAsReader("mybatis-config.xml");
			SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder()
					.build(reader);
			reader.close();
			SqlSession session = null;
			session = sqlSessionFactory.openSession();
			StudentMapper studentMapper = (StudentMapper) session.getMapper(StudentMapper.class);
			StudentExample studentExample = new StudentExample();
			Criteria criteria = studentExample.createCriteria();
			criteria.andGradeNotLike("2011");
			List<Student> student = studentMapper.selectByExample(studentExample);
			for (Student student2 : student) {
				System.out.println(student2.getName());
			}
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
```
运行后查看数据的结果<br>
![数据库中数据](https://github.com/babyhhcsy/MBG/raw/master/image/2.png) <br>
查询后输出的记录为：
陈明
陈明2
### 3、StudentExample的使用步骤
---
 * 获取`mybatis`的配置信息；
* 通过`SqlSessionFactoryBuilder`来创建`SqlSessionFactory` ；
* 通过`SqlSessionFactory` 来打开`session`数据库的链接；
* 通过`session`来获得`Mapper`的映射对象；
* 创建studentExample对象，通过`createCriteria`对象来获得Criteria对象，可以用于拼接sql语句；使用`Criteria`的方法可以动态的添加要查询的内容
```java
	StudentExample studentExample = new StudentExample();
	Criteria criteria = studentExample.createCriteria();
	criteria.andGradeNotLike("2011");
```
