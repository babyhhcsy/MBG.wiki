Mybatis配合MBG生成文件的使用；
---
### 1、必须的文件
---
  如果要使用MBG生成的一些文件，实现选择性查询数据；使用对象进行查询数据，必须含有下面的几个文件；
> `CommonExample.java` `CommonMapper.java` `Criteria.java`
> `Criterion.java` `GeneratedCriteria.java` `SeniorDao.java`
> `SeniorService.java` `SeniorServiceImpl.java`

  ![enter description here][1]
  ![enter description here][2]

  [1]: ./1430967893499.jpg "1430967893499.jpg"
  [2]: ./1430968017928.jpg "1430968017928.jpg"
  
### 2、dao的使用方式
---
  使用SeniorDao的时候需要继承seniorDao,代码实例：
```java
package com.cpp.core.test.entAdv.mybatis;


import com.cpp.core.common.entity.EntAdv;
import com.cpp.core.common.repository.mybatis.MyBatisRepository;
import com.cpp.core.common.repository.mybatis.SeniorDao;
@MyBatisRepository
public interface EntAdvDaoTest extends SeniorDao<EntAdv, Long> {
}
```
### 3、service的使用
> *  同Dao类似，使用SeniorService的时候，也需要继承SeniorSerive；

```java
package com.cpp.core.test.entAdv.service;

import com.cpp.core.common.entity.EntAdv;
import com.cpp.core.common.service.SeniorService;

public interface EntAdvServiceTest extends SeniorService<EntAdv, Long> {
	
}
```
### 4、实现serviceImpl来查询数据；
> * 必须继承SeniorServiceImpl<EntAdv, Long>接口

```java
package com.cpp.core.test.entAdv.service.impl;


import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import com.cpp.core.common.entity.EntAdv;
import com.cpp.core.common.repository.mybatis.BaseDao;
import com.cpp.core.common.repository.mybatis.SeniorDao;
import com.cpp.core.common.service.impl.BaseServiceImpl;
import com.cpp.core.common.service.impl.SeniorServiceImpl;
import com.cpp.core.entAdv.mybatis.EntAdvDao;
import com.cpp.core.entAdv.service.EntAdvService;
import com.cpp.core.test.entAdv.mybatis.EntAdvDaoTest;
import com.cpp.core.test.entAdv.service.EntAdvServiceTest;


@Service
public class EntAdvServiceTestImpl extends SeniorServiceImpl<EntAdv, Long>
		implements EntAdvServiceTest {
	@Autowired
	EntAdvDaoTest entAdvDaoTest;

	@Override
	protected SeniorDao<EntAdv, Long> getDao() {
		return entAdvDaoTest;
	} 

}
```
### 5、controller如何调用；
> * 创建CommonExample
> * 通过commonExample对象获得criteria；
> * 通过criteria提供的方法来创建相应的查询条件；
> * 使用service来调用具体的查询方法

```java
@RequestMapping("/queryTest")
	public Map<String,Object> queryTest(Map<String, Object> params,
			ModelMap map, HttpServletRequest request,
			HttpServletResponse response){
		CommonExample commonExample = new CommonExample();
		Criteria criteria = commonExample.createCriteria();
		criteria.andEqualTo("FTitle", "阿萨德飞洒", "ftitle");
		List<EntAdv> entAdv = entAdvServiceTest.selectByExample(commonExample);
		for (EntAdv entAdv2 : entAdv) {
			System.out.println(entAdv2.getFdesc());
		}
		return this.getBeforeQueryByBeanParams();
	}
```
