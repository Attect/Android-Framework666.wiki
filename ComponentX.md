# ComponentX 组件X 

基于安卓的Activity、Fragment，抽象出组件层，可以为你轻松实现一个Activity+无数Fragment组成的App（笑）

开发中我们使用Fragment做局部界面切换，但我们也可以使用Fragment进行全屏幕布局。使用Fragment全屏幕布局有一个好处，就是它不太需要关心Activity的状态，无论这个Activity是普通的Activity，还是一个浮动的Activity，亦或是处于分屏状态，Fragment均不需要关心，可以无缝放置到各类型的Activity中。

此框架提供的ComponentX结构，可以实现类似Spring IOC的效果，但差得也比较远但用起来也还不错（差哪？没写注解扫描）。

你可以只写几个特定的Activity，剩下的业务功能全部在Fragment实现。特定的Activity例如：启动Activyt、主屏幕Activity、浮动Activty、文档模式Activty

Fragment实现ComponetX后，ComponentX只需要知道一个字符串tag即创建新的Fragment实例并放入其中。这对于动态功能菜单入口来说是相当的有用。



## 基本结构

**ComponentXContainer**：组件容器，接口。会根据tag获得Fragment新实例或复用，并传递初始参数。Activity和Fragment均可实现此接口。

**ComponentX**：组件，接口。可以获知容器的一些状态，例如是否需要自己来处理屏幕安全距离、是否需要显示返回箭头等状态。除此之外，只需要关心自己的业务逻辑。由Fragment实现。

**NavigatedComponentX**：导航中间组件，抽象类，实现组件接口。此组件为虚组件，它不负责也不应该实现业务逻辑，作为组件容器与Android Navigation中的各个容器进行连接的中间组件。如果你使用Android Navigation的Graph进行各个组件间的导航，导航中间组件将作为实际加入容器的组件，并创建NavHostFragment载入你的Graph，传递参数给你的host。

**ComponetXProvider**：组件提供器，接口。对外提供组件的一些基本信息，例如：基本颜色、名称、tag、图标，以及提供一个方法供组件容器获取新实例。通常由对应组件的伴生类实现（Kotlin下），也可以在别的类实现。

**ComponentXMap**：组件地图，单例。组件容器从此根据tag获得组件提供器，组件提供器也需要在被需要前被组件地图所标记，否则将返回一个NotFound组件进行友好提示。

ArgumentX：组件参数，接口。用于约束和规范传递参数给由Fragment实现的组件。



## 默认实现

框架中默认实现了一些东西，让一些效果开箱即用。

**ContainerXActivity**：一个Activity实现的组件容器。

**FragmentX**：实现组件接口。

**ComponentXExplorer**：自带组件，提供一个完整界面，显示所有已被标记的组件列表，点击某一项即会调用ContainerXActivity.startActivity进行组件启动。

**NotFoundComponentX**：自带组件，如果意外传递了一个未被标记的tag给组件容器，组件容器将会显示此组件进行友好的组件缺失提示。



## 快速上手

简要的代码实例带你入门

以下为分步简略代码，你也可以直接阅读Demo代码：[NormalComponent](https://github.com/Attect/Android-Framework666/blob/master/app/src/main/java/studio/attect/framework666/demo/fragment/NormalComponent.kt)

### 第一步

实现一个ComponentX组件，只需要继承FragmentX，剩下的和普通Frgment一模一样

```Kotlin
class HelloComponent:FragmentX(){
		override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        return inflater.inflate(R.layout.component_hello, container, false)
    }
}
```

### 第二步

实现组件提供器

在HelloComponent中书写伴生类内容（Java另外弄个类）

```kotlin
compaion object : ComponentXProvider{
    
	override fun getTag(): String = "hello_component" //这里设定tag
    
	override fun getIcon(context: Context?): Drawable? {    
    	//这里返回一个Drawable作为图标
        return null
	}
    
	override fun getName(context: Context?): String {    
        //这里返一个字符串作为名称
    	context?.let {        
        	return context.getString(R.string.hello_component_title)   
    	}    
    	return "Hello组件"
	}
    
	override fun getColor(context: Context?): Int? = null //这里设定颜色，int为颜色值
    
	override fun newInstance(): ComponentX = HelloComponent() //此方法返回一个组件实例
}
```

### 第三步

在组件地图中标记组件提供器

```kotlin
ComponentXMap.mark(RecyclerViewComponent.Companion)
```

你最好在Application中的onCreate方法做这步操作，它并不会消耗你的App启动速度。当然，在需要的时候再做这一步也是可以的，你只要保证在下面一步操作之前。

### 第四步

通过容器装载组件并展示给用户

你需要一个上下文context

```kotlin
ContainerXActivity.startActivity(context,HelloComponent.getTag())
```

### 搞定！



## 高级使用

#### ContainerXActivity

提供四种start方式

```kotlin
fun startActivity(context: Context, tag: String)
fun startActivity(context: Context, tag: String, argument: ArgumentX?)
fun startActivityForResult(fragment: Fragment, tag: String, argument: ArgumentX?, requestCode: Int = Int.MIN_VALUE)
fun startActivityForResult(activity: Activity, tag: String, argument: ArgumentX?, requestCode: Int = Int.MIN_VALUE)
```

主要是参数传递和结果返回的差别



也提供返回一个PendingIntent

```kotlin
fun getPendingIntent(context: Context, tag: String, argument: ArgumentX? = null, action: String? = null, requestCode: Int = System.currentTimeMillis().toInt()): PendingIntent
```

这对于在桌面微件（窗口小部件）和从通知中启动一个组件来说相当的有用。



有些时候你需要再次继承ContainerXActivity，但上面这些方法在伴生类中不会被继承，怎么办呢？

你只需要这么做：

```kotlin
ContainerXActivity.runtimeContainerClass = MyContainer::class.java
```

PS:最好在Application的init{}中做此操作

之后所有默认的ContainerXActivity调用都会切换为你的实现。



#### ComponentX

获得容器

```kotlin
fun getContainerX(): ContainerX?
```

但因为组件X本身就是一个Fragment，因此它不一定在一个容器中而是通过别的途径直接使用。因此此方法返回null时则为其它方式使用。

获得容器后，你可以直接

- 知晓是否应该显示返回箭头
- 知晓是否应该处理屏幕安全距离
- 传递结果给容器

注意，除了Activity，Fragment甚至View都可以实现容器，如果你获取了容器对象后做强制转换，请注意类型安全。



#### NavigatedComponentX

使用此项请确保你熟知 [安卓导航(Android Navigation)](https://developer.android.google.cn/guide/navigation)

你可以在[导航图表](https://developer.android.google.cn/guide/navigation/navigation-design-graph)中使用组件X作为任意一个目的地或入口，并且设定导航以及过度效果等。

但导航图标最终是由NavHostFragment进行管理的，我们需要将其组件X化，详细请见源码[NavigatedComponentX](https://github.com/Attect/Android-Framework666/blob/master/framework666/src/main/java/studio/attect/framework666/compomentX/NavigatedComponentX.kt)

关于组件X化逻辑内部已经写好了，并且安排了一些特殊方法公容器传递参数到正确的Fragment上。

你只需要继承NavigatedComponentX，实现navMapXmlId()方法，返回导航图表的资源id即可，之后即可将此类交给容器处理。

注意：NavigatedComponentX只是为了将NavHostFragment进行组件X化，作为一个中间层，你的业务逻辑代码应该在导航图表的host目的地中开始处理，而不是在NavigatedComponentX的实现类中书写。