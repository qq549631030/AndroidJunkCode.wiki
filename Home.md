### 使用方法
根目录的build.gradle中：

```
buildscript {
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath "com.github.qq549631030:android-junk-code:x.x.x" //x.x.x换成最新的插件版本号
    }
}
```

app目录的build.gradle模块中：

```groovy
apply plugin: 'com.android.application'
apply plugin: 'android-junk-code'

androidJunkCode {
    variantConfig {
        release {
            //注意：这里的release是变体名称，如果没有设置productFlavors就是buildType名称，如果有设置productFlavors就是flavor+buildType，例如（freeRelease、proRelease）
            packageBase = "cn.hx.plugin.ui"  //生成java类根包名
            packageCount = 30 //生成包数量
            activityCountPerPackage = 3 //每个包下生成Activity类数量
            excludeActivityJavaFile = false
            //是否排除生成Activity的Java文件,默认false(layout和写入AndroidManifest.xml还会执行)，主要用于处理类似神策全埋点编译过慢问题
            otherCountPerPackage = 50  //每个包下生成其它类的数量
            methodCountPerClass = 20  //每个类下生成方法数量
            resPrefix = "junk_"  //生成的layout、drawable、string等资源名前缀
            drawableCount = 300  //生成drawable资源数量
            stringCount = 300  //生成string数量
        }
    }
}
```
**注：从1.3.1开始本库已经上传到Gradle Plugin Portal 可直接这样使用**

根目录的build.gradle中：
```groovy
plugins {
    //插件id和前面mavenCentral的不一样
    //开头是io.github不是com.github
    id "io.github.qq549631030.android-junk-code" version "x.x.x" apply false
}
```
app目录的build.gradle模块中：
```groovy
plugins {
    id "io.github.qq549631030.android-junk-code"
}

androidJunkCode {
    variantConfig {
        release {
            //...
        }
    }
}
```


如果有多个变体共用一个配置可以这样做

```groovy
androidJunkCode {
    def config = {
        packageBase = "cn.hx.plugin.ui"
        packageCount = 30
        activityCountPerPackage = 3
        excludeActivityJavaFile = false
        otherCountPerPackage = 50
        methodCountPerClass = 20
        resPrefix = "junk_"
        drawableCount = 300
        stringCount = 300
    }
    variantConfig {
        //注意：这里的debug,release为变体名称，如果没有设置productFlavors就是buildType名称，如果有设置productFlavors就是flavor+buildType，例如（freeRelease、proRelease）
        debug config
        release config
    }
}
```

如果APP开启了混淆，1.3.1之前的版本需要在混淆文件里配置 (1.3.1之后不需要，插件会自动加入)

```
#cn.hx.plugin.ui为前面配置的packageBase
-keep class cn.hx.plugin.ui.** {*;}
```

### 打包方式

执行配置变体的打包命令：assembleXXX（XXX是你配置的变体，如：assembleRelease、assembleFreeRelease）

### 生成文件所在目录

*AGP 7.4.0以前*
build/generated/source/junk  

*AGP 7.4.0 - 8.11.X（XXX是你配置的变体首字母大写，如：Release、FreeRelease）*  
build/generated/java/generateXXXJunkCode   
build/generated/res/generateXXXJunkCode   
build/generated/source/junk/XXX/AndroidManifest.xml  
build/generated/source/junk/XXX/proguard-rules.pro  

*AGP 8.12.0 以后
build/generated/source/junk  

### 自定义
如果不想用插件默认生成的代码，也可以自定义  
[1、自定义（部分）](https://github.com/qq549631030/AndroidJunkCode/wiki/1.%E8%87%AA%E5%AE%9A%E4%B9%89(%E9%83%A8%E5%88%86))  
[2、自定义（完全）](https://github.com/qq549631030/AndroidJunkCode/wiki/2.%E8%87%AA%E5%AE%9A%E4%B9%89(%E5%AE%8C%E5%85%A8))