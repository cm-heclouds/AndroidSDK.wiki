# 1 配置开发环境

<a name="1.1"></a>
## 1.1 SDK集成

SDK及Sample使用Android Studio开发，所以使用Android Studio的开发者可以按照以下方式进行集成：

1.集成源码

- 直接Clone项目代码，将`onenet-sdk`模块导入到自己的项目中
- 在application module的`build.gradle`文件中添加对SDK的依赖，如下图所示

![](https://github.com/cm-heclouds/AndroidSDK/wiki/img/1/1.png)

2.导入库文件

3.jcenter方式集成

<a name="1.2"></a>
## 1.2 设置AndroidManifest.xml

- 声明权限

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

- 设置APP-KEY

在application标签中加入

```xml
<meta-data
    android:name="com.chinamobile.iot.onenet.APP-KEY"
    android:value="APP-KEY"/>
```

其中value的值为OneNET开发者中心创建的产品apikey

![](https://github.com/cm-heclouds/AndroidSDK/wiki/img/1/2.png)

- 设置SDK访问的服务器地址

OneNET默认的API服务器地址为`api.heclouds.com`，但是有些移动的省公司使用了自己的服务器，所以SDK的API地址做成了可配置的，需要在application标签中加入

```xml
<meta-data
    android:name="com.chinamobile.iot.onenet.HOST"
    android:value="API url"/>
```

<a name="1.3"></a>
## 1.3 初始化

SDK在使用相应的API前需要进行初始化工作，需要在应用自定义的Application中增加如下代码

```java
@Override
public void onCreate() {
    super.onCreate();
    OneNetApi.init(this, true);
}
```