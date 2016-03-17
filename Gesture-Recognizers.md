# 手势识别
手势识别将低级别事件处理的代码转换成高级的行为动作，它们是你连接到视图的各种对象。手势识别通过阐释触摸的动作来判断其是否能根据特定的手势动作而做出相应的响应，比如滑动、捏放或转动。如果它们识别出一个指定的手势，将会把信息发送给目标对象。目标对象是我们通常所说的视图的视图控制器，如图1-1所示对手势做出响应。

图1-1与视图关联的手势识别
![](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/Art/gestureRecognizer_2x.png)
## 使用手势识别来简化事件处理
UIKit框架提供了预定义的手势识别，用来检测常见的手势。需要的时候最好是使用预定义的手势识别，因为这会减少你自己书写的代码量。此外，使用预定义的标准的手势识别而不是自己定义的可以确保你的应用程序按照用户的期望做出行为动作。
如果你希望你的应用程序来识别特定的手势，比如勾型或者漩涡状运动，你可以自定义手势识别。为了学习怎样设计和实现自定义的手势识别，请参阅[Creating a Custom Gesture Recognizer](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/GestureRecognizer_basics/GestureRecognizer_basics.html#//apple_ref/doc/uid/TP40009541-CH2-SW44)
### 内置手势识别来识别常见的手势
当你设计应用程序的时候，考虑你要使用什么手势识别。然后对于每个手势，确定是否在下表1-1中预定义的手势识别中。

表1-1UIKit框架中的手势识别

| 手势 | UIKit类 |
| -----|:----:|
| 敲击（任意次数的敲击）    | [UITapGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITapGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UITapGestureRecognizer)    |
| 捏放（用来放大缩小视图）    |  [UIPinchGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPinchGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UIPinchGestureRecognizer)   |
| 平移或拖动    | [UIPanGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPanGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UIPanGestureRecognizer)    |
|滑动（向任何方向）|[UISwipeGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UISwipeGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UISwipeGestureRecognizer)|
|旋转（手指向相反方向移动）|[UIRotationGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIRotateGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UIRotationGestureRecognizer)|
|长按（也叫点击并按住）|[UILongPressGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UILongPressGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UILongPressGestureRecognizer)|

你的应用程序应该只用用户期望的方式来响应这些手势，例如，捏放手势用来放大和缩小而点击则是选择某个东西。有关如何正确的使用手势的准则，请参阅Apps Respond to Gestures, Not Clicks。
### 将手势识别关联到一个视图
每一个手势识别都只和一个视图有关，与此相反，一个视图可以和多个手势识别关联，因为单一的视图应该要能对许多不同的手势做出响应。对于一个发生在特定视图上的手势，你必须将手势识别关联到那个视图上。当用户触摸该视图的时候，手势识别将在视图对象之前接收到该触摸发生的信息。最终，手势识别将代表视图对这个触摸动作做出响应。
### 手势触发操作消息
当一个手势识别识别出其特定的手势后，它给它的目标发送一个操作动作消息。如果要想创建一个手势识别，你需要初始化一个目标和操作动作。
### 离散和连续手势
手势是离散的或连续的。一个离散手势，比如点击，只发生一次。一个连续手势，比如捏放，发生持续一段时间。对于离散的手势，手势识别将给目标发送一个单一的操作动作消息。对于连续的手势，手势识别将保持发送操作动作消息给目标直到多点触摸序列结束，如图1-2。

图1-2 离散和连续手势
![](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/Art/discrete_vs_continuous_2x.png)
## 用手势识别来响应事件
你需要做三件事来将一个内置的手势识别添加到应用程序：

1. 创建并配置一个手势识别实例。
   步骤包括分配一个目标，操作以及有时候分配手势指定的各种属性（比如numberOfTapsRequired）。
2. 把手势识别连接到一个视图。
3. 实现处理手势的操作方法。

### 使用界面生成器（Interface Builder）来添加一个手势识别到应用程序
在Xcode的界面生成器中，添加手势识别到应用程序跟你添加任何对象到用户界面是一个样的————就是从对象库中拖拉手势识别到一个视图中。当你完成该操作后，手势识别将自动连接到那个视图。你可以检查手势识别被连接到了哪个视图，并且如果有必要，你可以在nib文件中更改该连接。
当你创建完手势识别对象后，你需要创建并连接一个操作方法。任何时候手势识别识别手势的时候都将调用该方法。但是如果你要在此操作方法之外引用手势识别，你还应该为手势识别创建并连接一个出口（outlet）变量。你的代码应该跟列表1-1相似。

列表1-1 用界面生成器添加一个手势识别到应用程序
```swift
@interface APLGestureRecognizerViewController ()
@property (nonatomic, strong) IBOutlet UITapGestureRecognizer *tapRecognizer;
@end
 
@implementation
- (IBAction)displayGestureForTapRecognizer:(UITapGestureRecognizer *)recognizer
     // Will implement method later...
}
@end
```
###通过程序添加一个手势识别
你可以通过分配和初始化一个具体的[UIGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UIGestureRecognizer)子类实例来创建一个手势识别，比如[UIPinchGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPinchGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UIPinchGestureRecognizer)。当初始化完手势识别时，指定一个目标对象和一个操作选择器，正如列表1-2中所示，通常目标对象就是视图的控制器。
如果你通过程序创建了一个手势识别，你需要调用[addGestureRecognizer：](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIView_Class/index.html#//apple_ref/occ/instm/UIView/addGestureRecognizer:)方法来把它连接到视图。列表1-2创建了一个单个敲击手势识别，指定识别该手势需要一个敲击，然后把手势识别对象连接到一个视图。通常，你在视图控制器的[viewDidLoad](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/instm/UIViewController/viewDidLoad)方法里创建手势识别，如列表1-2所示。

列表1-2 通过程序创建一个单一的敲击的手势识别
```swift
- (void)viewDidLoad {
     [super viewDidLoad];
 
     // Create and initialize a tap gesture
     UITapGestureRecognizer *tapRecognizer = [[UITapGestureRecognizer alloc]
          initWithTarget:self action:@selector(respondToTapGesture:)];
 
     // Specify that the gesture must be a single tap
     tapRecognizer.numberOfTapsRequired = 1;
 
     // Add the tap gesture recognizer to the view
     [self.view addGestureRecognizer:tapRecognizer];
 
     // Do any additional setup after loading the view, typically from a nib
}

```
### 响应离散手势
当你创建一个手势识别时，你把该手势识别连接到一个操作方法。使用该操作方法来响应手势识别的手势。列表1-3提供了一个响应一个离散手势的例子。当用户敲击了带有手势识别的视图时，视图控制器显示一个图像视图表示“敲击”动作发生。showGestureForTapRecognizer:方法决定了视图中手势的位置，该位置从手势识别的[locationInView:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/locationInView:)特性中获取，然后在该位置显示图片。
注意：之后的3段代码来自[Simple Gesture Recognizers ](https://developer.apple.com/library/ios/samplecode/SimpleGestureRecognizers/Introduction/Intro.html#//apple_ref/doc/uid/DTS40009460)样本代码工程，你可以查看它以获得更多的上下文。

列表1-3 处理一个双击手势
```swift
- (IBAction)showGestureForTapRecognizer:(UITapGestureRecognizer *)recognizer {
       // Get the location of the gesture
      CGPoint location = [recognizer locationInView:self.view];
 
       // Display an image view at that location
      [self drawImageForGestureRecognizer:recognizer atPoint:location];
 
       // Animate the image view so that it fades out
      [UIView animateWithDuration:0.5 animations:^{
           self.imageView.alpha = 0.0;
      }];
}
```
每个手势识别都有它自己的特性集，比如列表1-4中，showGestureForSwipeRecognizer:方法使用滑动手势识别方向属性来决定用户是向左轻扫还是向右。然后它使用该值来让图像从滑动方向淡出。

列表1-4 响应一个向左或向右轻扫的手势
```swift
// Respond to a swipe gesture
- (IBAction)showGestureForSwipeRecognizer:(UISwipeGestureRecognizer *)recognizer {
       // Get the location of the gesture
       CGPoint location = [recognizer locationInView:self.view];
 
       // Display an image view at that location
       [self drawImageForGestureRecognizer:recognizer atPoint:location];
 
       // If gesture is a left swipe, specify an end location
       // to the left of the current location
       if (recognizer.direction == UISwipeGestureRecognizerDirectionLeft) {
            location.x -= 220.0;
       } else {
            location.x += 220.0;
       }
 
       // Animate the image view in the direction of the swipe as it fades out
       [UIView animateWithDuration:0.5 animations:^{
            self.imageView.alpha = 0.0;
            self.imageView.center = location;
       }];
}
```
### 响应连续手势
连续的手势允许应用程序在手势发生时响应。比如，用户可以在捏放的同时看到缩放的效果，或者允许用户拖动屏幕上的对象。
列表1-5以跟手势同样的旋转角度显示一个“Rotate”图片，并且当用户停止旋转时，以动画的形式让其在旋转回水平方向的同时淡出。当用户旋转他的手指时，持续调用showGestureForRotationRecognizer:方法直到两个手指离开。

列表1-5 响应一个旋转手势
```swift
// Respond to a rotation gesture
- (IBAction)showGestureForRotationRecognizer:(UIRotationGestureRecognizer *)recognizer {
       // Get the location of the gesture
       CGPoint location = [recognizer locationInView:self.view];
 
       // Set the rotation angle of the image view to
       // match the rotation of the gesture
       CGAffineTransform transform = CGAffineTransformMakeRotation([recognizer rotation]);
       self.imageView.transform = transform;
 
       // Display an image view at that location
       [self drawImageForGestureRecognizer:recognizer atPoint:location];
 
      // If the gesture has ended or is canceled, begin the animation
      // back to horizontal and fade out
      if (([recognizer state] == UIGestureRecognizerStateEnded) || ([recognizer state] == UIGestureRecognizerStateCancelled)) {
           [UIView animateWithDuration:0.5 animations:^{
                self.imageView.alpha = 0.0;
                self.imageView.transform = CGAffineTransformIdentity;
           }];
      }
 
}
```
每次调用该方法时，图片都在drawImageForGestureRecognizer:方法中被设置为不透明。当手势完成时，图片在animateWithDuration:方法中被设置为透明。showGestureForRotationRecognizer:方法通过检查手势识别的状态来判断手势识别是否完成。关于这些状态的更多信息，请看[Gesture Recognizers Operate in a Finite State Machine](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/GestureRecognizer_basics/GestureRecognizer_basics.html#//apple_ref/doc/uid/TP40009541-CH2-SW22)。
## 如何定义手势识别的交互
通常情况下，当你把手势识别添加到应用程序的时候，你需要了解你想要你的识别之间如何交互，或者跟应用程序的其他触摸事件处理代码如何发生交互。想要完成这些，你首先需要理解更多点关于手势识别如何工作的知识。
### 手势识别在一个有限状态机里操作
手势识别以一种预定义的方式从一个状态过渡到另一个状态。对于每种状态都可以根据它们遇到的特定条件过渡到几种可能的未来的状态之一。确切的状态机根据手势识别是离散的或是连续的，正如图1-3中所示。所有的手势识别在一个可能的状态（[UIGestureRecognizerStatePossible](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/c/econst/UIGestureRecognizerStatePossible)）中开始，它们分析接收到的任何多点触摸序列，并且在分析过程中识别手势成功或者识别一个手势失败。识别手势失败意味着手势识别过渡到失败状态（[UIGestureRecognizerStateFailed](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/c/econst/UIGestureRecognizerStateFailed)）。

图1-3 手势识别的状态机
![](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/Art/gr_state_transitions_2x.png)
当一个离散手势识别出它的手势，手势识从可能状态过渡到被识别状态（[UIGestureRecognizerStateRecognized](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/c/econst/UIGestureRecognizerStateRecognized)），然后完成识别过程。
对于连续手势，当第一次被识别时，手势识别从可能状态开始（[UIGestureRecognizerStateBegan](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/c/econst/UIGestureRecognizerStateBegan)）转变。然后它从开始状态过渡到改变状态（[UIGestureRecognizerStateChanged](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/c/econst/UIGestureRecognizerStateChanged)），当手势发生时又从改变状态到改变状态。当用户的最后一个手指从视图上离开，手势识别过渡到结束状态（[UIGestureRecognizerStateEnded](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/c/econst/UIGestureRecognizerStateEnded)），识别完成。注意最终状态是识别完成状态的一个别名。
如果一个连续手势不再符合预期的转变，那么它将从改变状态过渡到取消状态（[UIGestureRecognizerStateCancelled](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/c/econst/UIGestureRecognizerStateCancelled)）。
当每一个手势识别状态改变时，手势识别将向其目标发送一个操作消息，除非它过渡到失败或者取消状态。然而，一个离散手势识别只在它从可能状态过渡到被识别状态时才发送一个单个的操作消息给目标。一个连续手势识别在状态发生改变时发送多个操作消息。
当一个手势识别到底被识别（或结束）状态时，它把状态重置为可能状态，把状态重置为可能状态不会触发一个操作消息。
### 跟其他手势识别发生交互
一个视图可以连接多个手势识别，使用视图的手势识别特性来确定视图都连接了哪些手势识别。你还可以分别使用[addGestureRecognizer:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIView_Class/index.html#//apple_ref/occ/instm/UIView/addGestureRecognizer:)和[removeGestureRecognizer:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIView_Class/index.html#//apple_ref/occ/instm/UIView/removeGestureRecognizer:)方法添加和删除视图上的手势识别来动态改变视图如何处理手势。
当视图带有多个手势识别时，你可能想要改变处于竞争地位的手势识别时如何接收和分析触摸事件。默认情况下，没有设置哪个手势识别首先接收到第一个触摸事件，因此每次触摸都可以以不同的顺序传送给手势识别。你可以重写该默认行为来：
* 指定一个手势识别应该比另一个手势识别有限分析某个触摸事件。
* 允许两个手势识别来同时操作。
* 阻止某个手势识别分析某个触摸事件。
使用[UIGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UIGestureRecognizer)类方法，委托方法，以及其子类来影响这些行为。

### 为两个手势识别声明一个特定的顺序
想象一下，你要识别一个快速滑动（swipe）和一个慢速拖动（pan）手势，你想要用这两个手术触发不同的操作。默认情况下，当用户尝试快速滑动（swipe）时，该手势会被理解为一个慢速拖动（pan）的手势。这是因为快速滑动swipe（一个离散手势）在满足各种必要条件被理解为一个快速滑动swipe之前，首先满足了慢速拖动pan（一个连续手势）手势的各种必要条件。
要想视图同时识别快速滑动（swipe）和慢速拖动（pan）的手势，你要快速滑动（swipe）手势识别在慢速拖动（pan）手势识别之前来分析触摸事件。如果快速滑动（swipe）手势识别已经确定某个触摸式一个swipe，那么慢速拖动（pan）手势识别就没有必要再去分析该触摸事件。如果快速滑动（swipe）手势识别确定该触摸事件不是一个swipe，它过渡到了失败状态，然后慢速拖动（pan）手势识别才开始分析该触摸事件。
你可以通过调用手势识别的[requireGestureRecognizerToFail:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/requireGestureRecognizerToFail:)方法来说明两个手势识别之间这种类型的关系，如列表1-6所示。在该列表中，两个手势识别都被连接到了相同的视图上。

列表1-6 慢速拖动（pan）手势识别要求快速滑动（swipe）手势识别到达失败状态
```swift
- (void)viewDidLoad {
       [super viewDidLoad];
       // Do any additional setup after loading the view, typically from a nib
       [self.panRecognizer requireGestureRecognizerToFail:self.swipeRecognizer];
}
```
requireGestureRecognizerToFail:方法给接受者发送了一个消息，并且指定了一些其他手势识别，它们必须在接收识别开始工作之前进入到失败状态。当它等待其它手势识别过渡到失败状态期间，接收识别始终处于可能（Possible）状态。如果其他手势识别失败了，接收识别开始分析触摸事件并移动到下个状态。换句话说，如果其它手势识别过渡到被识别或者开始识别状态，接收识别就过渡到失败状态。关于状态过渡的更多信息，请查阅[Gesture Recognizers Operate in a Finite State Machine](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/GestureRecognizer_basics/GestureRecognizer_basics.html#//apple_ref/doc/uid/TP40009541-CH2-SW22)。
注意：如果你的应用程序可以同时识别单击和双击，并且你的单击手势识别不要求双击手势识别处于失败状态，那么即使是用户双击时，你也因该期待在双击操作之前接收单击操作。该行为是有意设计的，因为最好的用户体验通常需要开启多种类型的操作。
如果你想要这两种操作不兼容，你的单击识别必须要求双击识别进入失败状态，然而，这样你的单击操作会之后用户的输入，因为单击识别会等到双击识别失败后才开始识别。
### 阻止手势识别分析触摸事件
你可以通过添加一个委托对象到手势识别来改变手势识别的行为。[UIGestureRecognizerDelegate](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizerDelegate_Protocol/index.html#//apple_ref/occ/intf/UIGestureRecognizerDelegate)协议提供了一组方法来阻止手势识别来分析触摸事件。你可以选择使用协议中的[gestureRecognizer:shouldReceiveTouch:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizerDelegate_Protocol/index.html#//apple_ref/occ/intfm/UIGestureRecognizerDelegate/gestureRecognizer:shouldReceiveTouch:)方法和[gestureRecognizerShouldBegin:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizerDelegate_Protocol/index.html#//apple_ref/occ/intfm/UIGestureRecognizerDelegate/gestureRecognizerShouldBegin:)方法中的一个来使用。
当一个触摸事件开始时，如果你可以立即确定手势识别是否应该考虑该触摸，使用[gestureRecognizer:shouldReceiveTouch:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizerDelegate_Protocol/index.html#//apple_ref/occ/intfm/UIGestureRecognizerDelegate/gestureRecognizer:shouldReceiveTouch:)方法来实现，每次有新触摸时都调用该方法。阻止手势识别注意到一个触摸事件的发生，返回NO，默认值是YES，该方法不改变手势识别的状态。
列表1-7使用[gestureRecognizer:shouldReceiveTouch:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizerDelegate_Protocol/index.html#//apple_ref/occ/intfm/UIGestureRecognizerDelegate/gestureRecognizer:shouldReceiveTouch:)这个委托方法来组织手势识别来接收到来自一个自定义子视图中发生的触摸。当一个触摸事件发生时，[gestureRecognizer:shouldReceiveTouch:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizerDelegate_Protocol/index.html#//apple_ref/occ/intfm/UIGestureRecognizerDelegate/gestureRecognizer:shouldReceiveTouch:)方法被调用，它用来确定用户是否自定义了视图，如果自定义了，将阻止手势识别接收触摸事件。

列表1-7 阻止手势识别接收触摸事件
```swift
- (void)viewDidLoad {
    [super viewDidLoad];
    // Add the delegate to the tap gesture recognizer
    self.tapGestureRecognizer.delegate = self;
}
 
// Implement the UIGestureRecognizerDelegate method
-(BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer shouldReceiveTouch:(UITouch *)touch {
    // Determine if the touch is inside the custom subview
    if ([touch view] == self.customSubview){
        // If it is, prevent all of the delegate's gesture recognizers
        // from receiving the touch
        return NO;
    }
    return YES;
}
```
如果你需要在确定手势识别是否应该分析一个触摸事件之前一直等待，使用[gestureRecognizerShouldBegin:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizerDelegate_Protocol/index.html#//apple_ref/occ/intfm/UIGestureRecognizerDelegate/gestureRecognizerShouldBegin:)委托方法。通常来说，如果你有一个UIView或UIControl子类并带有跟手势识别冲突的自定义触摸事件处理，你可以使用该方法。返回NO使得手势识别立刻进入失败状态，以允许其他触摸处理来处理。当手势识别想要过渡到可能（Possible）状态以外的状态时，如果手势识别将阻止一个视图或控件接收一个触摸事件，该方法被调用。
如果你的视图或者视图控制器不能成为手势识别委托，你可以使用UIView的[gestureRecognizerShouldBegin:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIView_Class/index.html#//apple_ref/occ/instm/UIView/gestureRecognizerShouldBegin:)方法，该方法的签名和实现是一样的。
### 开启同时使用的手势识别
默认情况下，两个手势识别不能同时识别它们的不同手势，但是，假设你想让用户可以同时捏放并旋转一个视图，你需要改变默认行为，你可以通过调用[gestureRecognizer:shouldRecognizeSimultaneouslyWithGestureRecognizer:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizerDelegate_Protocol/index.html#//apple_ref/occ/intfm/UIGestureRecognizerDelegate/gestureRecognizer:shouldRecognizeSimultaneouslyWithGestureRecognizer:)方法来实现。该方法是[ UIGestureRecognizerDelegate](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizerDelegate_Protocol/index.html#//apple_ref/occ/intf/UIGestureRecognizerDelegate)协议的一个可选方法。当一个手势识别的手势分析可能阻碍另一个手势识别识别它的手势可以调用这个方法，反之亦然。该方法默认返回NO，当你想让两个手势识别同时分析它们的手势时，返回YES。
注意：你只在一个手势识别需要开启同时识别功能时才需要实现一个委托并返回YES，然而，它还意味着返回NO并不一定阻止同时识别功能，因为其他手势识别的委托可能发那会了YES。
### 给两个手势识别指定一个单向关系
如果你想要控制两个手势识别是如何交互的，但是你需要指定一个单向关系，你可以重写[canPreventGestureRecognizer:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/canPreventGestureRecognizer:)或[canBePreventedByGestureRecognizer:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/canBePreventedByGestureRecognizer:)子类方法并返回NO（默认为YES）。比如，如果你想用一个旋转手势阻止一个捏放手势，但是你又不想捏放手势阻止一个旋转手势，你可以用如下语句指定:

`[rotationGestureRecognizer canPreventGestureRecognizer:pinchGestureRecognizer];`

同时，重写旋转手势别的子类方法来返回NO，更多管理如何子类化UIGestureRecognizer的信息，请参阅[Creating a Custom Gesture Recognizer](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/GestureRecognizer_basics/GestureRecognizer_basics.html#//apple_ref/doc/uid/TP40009541-CH2-SW44)。
如果没有手势需要阻止另外手势，使用[gestureRecognizer:shouldRecognizeSimultaneouslyWithGestureRecognizer:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizerDelegate_Protocol/index.html#//apple_ref/occ/intfm/UIGestureRecognizerDelegate/gestureRecognizer:shouldRecognizeSimultaneouslyWithGestureRecognizer:)，它在[Permitting Simultaneous Gesture Recognition](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/GestureRecognizer_basics/GestureRecognizer_basics.html#//apple_ref/doc/uid/TP40009541-CH2-SW30)里面描述。默认情况下，捏放手势阻止旋转手势，或者旋转手势阻止捏放手势，因为两个手势不能同时被识别。
### 跟其他的用户界面控件交互
在iOS 6.0 或以后的版本中，默认控件操作方法阻止重复手势识别的行为。比如，一个按钮的默认操作是一个单击。如果你有一个单击手势识别绑定到了一个按钮的父视图上，然后用户点击该按钮，最后按钮的操作方法接收触摸事件而不是手势识别。它只用于手势识别跟一个控件的默认操作重复时，包括：
* 单个手指在[UIButton](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIButton_Class/index.html#//apple_ref/occ/cl/UIButton)，[UISwitch](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UISwitch_Class/index.html#//apple_ref/occ/cl/UISwitch)，[UIStepper](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIStepper_Class/index.html#//apple_ref/occ/cl/UIStepper)，[UISegmentedControl](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UISegmentedControl_Class/index.html#//apple_ref/occ/cl/UISegmentedControl)和[UIPageControl](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIPageControl_Class/index.html#//apple_ref/occ/cl/UIPageControl)上的单击。
* 单个手势在[UISlider](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UISlider_Class/index.html#//apple_ref/occ/cl/UISlider)上的快速滑动（swipe），轻扫方向跟slider平行。
* 单个手指在[UISwitch](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UISwitch_Class/index.html#//apple_ref/occ/cl/UISwitch)控件上的慢速拖动（pan）手势，方向跟switch平行。
如果你有一个这些控件的自定义子类，你想要改变其默认操作，把手势识别直接连接到控件而不是连接到其父视图。然后，手势识别首先接收到触摸事件。像往常一样，请确保你已经阅读了[iOS Human Interface Guidelines](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/index.html#//apple_ref/doc/uid/TP40006556)文档以确保你的应用程序提供了一个直观的用户体验，特别是当你重写一个标准控件的默认行为时。

## 手势识别解释原始触摸事件
目前为止，你已经学习了关于手势以及应用程序如何识别并响应它们。然而，要想创建一个自定义手势识别或想控制手势识别如何跟视图的触摸事件处理相交互，你需要更具体地思考触摸和事件的方方面面。
### 一个事件包含了当前多点触控序列的所有触控
在iOS中，一个触摸是一个手指在屏幕上的显示或运动。一个手势有一个或多个触摸，它由[UITouch](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITouch_Class/index.html#//apple_ref/occ/cl/UITouch)对象表示。比如，一个捏闭（pinch-close）手势有两个触摸————两个手指在屏幕上从相反方向朝着彼此移动。
一个事件包含一个多点触摸序列的所有触摸。一个多点触摸序列以一个手指触摸屏幕开始，以最后一个手指离开屏幕结束。当一个手指移动时，iOS将事件发送给触摸对象。一个多点触摸事件由[UIEventTypeTouches](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIEvent_Class/index.html#//apple_ref/c/econst/UIEventTypeTouches)类型的[UIEvent](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIEvent_Class/index.html#//apple_ref/occ/cl/UIEvent)对象表示。
每个触摸对象只跟踪一个手指，并且只在触摸序列期间跟踪。在序列期间，UIKit跟踪手指并且更新触摸对象的各种属性。这些属性包括触摸阶段它在视图中的位置，它的前一个位置，以及它的时间戳。
触摸阶段表明一个触摸何时开始，它是移动还是静止的，以及它何时结束————当手指不在触摸屏幕的时间。正如图1-4所示，应用程序在任何触摸的每个阶段之间接收事件对象。

图1-4 一个多点触摸序列和触摸阶段![](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/Art/event_touch_time_2x.png)
注意：手指没有鼠标点击精确，当用户触摸屏幕时，接触的区域实际上是椭圆的，并且会比用户期待的位置稍微偏低。该接触面会根据手指的尺寸和方向，手指使用时的压力，哪根手指以及其他因素的不同而发生改变。底层多点触摸系统会替你分析该信息并计算一个点击点，因此你不需要自己写代码来实现它。
### 应用程序在触摸处理方法中接收触摸事件
在一个多点触摸序列期间，应用程序在新触摸事件发生或者给出的触摸阶段发生改变时发送这些信息，他调用以下方法：
* [touchesBegan:withEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIResponder_Class/index.html#//apple_ref/occ/instm/UIResponder/touchesBegan:withEvent:)方法，当一个或多个手指触摸屏幕时调用。
* [touchesMoved:withEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIResponder_Class/index.html#//apple_ref/occ/instm/UIResponder/touchesMoved:withEvent:)方法，当一个或多个手势移动时调用。
* [touchesEnded:withEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIResponder_Class/index.html#//apple_ref/occ/instm/UIResponder/touchesEnded:withEvent:)方法，当一个或多个手指离开屏幕时调用。
* [touchesCancelled:withEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIResponder_Class/index.html#//apple_ref/occ/instm/UIResponder/touchesCancelled:withEvent:)方法，当触摸序列被系统事件取消时调用，比如有一个来电。
每个方法都跟一个触摸阶段相关联，比如，touchesBegan:withEvent:方法跟[UITouchPhaseBegan](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITouch_Class/index.html#//apple_ref/c/econst/UITouchPhaseBegan)方法相关联。触摸对象阶段被存储在其[phase](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITouch_Class/index.html#//apple_ref/occ/instp/UITouch/phase)属性里。

注意： 这些方法跟手势识别状态没有关联，比如UIGestureRecognizerStateBegan 和 UIGestureRecognizerStateEnded等。手势识别器状态严格表示手势识别器自身的阶段，不表示正在被识别的触摸对象阶段。
## 调节触摸事件到视图的传递
有时你可能需要在手势识别之前接收到一个触摸事件。但是在你可以改变触摸到视图的传递路径之前，你需要理解其默认行为。在简单情况下，当一个触摸发生时，触摸对象从UIApplication对象传递到UIWindow对象。然后，窗口首先把触摸事件发送给与触摸发生的视图上相关联的任何手势识别器，而不是先发送给视图对象自身。

图1-5 触摸事件的默认传递路径
![](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/Art/path_of_touches_2x.png)
### 手势识别首先识别一个触摸事件
窗口把触摸对象延迟传递给视图，遮掩给手势识别就可以先分析触摸事件。延迟期间，如果手势识别识别出了一个触摸手势，然后窗口就绝不会再把触摸对象传递给视图，并且还取消任何先前传递给视图的任何触摸对象，这些触摸对象都是被识别序列的一部分。
例如，如果你有一个手势识别用来识别一个离散的手势，该手势要求一个双手指的触摸，该触摸就会被解释为两个单独的触摸对象。当触摸发生时，触摸对象从应用程序对象传递到触摸发生视图的窗口对象，然后发生以下序列，请看图1-6.

图1-6 触摸消息序列
![](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/Art/recognize_touch_2x.png)

1. 窗口在开始（Began）阶段发送两个触摸对象————通过[touchesBegan:withEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/touchesBegan:withEvent:)方法给手势识别。手势识别还不能识别该手势，因此它的状态时可能（Possible）状态，窗口发送这些同样的触摸事件给手势识别相关的视图。
2. 窗口在移动（Moved）阶段发送两个触摸对象————通过[touchesMoved:withEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/touchesMoved:withEvent:)方法给手势识别。识别器仍然不能检测该手势，状态还是处于可能（Possible）状态，窗口然后发送这些触摸事件到相关联的视图。
3. 窗口在结束（Ended）阶段发送一个触摸对象————通过[touchesEnded:withEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/touchesEnded:withEvent:)方法给手势识别。虽然该触摸对象对于手势来说信息还不够，但是窗口还是把该对象扣住（withhold）不发送给视图。
4. 窗口在结束（Ended）阶段发送另一个触摸对象。手势识别是可以识别出该手势的，因此把该状态设置为被识别（Recongnized）状态，就在第一个操作信息被发送之前，视图调用[touchesCancelled:withEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIResponder_Class/index.html#//apple_ref/occ/instm/UIResponder/touchesCancelled:withEvent:)方法来使先前在开始（Began）和移动（Moved）阶段发送的触摸对象无效，触摸事件在结束(Ended)阶段被取消。

现在假设手势识别在最后一步确定它正在分析的多点触摸序列不是它的手势，它把状态设置为[UIGestureRecognizerStateFailed](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/c/econst/UIGestureRecognizerStateFailed)，然后窗口在结束（Ended）阶段发送这两个触摸对象给其相关联的视图————通过[touchesEnded:withEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIResponder_Class/index.html#//apple_ref/occ/instm/UIResponder/touchesEnded:withEvent:)消息。
一个连续手势的手势识别遵循一个相似的序列，除了它更有可能在触摸对象到达结束（Ended）阶段之前就识别出它的手势，一旦识别出它的手势，它把状态设置为[UIGestureRecognizerStateBegan](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/c/econst/UIGestureRecognizerStateBegan)（而不是被识别（Recongnized）状态）。窗口把多点触摸序列中的所有子序列触摸对象发送给手势识别器，而不是发送到相关联的视图。
### 影响到视图的各个触摸额传递
你可以改变[UIGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UIGestureRecognizer)特性的几个值来改变默认传递路径，让它们以特定的方式传递。如果你改变这些默认的特性值，一下行为将发生变化：
* delaysTouchesBegan（默认为NO）————正常情况下，窗口在开始（Began）和移动（Moved）阶段把触摸对象发送给视图和手势识别器。把delaysTouchesBegan设置为YES，使得窗口不会在开始（Began）阶段把触摸对象发送给视图。这确保当手势识别识别出这个手势后，没有把部分触摸事件传递给相关联的视图。当你设置这个属性的时候，请小心，因为它可能使你的界面反应看起来迟钝。
这个设置提供了类似[delaysContentTouches](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIScrollView_Class/index.html#//apple_ref/occ/instp/UIScrollView/delaysContentTouches)在UIScrollView上的行为。在这种情况下，当滚动在开始触摸不久后发生，滚动视图对象的子视图不会接收到此触摸，所以并没有视觉反馈（visual feedback）。
* delaysTouchesEnded（默认为YES）————当该特性值被设置为YES时，它确保视图不会完成一个动作，而该动作是手势可能想在稍后取消的。当一个手势识别器正在分析一个触摸事件时，窗口不会在结束（Ended）阶段把触摸对象传递给相关联的视图，如果一个手势识别器识别出它的手势，则触摸对象被取消。如果手势识别器没有识别出它的手势，窗口通过一个touchesEnded:withEvent:消息把这些对象传递给视图。设置该特性为NO，允许视图和手势识别器可以同时在结束（Ended）阶段分析触摸对象。
例如，设想一个视图有一个点击的手势识别器，它要求双击，然后用户双击了该视图。把特性值设置为YES之后，视图获得touchesBegan:withEvent:, touchesBegan:withEvent:,touchesCancelled:withEvent:,和touchesCancelled:withEvent:，它表示在touchesBegan:withEvent:消息中，视图可以识别一个双击。
如果一个手势识别器检测不到一个不属于该手势的触摸，它可以把该触摸直接传递给它的视图，要想实现它，手势识别需要对自己调用[ignoreTouch:forEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/ignoreTouch:forEvent:)方法，它在触摸对象中传递。
## 创建一个自定义的手势识别器
要想实现一个自定义手势识别器，首先在Xcode里创建[UIGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UIGestureRecognizer)的子类，然后在子类的头文件中加入以下import指令。

`#import <UIKit/UIGestureRecognizerSubclass.h>`
下一步，从UIGestureRecognizerSubclass.h中拷贝以下方法声明到你的头文件，这些是你在子类中需要重写的方法。
```swift
- (void)reset;
- (void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event;
- (void)touchesMoved:(NSSet *)touches withEvent:(UIEvent *)event;
- (void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event;
- (void)touchesCancelled:(NSSet *)touches withEvent:(UIEvent *)event;
```
这些方法跟早先在[An App Receives Touches in the Touch-Handling Methods](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/GestureRecognizer_basics/GestureRecognizer_basics.html#//apple_ref/doc/uid/TP40009541-CH2-SW38)中所描述的相关触摸事件处理有完全相同的签名和行为。在所有这些需要重写的方法中，你必须调用父类的实现，及时该方法有一个null实现。
注意： UIGestureRecognizerSubclass.h中的[state](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/state)特性目前是readwrite状态而不是readonly状态，就跟它在UIGestureRecognizer.h中一样，你的子类可以通过给特性分配[UIGestureRecognizerState](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/c/tdef/UIGestureRecognizerState)常量来改变其状态。
### 为自定义的手势识别实现触摸事件处理方法
一个自定义的手势识别实现的核心是四个方法：[touchesBegan:withEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/touchesBegan:withEvent:)，[touchesMoved:withEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/touchesMoved:withEvent:)，[touchesEnded:withEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/touchesEnded:withEvent:)和[touchesCancelled:withEvent:](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/touchesCancelled:withEvent:)。在这些方法中，你通过设置一个手势识别器的状态，把低级别的触摸事件解析为手势识别。列表1-8创建了一个离散单击勾选（checkmark）手势识别器，它记录了手势的中心点————即勾的上升开始点————这样客户就可以获取这个值。
该例子只有一个简单的单一视图，但是大多的应用程序都有多个视图。一般来说你应该把触摸位置转换为屏幕的坐标系，这样你就可以正确的识别出跨越多个视图的手势。

列表1-8 实现一个勾（checkmark）的手势识别
```swift
#import <UIKit/UIGestureRecognizerSubclass.h>
 
// Implemented in your custom subclass
- (void)touchesBegan:(NSSet *)touches withEvent:(UIEvent *)event {
    [super touchesBegan:touches withEvent:event];
    if ([touches count] != 1) {
        self.state = UIGestureRecognizerStateFailed;
        return;
    }
}
 
- (void)touchesMoved:(NSSet *)touches withEvent:(UIEvent *)event {
    [super touchesMoved:touches withEvent:event];
    if (self.state == UIGestureRecognizerStateFailed) return;
    UIWindow *win = [self.view window];
    CGPoint nowPoint = [touches.anyObject locationInView:win];
    CGPoint nowPoint = [touches.anyObject locationInView:self.view];
    CGPoint prevPoint = [touches.anyObject previousLocationInView:self.view];
 
    // strokeUp is a property
    if (!self.strokeUp) {
        // On downstroke, both x and y increase in positive direction
        if (nowPoint.x >= prevPoint.x && nowPoint.y >= prevPoint.y) {
            self.midPoint = nowPoint;
            // Upstroke has increasing x value but decreasing y value
        } else if (nowPoint.x >= prevPoint.x && nowPoint.y <= prevPoint.y) {
            self.strokeUp = YES;
        } else {
            self.state = UIGestureRecognizerStateFailed;
        }
    }
}
 
- (void)touchesEnded:(NSSet *)touches withEvent:(UIEvent *)event {
    [super touchesEnded:touches withEvent:event];
    if ((self.state == UIGestureRecognizerStatePossible) && self.strokeUp) {
        self.state = UIGestureRecognizerStateRecognized;
    }
}
 
- (void)touchesCancelled:(NSSet *)touches withEvent:(UIEvent *)event {
    [super touchesCancelled:touches withEvent:event];
    self.midPoint = CGPointZero;
    self.strokeUp = NO;
    self.state = UIGestureRecognizerStateFailed;
}
```
离散手势和连续手势的状态过渡是不一样的，正如在[Gesture Recognizers Operate in a Finite State Machine](https://developer.apple.com/library/ios/documentation/EventHandling/Conceptual/EventHandlingiPhoneOS/GestureRecognizer_basics/GestureRecognizer_basics.html#//apple_ref/doc/uid/TP40009541-CH2-SW22)中描述的那样。当你创建一个自定义的手势识别时，你通过给它分配响应的状态来表明它是离散手势或连续手势。比如，列表1-8中的勾选（checkmark）手势识别，它不会把状态设置为开始（Began）或者过渡（Changed）状态，因为它是离散手势。
当你子类化一个手势识别时，最重要的事情是正确的设置手势识别器的状态（[state](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/state)）。为了手势识别的像预期那样交互，iOS需要了解一个手势识别的状态。比如,如果你想要实现同时识别或者要求一个手势识别失败，iOS需要了解手势识别的当前状态。
关于创建自定义手势识别的更多信息，请参阅[WWDC 2012: Building Advanced Gesture Recognizers](https://developer.apple.com/videos/wwdc/2012/?id=233)。
### 重置手势识别的状态
如果你的手势识别过渡到被识别（Recongnized），结束（Ended），取消（Canceled）或者失败（Failed）状态，[UIGestureRecognizer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/cl/UIGestureRecognizer)类刚好在手势识别过渡回可能（Possible）状态前调用[reset](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIGestureRecognizer_Class/index.html#//apple_ref/occ/instm/UIGestureRecognizer/reset)方法。
实现reset方法来重置任何内部状态，这样你的手势识别器能准备进行识别手势的一个新的尝试，正如列表1-9所示。当手势识别从方法返回后，它将不再接收任何正在进行的触摸事件的更新。

列表1-9 重置一个手势识别
```swift
- (void)reset {
    [super reset];
    self.midPoint = CGPointZero;
    self.strokeUp = NO;
}
```