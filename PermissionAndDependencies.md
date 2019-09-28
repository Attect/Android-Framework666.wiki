# 权限与依赖

框架的一些功能需要配置Android权限。

站在巨人的肩膀上也因此需要配置依赖。

此处更新有延迟，具体请看源码中的对应文件

## 权限

框架的[清单文件](https://github.com/Attect/Android-Framework666/blob/master/framework666/src/main/AndroidManifest.xml)会带上必要的权限申请申明。以下为默认申请的权限

- 控制震动



## 依赖

框架中部分实现依赖其它项目。如果你采用源码导入方式使用此框架，你需要同时导入框架所用到的所有依赖（否则打包失败）。如果你采用AAR方式打包导入，则依赖及其版本都是可选的。

框架的依赖都在[framework666Dependencies.gradle](https://github.com/Attect/Android-Framework666/blob/master/framework666Dependencies.gradle)中配置

- StaticViewModelStore：负责全局可观察数据管理，例如框架中的信号传递等功能使用
- Sneaker：UI顶部醒目提示
- Kotlin相关依赖：语法相关
- AndroidX：Google提供的扩展与兼容包
- ConstraintLayout：约束布局
- Material：Material风格
- Lifecycle：生命周期，用于数据观察以及数据保持
- EasyPermission：Google提供的用于方便弹出对话框像用户请求特殊权限的包
- Navigation Fragment：安卓导航，用于支持ComponentX在导航中的情况
- Gson：支持内部类的json字符串序列化、反序列化工具，主要用于Test中与MessagePack做对比
- MessagePack：二进制数据打包，用于DataXOffice序列化、反序列化操作