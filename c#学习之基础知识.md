> 日常懒惰，不肯好好的去系统学习c#操作基础，所以平时都是用到就某度的，把平时搜索c#的基础内容在这里集合

# 一 ArrayList
## 1.1 WHAT
  动态数组,List 接口的大小可变数组的实现。实现了所有可选列表操作，并允许包括 null 在内的所有元素。除了实现 List 接口外，此类还提供一些方法来操作内部用来存储列表的数组的大小。

## 1.2 WHY
- 动态的增加和减少元素
- 实现了ICollection和IList接口
- 灵活的设置数组的大小

## 1.3 HOW
### 1.3.1 基础构造
ArrayList提供了三个构造器
```c#
public ArrayList();
//默认的构造器，将会以默认（16）的大小来初始化内部的数组
public ArrayList(ICollection);
//用一个ICollection对象来构造，并将该集合的元素添加到ArrayList
public ArrayList(int);
//用指定的大小来初始化内部的数组
```

### 1.3.2 基础介绍
- #### `Count`
`ArrayList`包含的元素的数量，这个属性是只读的。
- #### `Capacity`
`ArrayList`能够包含的最大数量，可以手动的设置这个属性，但是当设置为小于`Count`值的时候会引发一个异常。
- #### `Add`
用于添加一个元素到当前列表的末尾
- #### `AddRange`
用于添加一批元素到当前列表的末尾
- #### `Remove`
用于删除一个元素，通过元素本身的引用来删除
- #### `RemoveAt`
用于删除一个元素，通过索引值来删除
- #### `RemoveRange`
用于删除一批元素，通过指定开始的索引和删除的数量来删除
- #### `Insert`
用于添加一个元素到指定位置，列表后面的元素依次往后移动
- #### `InsertRange`
用于从指定位置开始添加一批元素，列表后面的元素依次往后移动
- #### `Clear`
用于清除现有所有的元素
- #### `Contains`
用来查找某个对象在不在列表之中
- #### `IsSynchronized`属性和`ArrayList.Synchronized`方法
`IsSynchronized`属性指示当前的`ArrayList`实例是否支持线程同步，而`ArrayList.Synchronized`静态方法则会返回一个`ArrayList`的线程同步的封装。
如果使用非线程同步的实例，那么在多线程访问的时候，需要自己手动调用`lock`来保持线程同步，例如：
```c#
ArrayList list = new ArrayList();
//...
lock( list.SyncRoot ) //当ArrayList为非线程包装的时候，SyncRoot属性其实就是它自己，
但是为了满足ICollection的SyncRoot定义，这里还是使用SyncRoot来保持源代码的规范性
{
list.Add( “Add a Item” );
}
```
如果使用`ArrayList.Synchronized`方法返回的实例，那么就不用考虑线程同步的问题，这个实例本身就是线程安全的，实际上`ArrayList`内部实现了一个保证线程同步的内部类，`ArrayList.Synchronized`返回的就是这个类的实例，它里面的每个属性都是用了`lock`关键字来保证线程同步。
但是，使用这个方法（`ArrayList.Synchronized`）并不能保证枚举的同步，例如，一个线程正在删除或添加集合项，而另一个线程同时进行枚举，这时枚举将会抛出异常。所以，在枚举的时候，你必须明确使用 `SyncRoot` 锁定这个集合。
`Hashtable`与`ArrayList`关于线程安全性的使用方法类似。
- #### `TrimSize`
这个方法用于将`ArrayList`固定到实际元素的大小，当动态数组元素确定不在添加的时候，可以调用这个方法来释放空余的内存。
- #### `ToArray`
这个方法把`ArrayList`的元素`Copy`到一个新的数组中。

### 1.3.3 基础使用
```C#
  ArrayList demoList = new ArrayList();
  for( int i=0;i<10;i++ ) {
    //给数组增加10个Int元素
    List.Add(i);  
  }

  //..程序做一些处理
  List.RemoveAt(5);//将第6个元素移除
  for( int i=0;i<3;i++ ){
     //再增加3个元素
  List.Add(i+20);  
  }

  Int32[] values = (Int32[])List.ToArray(typeof(Int32));//返回ArrayList包含的数组

  //清空当前list
  /*1*/
  demoList.Clear();
  /*2*/
  demoList.RemoveRange(0, demoList.Count);
  
  //第一种遍历 ArrayList 对象的方法
  foreach(object o in al)
  {
  Console.Write(o.ToString()+" ");
  }
  //第二种遍历 ArrayList 对象的方法
  IEnumerator ie=al.GetEnumerator();
  while(ie.MoveNext())
  {
  Console.Write(ie.Curret.ToString()+" ");
  }
  //第三种遍历 ArrayList 对象的方法
  我忘记了,好象是 利用 ArrayList对象的一个属性,它返回一此对象中的元素个数.
  然后在利用索引
  for(int i=0;i<Count;i++)
  {
  Console.Write(al.ToString()+" ");
  }
```
