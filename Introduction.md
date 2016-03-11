#关于iOS的事件处理
用户用很多种方式操作他们的iOS设备，比如触摸屏幕或摇动设备。iOS感知到用户是在什么时候如何操作硬件设备的，并且将这个信息传递给你的应用程序，应用程序响应事件的方式越自然和直观，用户体验就越吸引人。
![](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/Art/events_to_app_2x.png)
# At a Glance
事件是将用户操作告知应用程序。在iOS中，事件可以采取多种形式：多点触摸事件，移动事件以及用于控制多媒体的事件。事件的最后一个类型被称为遥控事件，因为它可以从外部附件中产生。
## UIKit使应用程序检测手势变得容易
iOS应用识别出触摸动作的组合并用直观的方式回应给用户，比如通过放大屏幕内容来响应捏放的手势，通过滚动屏幕内容来响应滑动的手势。事实上，一些常见的手势是内置在UIkit中的，比如，[UIControl](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIControl_Class/index.html#//apple_ref/occ/cl/UIControl)的子类，如[UIButton](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIButton_Class/index.html#//apple_ref/occ/cl/UIButton)和[UISlider](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UISlider_Class/index.html#//apple_ref/occ/cl/UISlider)，对一些特定的手势做出响应——button响应点击事件，slider响应滑动事件。配置了这些控件之后，当这些触摸事件发生时，它们会将产生的动作信息传递给目标对象。你同样也可以通过手势识别对视图使用target-action的机制。当你将手势识别添加到一个视图上时，整个视图就像被控制了一样，它会响应你所做的任何手势。
手势识别为复杂的事件处理逻辑提供了更高级别的抽象。在你的应用中实现触摸事件的处理，手势识别是首选的方式，因为它功能强大，可重复使用并且适应性强。你可以使用内置的手势识别并且自定义它的行为，或者你可以创建新的手势识别来识别一个新的手势。
## 事件需要沿着一个特定的路径去找到一个对象来处理它
当iOS识别了一个事件之后，它会将这个事件传给看起来和处理这个事件最相关的那个初始对象，比如触摸事件和视图相关联。如果初始对象不能处理这个事件，iOS会继续在更大的对象范围内传递这个事件，直到找到一个对象足够解决这个对象。这些对象的序列被称为响应链，并且因为iOS是沿着这条链传递事件，所以它也将响应事件的任务传递下去。这种设计模式使得事件处理更具合作性和灵活性。
## UIEvent可以封装触摸、摇动或者远程控制事件
许多事件是UIKit中的[UIEvent](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIEvent_Class/index.html#//apple_ref/occ/cl/UIEvent)类的实例。一个UIEvent对象包含了应用程序使用这个事件的信息来决定如何响应这个事件。当一个用户行为发生，比如当手指触摸屏幕并在表面划动，iOS将不断的向应用程序发送事件对象来进行处理。每一个事件对象都有一个类型———触摸，摇动或远程控制——和一个subtype。
## 当用户触摸屏幕视图时应用程序接收到多点触摸事件
根据你的应用程序，UIKit进行控制并且手势识别对于应用程序的触摸事件处理已经足够。即使你的应用程序有自定义的视图，你可以使用手势识别。作为一个经验法则，当应用程序响应触摸事件和视图本身紧密结合起来的时候，你可以自己定义触摸事件的处理，比如通过触摸来绘制。在这些情况下，你需要负责低级别事件的处理，你可以实现触控的方法，并用这些方法你来分析原始的触摸事件并做出相应的反应。
## 当用户移动设备时应用程序接收动作事件
动作事件提供设备位置，方向和运动的有关信息。通过相应动作事件，你可以向应用程序添加微小的但是强大的功能，加速度计和陀螺仪的数据可以让你监测到设备的倾斜、旋转和摇晃状态。动作事件有着不同的形式并且你可以用不同的框架来处理。当用户摇动设备，UIKit中向应用程序提供了一个的UIEvent对象。如果你希望你的应用程序接收高速率、连续的加速计和陀螺仪的数据，使用Core Motion框架。
## 当用户操纵多媒体控制的时应用程序接收远程控制事件
iOS的控制层和外部附件向应用程序发送远程控制事件，这些事件允许用户控制音频和视频，比如头戴式耳机来调节音量。处理多媒体遥控事件，使你的应用程序能够响应这些类型的命令。
# 前提条件
本文假定您熟悉：
* iOS应用开发的基本概念
* 创建应用程序的用户界面的不同方面
* 视图和视图控制器的工作原理以及如何定义它们
如果你对这些不熟悉，那么请开始阅读Start Developing iOS Apps Toda，然后，请务必阅读[View Programming Guide for iOS](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/ViewPG_iPhoneOS/Introduction/Introduction.html#//apple_ref/doc/uid/TP40009503)或者[View Controller Programming Guide for iOS](https://developer.apple.com/library/ios/featuredarticles/ViewControllerPGforiPhoneOS/index.html#//apple_ref/doc/uid/TP40007457)，或者两者都读。
# 请参阅
以同样的方式，iOS设备提供触摸和设备运动的数据，大多数iOS设备具有GPS和指南针的功能，这些生成的低级的数据你的应用程序可能会感兴趣。[Location and Maps Programming Guide](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/LocationAwarenessPG/Introduction/Introduction.html#//apple_ref/doc/uid/TP40009497)将讨论如何接收和处理位置数据。
对于先进的手势识别技术，比如平滑的曲线并施加一个低通过的过滤器，参看：[WWDC 2012: Building Advanced Gesture Recognizers](https://developer.apple.com/videos/wwdc/2012/?id=233)。
许多iOS Reference Library中的参考示例代码使用了手势识别和事件处理。这其中有以下项目：
* [Simple Gesture Recognizers](https://developer.apple.com/library/ios/samplecode/SimpleGestureRecognizers/Introduction/Intro.html#//apple_ref/doc/uid/DTS40009460)是理解手势识别的一个很好的起点。这个应用程序演示了如何识别敲击，轻扫，和旋转手势，应用程序通过在触摸位置显示动画图像来响应每个手势。
* [Handling Touches Using Responder Methods and Gesture Recognizers](https://developer.apple.com/library/ios/samplecode/Touches/Introduction/Intro.html#//apple_ref/doc/uid/DTS40007435)包含了演示如何处理多点触摸来拖动屏幕周围的方形的两个项目。一个是使用手势识别，另一个是使用自定义的触摸事件处理。第二个版本对于理解触摸时期的操作比较有用，因为当触摸发生时屏幕上正显示当前的触摸响应。
* [MoveMe](https://developer.apple.com/library/ios/samplecode/MoveMe/Introduction/Intro.html#//apple_ref/doc/uid/DTS40007315)展示了如何用动画视图来响应触摸事件。检测此示例项目，以便进一步了解自定义事件处理。