# 手势识别
手势识别将低级别事件处理的代码转换成高级的行为动作，它们是附加在视图上的允许视图像控制器那样做出做出响应动作的对象。手势识别通过阐释触摸的动作来判断其是否能根据特定的手势动作而做出相应的响应，比如滑动、捏放或转动。如果它们识别出一个指定的手势，将会把信息发送给目标对象。目标对象是我们通常所说的视图的视图控制器，如图1-1所示对手势做出响应。

图1-1与视图关联的手势识别
![](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/Art/gestureRecognizer_2x.png)
## 使用手势识别来简化事件处理
UIKit框架提供了预定义的手势识别，用来检测常见的手势。需要的时候最好是使用预定义的手势识别，因为这会减少你自己书写的代码量。此外，使用预定义的标准的手势识别而不是自己定义的可以确保你的应用程序按照用户的期望做出行为动作。
如果你希望你的应用程序来识别特定的手势，比如勾型或者漩涡状运动，你可以自定义手势识别。为了学习怎样设计和实现自定义的手势识别，请参阅[Creating a Custom Gesture Recognizer](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/GestureRecognizer_basics/GestureRecognizer_basics.html#//apple_ref/doc/uid/TP40009541-CH2-SW44)
### 内置的手势识别来识别常见的手势
当你设计应用程序的时候，考虑你要使用什么手势识别。然后对于每个手势，确定是否在下表1-1中预定义的手势识别中。

表1-1UIKit框架中的手势识别

| 手势 | UIKit类 |
| -----|:----:|
| 敲击（任意次数的敲击）    | [UITapGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITapGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UITapGestureRecognizer)    |
| 捏放（用来放大缩小视图）    |  [UIPinchGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPinchGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UIPinchGestureRecognizer)   |
| g    | h    |