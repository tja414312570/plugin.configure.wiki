# 扩展api [原始api请访问](https://github.com/lightbend/config)
## 说明：简单对象：例如String，int，boolean，long等类型，List：包括简单对象的集合与对象的数组，config：一个JSON格式的实体。
## allowKeyNull 是否用于键为null
## enableTypeVerify 是否启用类型验证，当类型验证启用时，获取参数类型与配置的类型不一致抛出错误
## disableTypeVerify 禁用类型验证
## allowValueNull 是否允许值为null
## isConfigList 判断是否所选路径是一个Config的集合
## isList 判断是否所选路劲是一个集合
## configEntrySet 对Config的集合进行实体化
## simpleObjectEntrySet 将简单对象集合进行实体化
## getType 获取所选的路径的值得类型
## getValueList 获取所选路径的集合的所有对象（包括config对象和简单对象）
## getValueListUnwrapper 获取列表所有值，且将简单对象转化成无包裹的基本数据类型
## getSimpleObjectList 获取简单对象的集合
## getSimpleObject 获取一个简单对象