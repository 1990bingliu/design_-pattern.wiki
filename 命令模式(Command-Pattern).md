## 官方解释
命令模式（Command Pattern）是一种数据驱动的设计模式，它属于行为型模式。请求以命令的形式包裹在对象中，并传给调用对象。调用对象寻找可以处理该命令的合适的对象，并把该命令传给相应的对象，该对象执行命令。

使用场景：认为是命令的地方都可以使用命令模式，比如： 1、GUI 中每一个按钮都是一条命令。 2、模拟 CMD。

命令模式把一个请求或操作封装到一个对象中。命令模式允许系统使用不同的请求把客户端参数化，对请求排队或记录请求日志，可以提供命令的撤销和恢复功能。命令模式是对命令的封装。命令模式把发出命令的责任和执行命令的责任分割开，委派给不同的对象。每一个命令都是一个操作：请求的一方发出请求要求执行一个操作，接收的一方收到请求，并执行操作。命令模式允许请求的一方和接收的一方独立开来，使得请求的一方不必知道接收请求的一方的接口，更不必知道请求是怎么被接收的，以及操作是否被执行，何时被执行，以及是怎么被执行的。

## 个人理解及笔记
### 一句话理解命令模式
将命令封装为统一接口的对象
### 命令模式的实现
- 1个order接口
- 1个请求类型，啥东西？ 特定的order只能作用于特定的类的吧，人的order不可能对猪吧。所以一类order只能作用于特定的类，那么这个请求类型就是承载这些order的。
- n个order实现类。显然，每个实现的order类，都应该与请求类型相关吧。 order只是命令的封装，实际上是调用了请求类型的具体操作，即命令调用命令接收收者相应操作。
- 命令的调用者类。命令需要有人来调用吧，为啥不是在代码里直接调用命令接收者的方法呢，说来话长看后面？

### 疑问笔记
- 1.order与请求类型有关，那为啥是order里定义请求类型变量，而不是请求类型里定义一堆order呢？
- 2.为啥单独需要一个命令的调用者呢？
- 3.如果我这样设计，一个请求类型里，定义多个order方法,直接调用命令的接收执行者有什么问题吗？
```
问题3：
命令模式是把命令的 “行为请求者”与“行为实现者”进行解耦， 为什么要解耦呢？
解耦之后，用户可以不用知道 命令是如何执行的，什么时候执行的，也不必知道命令是怎么下达到执行者处的。

```


## 其它解释
#### 命令模式涉及到5个角色
1. 客户（Client）角色：创建了一个具体命令（ConcreteCommand）对象并确定其接收者
2. 命令（Command）角色：声明了一个给所有具体命令类的抽象接口。这是一个抽象角色，通常由一个Java接口或抽象类实现
3. 具体命令（ConcreteCommand）角色：定义一个接收者和行为之间的弱耦合，实现 execute()方法，负责调用接收者的相应操作。execute()方法通常叫做执行方法。
4. 请求者角色（Invoker）：负责调用命令对象执行请求，相关的方法叫做行动方法
5. 接收者角色（Receiver）角色：负责具体实施和执行一个请求。任何一个类都可以成为接收者，实施和执行请求的方法叫做行动方法。


#### 在什么情况下应当使用命令模式？
1. 使用命令模式作为回呼在面向对象系统中的替代，“回呼”讲的便是先将一个函数登记上，然后在以后调用此函数
2. 需要在不同的时间指定请求，将请求排队。一个命令对象和原先的请求发出者可以有不同的生命期。换言之，原先的请求发出者可能已经不在的，而命令对象本身仍然是活动的。这时命令的接收者可以是本地的，也可以是网络的另外一个地址。命令对象可以在串形化之后传送到另外一台机器上。
3. 系统需要支持命令的撤消，命令对象可以所状态存储起来，等到客户端需要撤销命令所产生的效果时，可以调用undo()方法，把命令所产生的效果撤销掉。命令对象还可以提供redo()方法，以供客户端在需要时，再重新实施命令的效果。
4. 如果一个系统要将系统中所有的数据更新到日志里，以便在系统崩溃时，可以根据日志里读回所有的数据更新命令，重新调用execute()方法一条一条执行这些命令，从而恢复系统在崩溃前所做的数据更新。
5. 一个系统需要支持交易（transcation）.一个交易结构封装了一组数据更新命令。使用命令模式来实现交易结构可以使系统增加新的交易类型。



## 代码实现===========

1. Order接口
Order.java
```
Public interface Order {
   void excutue();
}
```

2. Receiver
Receiver.java
```
public Receiver {

  public void excuCopyStr() {
    System.out.println('具体的copy执行代码');
    //具体的copy执行代码
  }

  public void excuCutStr() {
    System.out.println('Cuting String');
    //具体的Cut执行代码
  }
}
```

3. copyStrOrder
CopyStrOrder.java
```
Public CopyStrOrder implements Order {
  private Invoker invoker;

  public CopyStrOrder(Invoker invoker) {
     this.invoker = invoker;
  }

  public void excutue() {
     this.invoker.excuCoptyStr();
  }
}
```
CutStrOrder.java
```
public CutStrOrder implements Order {
  private Invoker invoker;
  
  public CutStrOrder(Invoker invoker) {
    this.invoker = invoker;
  }

  public void excutue() {
    this.invoker.excuCutStr();
  }
}
```

4. Invoker类
Invoker.java
```
Public Invoker {
  private list<Order> orderQueue= new ArrayList<Order>();
  
  public void addOrder(Order order) {
    orderQueue.add(order);
  }
  
  public void startExceOder() {
    for (Order order : orderQueue) {
      order.excutue();
    }
  }
}
```

5. Client
Client.java
```
Public Client{
   public static void main(String[] args) {
     Recevier receiver = new Recevier();  //创建了一个命令的实际接受执行者
     CopyStrOrder copyOrder = new CopyStrOrder(receiver);   //创建了一条copy命令
     CutStrOrder cutOrder = new CutStrOrder(receiver);      //创建了一条cut命令
     
     Invoker invoker = new Inoker();  //创建命令请求者
     invoker.addOrder(copyOrder);     //添加请求一条命令
     invoker.addOrder(cutOrder);
     
     invoker.startExceOder();         //开始执行命令
  }
}

```