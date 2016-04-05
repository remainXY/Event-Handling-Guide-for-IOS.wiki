# 事件传递——响应链
当你设计应用程序的时候，你很可能需要动态的响应事件。例如：一个触摸事件可以发生在屏幕上的不同对象中，并且对于一个给定的事件你必须决定你想要哪个对象进行响应并了解对象要如何接收该事件。
当一个用户生成的对象发生时，UIKit创建了一个新的包含了处理该事件的所需信息的对象，然后把事件对象放在活动的应用程序的事件队列里。对于多个触摸事件，对象就是一组打包进UIEvent对象的触摸事件。对于动作事件，事件对象会根据你使用的不同框架和你所感兴趣的不同类型的动作事件而发生改变。
事件会沿着一条指定的路径传递直到遇到可以处理它的对象。首先，[UIApplication](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIApplication_Class/index.html#//apple_ref/occ/cl/UIApplication)对象从队列顶部获取一个事件并进行传递以便能处理这个事件。通常，它把事件传递给应用程序的关键窗口对象，该对象把事件传递给一个初始对象进行处理，这个初始对象取决于事件的类型。
* 触摸事件.对于触摸事件，窗口对象首先尝试将事件传递给事件发生的视图，那个视图被称为点击测试（hit-test）视图。寻找hit-test视图的过程被称作hit-testing，请参阅[Hit-Testing Returns the View Where a Touch Occurred](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/event_delivery_responder_chain/event_delivery_responder_chain.html#//apple_ref/doc/uid/TP40009541-CH4-SW4)
* 动作和远程控制事件.对于动作和远程控制事件，窗口对象把摇晃动作或者远程控制事件发送给第一响应者来处理。了解第一响应者请参阅[The Responder Chain Is Made Up of Responder Objects](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/event_delivery_responder_chain/event_delivery_responder_chain.html#//apple_ref/doc/uid/TP40009541-CH4-SW1)
这些事件路径的最终目标是找到一个对象可以处理和响应指定事件。因此，UIKit最先把事件传递给最适合处理该事件的对象。对于触摸事件，这个对象是点击测试（hit-test）视图，对于其他的事件，这个对象是第一响应者。之后的章节讲述了关于如何决定点击测试（hit-test）视图和第一响应者的对象的更多细节。
## Hit-Testing返回触摸事件发生的视图
iOS使用hit-testing来找到事件发生的视图。Hit-Testing包含了检查触摸事件是否发生在任何视图相关对象的范围内，如果是，则递归的检查所有视图的子视图。在视图层次中最底层的视图，如果它包含了触摸点，那么它就是hit-test视图。等iOS决定了hit-test视图，它把触摸事件传递给该视图进行处理。
