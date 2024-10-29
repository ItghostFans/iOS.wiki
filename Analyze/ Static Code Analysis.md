# 静态代码问题
### 1、@property (assign) NSObject *object;
#### 描述
非常容易引起以下崩溃。
```dump
Crash reason:  EXC_BAD_ACCESS / KERN_INVALID_ADDRESS
Crash address: 0x40e71d0
Process uptime: 71 seconds

Thread 0 (crashed)
 0  libobjc.A.dylib!objc_msgSend + 0x20
```
#### 解决方案
不知道啥时候开始Xcode的静态代码检查无法识别这种问题。可以通过以下正则进行搜索，然后避开基础类型的*对象，人为处理一下。
```expression
(\([ \t]*assign[ \t]*,|[ \t]*assign[ \t]*,|[ \t]*assign[ \t]*\))[a-zA-z0-9 ,\)]*\*
```
``` Objective-C
// 解决前
@property (assign) NSObject *object;
// 解决后
@property (strong) NSObject *object;
// Or
@property (weak) NSObject *object;
```