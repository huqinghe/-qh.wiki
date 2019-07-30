使用场合  
--1）分模块加载  
--2）扩展类中功能  
内部结构  
转换c++代码  
struct _category_t {  
	const char *name;  
	struct _class_t *cls;  
	const struct _method_list_t *instance_methods;  
	const struct _method_list_t *class_methods;  
	const struct _protocol_list_t *protocols;  
	const struct _prop_list_t *properties;  
};  


