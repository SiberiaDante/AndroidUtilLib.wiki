
### SDActivityManagerUtil Activity管理工具类
```
addActivity(Activity activity):向栈中添加一个Activity
removeActivity(Activity activity):移除栈中的某一个Activity
removeAndFinishActivity(Activity activity):移除栈中的某一个Activity并销毁
currentActivity():获取栈顶/当前的Activity
removeCurrentActivity():移除栈顶/当前的Activity
removeAndFinishCurrentActivity():移除栈顶的Activity并销毁
finishAllActivity():结束栈中所有的Activity
appExit():退出应用程序
```

### SDActivityUtil Activity相关工具类
```
isActivityRunning(Activity activity):判断Activity是否在运行
isActivityExists(@NonNull String packageName, @NonNull String activityName):判断Activity是否存在
getLauncherActivity(String packageName):    获取应用的启动 activity
```

### SDAppUtil 获取应用/手机信息、判断应用是否安装，卸载/安装APP，手机网络面板设置等
```
getPackageName():   获取APP包名
getAppName():   获取App名称
getAppName(String packageName): 获取App名称
getAppVersionName():    获取App版本名
getAppVersionName(Context context): 获取App版本名
getAppVersionName(String packageName):  获取App版本名
getAppVersionCode():    获取App版本号
getAppVersionCode(Context context): 获取App版本号
getAppVersionCode(String packageName):  获取App版本号
``` 