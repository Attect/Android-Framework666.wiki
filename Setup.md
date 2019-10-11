# 使用框架

要使用此框架，需要将其置入你的项目当中。有两种方法：直接导入源码、打包AAR后导入。

不提供成品AAR，因为使用的过程中你不可避免的要对框架进行改动，以及开发环境的升级，还需自行手动打包。

推荐使用AAR导入，可以忽略部分依赖。

## 方法一：直接导入源码

1. 将项目克隆至本地。

2. 在Android Studio中，Alt+F打开文件菜单→New→Import Module...。

3. 选择此框架源码目录。

4. 仅勾选framework666、sneaker、staticviewmodelstore、websocketservice。

5. 复制框架源码中的framework666Dependencies.gradle到你的项目目录中，如果有必要，请进行修改。

6. 修改你的项目的模块的build.gradle，在末尾添加：

   ```groovy
   apply from: "../framework666Dependencies.gradle"
   ```

   

完成。

此方法好处就是你可以随时修改框架源码并对开发实时生效。



## 方法二：AAR打包后导入

#### 第一次导入

1. 将项目克隆至本地后使用Android Studio打开或使用Android Studio直接导入本框架git仓库。如果有必要，处理一下环境不同导致的错误

2. 双击Shift键，输入**Gradle**选择**Action**中的**Gradle**，打开右侧的Gradle操作面板

3. 展开framework666→Tasks→other，右键**assemble**Release，选择弹出菜单的第一项（有绿色箭头图标）

4. 等待打包

5. 在源码目录framework666/build/outputs/aar/中可以找到**framework666-release.aar**

6. 转到你的项目，Alt+F打开文件菜单→New→New Module...

7. 在弹出的对话框中选择 Import .JAR/.AAR Package ，下一步

8. 在File name中点击右侧图标，选中之前打包出来的**framework666-release.aar**。Subproject name你可以按需要进行修改，点击Finish完成

9. 复制框架源码中的framework666Dependencies.gradle到你的项目目录中，如果有必要，请进行修改。

10. 修改你的项目的模块的build.gradle，在末尾添加：

    ```groovy
    apply from: "../framework666Dependencies.gradle"
    ```

    如果有必要，请进行修改。

11. sneaker、staticviewmodelstore、websocketservice这几个依赖，你可以按照方法一直接导入进来，也可以弄到具体项目源码使用和此处描述一样的步骤自行打包AAR



此方法首次导入步骤较多，但导入的内容较为间接，且不太至于拖慢Android Studio的运行及打包速度。



#### 框架变更后更新AAR

 直接复制新打包的AAR文件，到你的项目中替换已存在的AAR文件。如果涉及新增类和方法以及成员，你还需要Alt+F打开文件菜单→Invalidate Caches / Restart...→Invalidate and Restart 清空所有缓存并重启Android Studio。否则你可能会发现IDE没法正确提示新增类和方法以及成员的问题（但编译正常）