#Swift 访问权限
- **open** `Swfit3新增` 类在module外可以被继承；方法可以被override
- **public** 类在module外只能被访问，不能被继承；方法不能被override
```swift
/// ModuleA:

// 这个类在ModuleA的范围外是不能被继承的，只能被访问
public class NonSubclassableParentClass {

    public func foo() {}

    // 这是错误的写法，因为class已经不能被继承，
    // 所以他的方法的访问权限不能大于类的访问权限
    open func bar() {}

    // final的含义保持不变
    public final func baz() {}
}

// 在ModuleA的范围外可以被继承
open class SubclassableParentClass {
    // 这个属性在ModuleA的范围外不能被override
    public var size : Int

    // 这个方法在ModuleA的范围外不能被override
    public func foo() {}

    // 这个方法在任何地方都可以被override
    open func bar() {}

    ///final的含义保持不变
    public final func baz() {}
}

/// final的含义保持不变
public final class FinalClass { }
```
```swift
/// ModuleB:

import ModuleA

// 这个写法是错误的，编译会失败
// 因为NonSubclassableParentClass类访问权限标记的是public，只能被访问不能被继承
class SubclassA : NonSubclassableParentClass { }

// 这样写法可以通过，因为SubclassableParentClass访问权限为 `open`.
class SubclassB : SubclassableParentClass {

    // 这样写也会编译失败
    // 因为这个方法在SubclassableParentClass 中的权限为public，不是`open'.
    override func foo() { }

    // 这个方法因为在SubclassableParentClass中标记为open，所以可以这样写
    // 这里不需要再声明为open，因为这个类是internal的
    override func bar() { }
}

open class SubclassC : SubclassableParentClass {
    // 这种写法会编译失败，因为这个类已经标记为open
    // 这个方法override是一个open的方法，则也需要表明访问权限
    override func bar() { } 
}

open class SubclassD : SubclassableParentClass {
    // 正确的写法，方法也需要标记为open
    open override func bar() { }    
}

open class SubclassE : SubclassableParentClass {
    // 也可以显式的指出这个方法不能在被override
    public final override func bar() { }    
}
```
- **internal** 定义module内的任意source file，一般用到定义一个app的framework内部的structure 
- **fileprivate** `Swift3新增` 文件内私有。
	- 为啥添加这个关键字？3之前，private对于是真正的私有还是文件内私有这个语义不是很清楚，如果想声明真正的私有，需要这个类和结构体在单独的一个文件内，否则会出现一个文件内依然可以访问到情况。如下extension所示，fileprivate的出现弥补了这个缺陷。
```swift
Class User {
	private var name = "private Name"
}
extention User {
	var accessPrivate: String {
		return name
	}
}
```
		
- priavte 真正的私有


` final标记的任何地方都不可以override`
