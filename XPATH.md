# XPATH
## Intro
* XPath (XML Path Language) 是一门在 XML 文档中查找信息的语言，可用 来在 XML 文档中对元素和属性进行遍历。细节可以参考W3School官方文 档:http://www.w3school.com.cn/xpath/index.asp (http://www.w3school.com.cn/xpath/index.asp)
* XPath 使用路径表达式来选取 XML 文档中的节点或节点集。节点是通过沿 着路径 (path) 或者步 (steps) 来选取的。
* XPath 开发工具有:
    * 开源的XPath表达式编辑工具:XMLQuire(XML格式文件可用) Chrome插件 XPath Helper
    * Firefox插件 XPath Checker

## 使用XPATH选取节点
XPath使用路径表达式来选取XML文档中的节点或者节点集。这些路径表达
式与文件系统中的表达式非常相似。

下面列出了最常用的路径表达式:

| 表达式 | 描述 |
| ----- | --- |
|nodename|选取此节点的所有子节点|
|/|从根节点选取|
|//|从匹配选择的当前节点选择文档中的节点，而不考虑它们的位置|
|.|选取当前节点|
|..|选取当前节点的父节点|
|@|选取属性|

 ''实例'' 在下面的表格中，我们已列出了一些路径表达式以及表达式的结果:

|路径表达式|结果|
|---|---|
|bookstore|选取 bookstore 元素的所有子节点
|/bookstore|选取根元素 bookstore 注释:假如路径起始于正斜杠( / )，则此路径始终代表到某元素的绝对路径!
|bookstore/book|选取属于 bookstore 的子元素的所有 book 元素。
|//book|选取所有 book 子元素，而不管它们在文档中的位置
|bookstore//book|选择属于 bookstore 元素的后代的所有 book 元素，而不 管它们位于 bookstore 之下的什么位置。
|//@lang|选取名为 lang 的所有属性

## 谓语
XPATH中的谓语(Predicates)用来查找某个特定的节点或者包含某个指定 的值的节点，被嵌在方括号中。 ''实例''
在下面的表格中，我们列出了带有谓语的一些路径表达式，以及表达式的
结果:

|路径表达式|结果|
|---|---|
|/bookstore/book[1]|选取属于 bookstore 子元素的第一个 book 元素。
|/bookstore/book[last()]|选取属于 bookstore 子元素的最后一个 book 元素。
|/bookstore/book[last()-1]|选取属于 bookstore 子元素的倒数第二 个 book 元素。
|/bookstore/book[position()<3]|选取最前面的两个属于 bookstore 元素 的子元素的 book 元素。
|//title[@lang]|选取所有拥有名为 lang 的属性的 title 元素。
|//title[@lang='eng']|选取所有 title 元素，且这些元素拥有值 为 eng 的 lang 属性。
|/bookstore/book[price>35.00]|选取 bookstore 元素的所有 book 元 素，且其中的 price 元素的值须大于 35.00。
|/bookstore/book[price>35.00]/title|选取 bookstore 元素中的 book 元素的 所有 title 元素，且其中的 price 元素的 值须大于 35.00

## XPATH通配符
XPath 通配符可用来选取未知的 XML 元素。

|通配符|描述|
|---|---|
|*|匹配任何元素节点。
|@*|匹配任何属性节点。
|node()|匹配任何类型的节点