修改使用MBG产生的example文件
---
### 1、概述
 使用MBG生成的文件会有很多的example文件，维护起来也很麻烦，这里我把MBG中通用的example提取出来，来减少相应的文件个数；
### 2、文件的位置；
![文件放置的位置](https://raw.githubusercontent.com/babyhhcsy/MBG/master/image/3.png)
### 3、使用方法：
  * 创建一个StudentMapper文件并`extends` commonMapper<Entity,PK>
  * 使用MBG生成xml即可，无需生成example和mapper两个文件
  * 添加测试类；

### 4、代码实例：
```java
package com.thero.mapper.common.test;

import java.io.IOException;
import java.io.Reader;
import java.util.List;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;
import org.junit.Test;

import com.cpp.core.common.entity.Student;
import com.thero.mapper.common.CommonExample;
import com.thero.mapper.common.Criteria;

public class TestCommonMapper {
	@Test
	public void testCommonMapper(){
		try {
			//如果想在控制台中输出日志的内容，那么必须添加上这句话
			org.apache.ibatis.logging.LogFactory.useStdOutLogging();
			Reader reader = Resources.getResourceAsReader("mybatis-config.xml");
			SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder()
					.build(reader);
			reader.close();
			SqlSession session = null;
			session = sqlSessionFactory.openSession();
			StudentMapper studentMapper = (StudentMapper) session.getMapper(StudentMapper.class);
			CommonExample commonExample = new CommonExample();
			Criteria criteria = commonExample.createCriteria();
			/*//拼接name
			criteria.andEqualTo("name", "李林","name");
			Criteria criteria2 = commonExample.createCriteria();
			//拼接name
			criteria2.andEqualTo("name","陈明","name");
			//拼接or的查询
			commonExample.or(criteria2);
			//添加排序字段
			commonExample.setOrderByClause("name,gender");
			commonExample.setDistinct(true);*/
			//criteria.andGreaterThan("id", 3, "id");
			//criteria.andLessThanOrEqualTo("id", 2, "id");
			criteria.andIsNotNull("supervisor_id");
			List<Student> student = studentMapper.selectByExample(commonExample);
			for (Student student2 : student) {
				System.out.println(student2.getName());
			}
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
}
```
去掉注释后，可以做一一的测试，来查看查询的结果；xml文件无需修改