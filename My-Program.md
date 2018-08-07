#一些学习笔记
  
C#: ":" means inheritance
Protected:
A protected member is accessible within its class and by derived class instances. 
  
: this(...)
The override modifier is required to extend or modify the abstract or virtual implementation of an inherited method, property, indexer, or event. 
  
Get Set:  
C# get set不提倡将域的保护级别设为 public而使用户在类外任意操作–那样太不面向对象了,或者具体点说太不安全！对所有有必要在类外可见的域，C#推荐采用属性来表达。属性不表示存储位置，这是属性和域的根本性的区别。
属性与普通变量不同就在于, 普通变量就是放在屋子里的东西, 是什么样明明白白. 而属性则是在屋子的门口放了个守门人, 你拿东西放东西要经过他.
  
New,override, virtual   

如何读写csv数据
