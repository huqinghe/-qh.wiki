A设置值  
1 首先会调用setXxx：方法 如果没有调用_setXxx: 方法  
2 如果没有这两个方法 在查找 +（Bool）accessInstanceVariablesDirctly  
--返回yes允许访问成员变量(按照_key,_isKey ,key isKey顺序访问成员变量,注意就算是修改成员变量也会出发kvo) 返回NO不允许访问成员变量  
--如果发生异常 调用setValue：forUnderfinedKey: 处理异常  
B获取值  
getKey->key-> isKey->_key顺序查找