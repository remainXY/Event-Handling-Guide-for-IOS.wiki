# 多点触摸事件
通常情况下，你可以使用UIKit中的标准控制和手势识别来处理几乎所有的触摸事件。手势识别允许你将触摸发生的动作和识别分开。在某些情况下，你想要在你的应用程序做一些事情——比如通过触摸进行绘图，分离触摸识别和触摸的结果进行处理没有任何好处。如果视图的内容和触摸本身密切相关，那么你可以直接处理这个事件。当用户触摸了视图，你会收到一个触摸事件，基于属性对事件进行分析，之后做出响应的反应。
## 创建UIResponder的子类
你的应用程序要实现自定义的触摸事件处理，首先要创建一个responder类的子类，这个子类可以是下列中的任何一个：

| 手势 | UIKit类 |
| -----|:----:|
|子类|你为什么会选择这个子类作为你的第一响应者|
|[UIView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIView_Class/index.html#//apple_ref/occ/cl/UIView)|选择UIView子类，实现自定义绘制视图|
|[UIViewController](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/cl/UIViewController)|选择UIViewController，如果你还需要处理其他类型的事件，比如摇动事件|
|[UIControl](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIControl_Class/index.html#//apple_ref/occ/cl/UIControl)|UIControl子类，实现自定义的控件触摸行为|
|[UIApplication](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIApplication_Class/index.html#//apple_ref/occ/cl/UIApplication)和[UIWindow](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIWindow_Class/index.html#//apple_ref/occ/cl/UIWindow)|这是罕见的，因为通常是不继承UIApplication类和UIWindow类的|


