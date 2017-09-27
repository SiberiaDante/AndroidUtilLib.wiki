<h1>Util相关说明文档</h1>

* [SDActivityUtil](#sdactivityutil)
* [SDAppUtil](#sdapputil)
* [SDBitmapUtil](#sdbitmaputil)
* [SDCleanUtil](#sdclearutil)
* [SDCloseUtil](#sdcloseutil)
* [SDCrashHandlerUtil](#sdcrashhandlerutil)
* [SDDataUtil](#sddatautil)
* [SDDateUtil](#sddateutil)
* [SDEncryptUtil](#sdencryptutil)
* [SDFileUtil](#sdfileutil)
* [SDIntentUtil](#sdintentutil)
* [SDKeyboardUtil](#sdkeyboardutil)
* [SDLogUtil](#sdlogutil)
* [SDMathUtil](#sdmathutil)
* [SDNetworkUtil](#sdnetworkutil)
* [SDNumberUtil](#sdnumberutil)
* [SDPhoneUtil](#sdphoneutil)
* [SDProcessUtil](#sdprocessutil)
* [SDRegexUtil](#sdregexutil)
* [SDScreenUtil](#sdscreenutil)
* [SDShellUtil](#sdshellutil)
* [SDSnackBarUtil](#sdsnackbarutil)
* [SDSPUtil](#sdsputil)
* [SDStorageUtil](#sdstorageutil)
* [SDStringUtil](#sdstringutil)
* [SDToastUtil](#sdtoastutil)
* [SDTransitionUtil](#sdtransitionutil)

<h2 name="sdactivityutil" id="sdactivityutil">SDActivityUtil:页面工具类</h2>
<h2> <span id="sdactivityutil">SDActivityUtil:页面工具类</span></h2>

    <table>
        <tr>
            <th colspan="2">SDActivityUtil相关方法</th>
        </tr>
        <tr>
            <td>startBrowser(String url)</td>
            <td>通过浏览器打开一个链接</td>
        </tr>
        <tr>
            <td>startActivity(@NonNull final Class<?> cls)</td>
            <td>启动一个Activity</td>
        </tr>
        <tr>
            <td>startActivity(@NonNull final Class<?> cls,@NonNull final Bundle options)</td>
            <td>启动一个Activity</td>
        </tr>
        <tr>
            <td>startActivity(@NonNull final Activity activity,
                              @NonNull final Bundle extras,
                              @NonNull final String pkg,
                              @NonNull final String cls)</td>
            <td>启动一个Activity</td>
        </tr>
        <tr>
            <td>startActivity(@NonNull final Activity activity,
                              @NonNull final Bundle extras,
                              @NonNull final Class<?> cls,
                              @AnimRes final int enterAnim,
                              @AnimRes final int exitAnim)</td>
            <td>启动一个Activity</td>
        </tr>
        <tr>
            <td>isActivityExists(@Nullable String packageName, @Nullable String activityName)</td>
            <td>判断Activity是否存在</td>
        </tr>
        <tr>
            <td>getLauncherActivity(String packageName)</td>
            <td>获取包名为packageName的APP的启动Activity</td>
        </tr>
        <tr>
            <th colspan="2">startActivity()方法封装多种，包含设置Activity启动动画、关闭动画、页面传值等，具体请阅读源码</th>
        </tr>
    </table>

<h2 name="sdapputil" id="sdapputil">SDAppUtil</h2>
<h2> <span id="sdapputil">SDAppUtil</span></h2>

    <table>
        <tr>
            <th colspan="2">AppUtil</th>
        </tr>
        <tr>
            <td>getAppPackageName()</td>
            <td>获取应用包名</td>
        </tr>
        <tr>
            <td>isInstalledApp()</td>
            <td>判断该应用是否安装</td>
        </tr>
        <tr>
            <td>isInstalledApp(String packageName)</td>
            <td>判断应用是否安装</td>
        </tr>
        <tr>
            <td>getAppVersionName()</td>
            <td>获取App版本名</td>
        </tr>
        <tr>
            <td>getAppVersionName(String packageName)</td>
            <td>获取App版本名</td>
        </tr>
        <tr>
            <td>getAppVersionCode()</td>
            <td>获取App版本号</td>
        </tr>
        <tr>
            <td>getAppVersionCode(String packageName)</td>
            <td>获取App版本号</td>
        </tr>
        <tr>
            <td>getAndroidSystemVersion() </td>
            <td>获取安卓手机系统版本号</td>
        </tr>
        <tr>
            <td>getMobilePhoneTypeInfo()</td>
            <td>获取手机型号</td>
        </tr>
        <tr>
            <td>getDeviceId()</td>
            <td>Android Id设备Id</td>
        </tr>
        <tr>
            <td>getMobileAndAPPInfo()</td>
            <td>获取手机和应用信息(手机型号 +  Android系统版本+ App版本号)</td>
        </tr>
        <tr>
            <td>getAppInfo()</td>
            <td>获取App信息（名称，图标，包名，版本号，版本Code，是否系统应用）</td>
        </tr>
        <tr>
            <td>getAppInfo(String packageName)</td>
            <td>获取App信息（名称，图标，包名，版本号，版本Code，是否系统应用）</td>
        </tr>
        <tr>
            <td>launchApp(String packageName)</td>
            <td>打开App</td>
        </tr>
        <tr>
            <td> launchApp(Activity activity, String packageName, int requestCode)</td>
            <td>打开App</td>
        </tr>
        <tr>
            <td>openAppSettings()</td>
            <td>打开App设置面板</td>
        </tr>
        <tr>
            <td>openAppSettings(String packageName)</td>
            <td>打开App设置面板</td>
        </tr>
        <tr>
            <td>getAppName()</td>
            <td>获取App名称</td>
        </tr>
        <tr>
            <td>getAppName(String packageName)</td>
            <td>获取App名称</td>
        </tr>
        <tr>
            <td>getAppIcon()</td>
            <td>获取App图标</td>
        </tr>
        <tr>
            <td>getAppIcon(String packageName)</td>
            <td>获取App图标</td>
        </tr>
        <tr>
            <td>getAppPath()</td>
            <td>获取App的路径</td>
        </tr>
        <tr>
            <td>getAppPath(String packageName)</td>
            <td>获取App路径</td>
        </tr>
        <tr>
            <td>isSystemApp()</td>
            <td>判断App是否是系统应用</td>
        </tr>
        <tr>
            <td>isSystemApp(String packageName)</td>
            <td>判断App是否是系统应用</td>
        </tr>
        <tr>
            <td>isAppDebug()</td>
            <td>判断App是否是Debug版本</td>
        </tr>
        <tr>
            <td>isAppDebug(String packageName)</td>
            <td>判断App是否是Debug版本</td>
        </tr>
        <tr>
            <td>isAppRoot()</td>
            <td>判断App是否有root权限</td>
        </tr>
        <tr>
            <td>unInstallApp(String packageName)</td>
            <td>卸载APP</td>
        </tr>
        <tr>
            <td>unInstallApp(Activity activity, String packageName, int requestCode)</td>
            <td>卸载APP</td>
        </tr>
        <tr>
            <td>uninstallAppSilent(String packageName, boolean isKeepData)</td>
            <td>后台卸载App</td>
        </tr>
        <tr>
            <td>getAppSignature()</td>
            <td>获取App签名</td>
        </tr>
        <tr>
            <td>getAppSignature(String packageName)</td>
            <td>获取App签名</td>
        </tr>
        <tr>
            <td>getAppSignatureSHA1()</td>
            <td>获取应用签名的的SHA1值</td>
        </tr>
        <tr>
            <td>getAppSignatureSHA1(String packageName)</td>
            <td>获取应用签名的的SHA1值</td>
        </tr>
        <tr>
            <td>isAppInForeground()</td>
            <td>判断App是否处于前台</td>
        </tr>
        <tr>
            <td>isAppInForeground(String packageName)</td>
            <td>判断App是否处于前台</td>
        </tr>
        <tr>
            <td>installApp(String filePath, String authority)</td>
            <td>安装App(支持7.0)</td>
        </tr>
        <tr>
            <td>installApp(File file, String authority)</td>
            <td>安装App(支持7.0)</td>
        </tr>
        <tr>
            <td>installApp(Activity activity, String filePath, String authority, int requestCode)</td>
            <td>安装App（支持6.0）</td>
        </tr>
        <tr>
            <td>installApp(Activity activity, File file, String authority, int requestCode)</td>
            <td>安装App（支持6.0）</td>
        </tr>
        <tr>
            <td>installAppSilent(String filePath)</td>
            <td>静默安装App</td>
        </tr>
    </table>

<h2 name="sdbitmaputil" id="sdbitmaputil">BitmapUtil说明文档</h2>

    <table>
        <tr>
            <th colspan="2">SDBitmapUtil</th>
        </tr>
         <tr>
             <td>bitmap2Bytes(Bitmap bitmap)</td>
             <td>bitmap转byteArr</td>
         </tr>
        <tr>
            <td>bitmap2Bytes(Bitmap bitmap, int quality)</td>
            <td>bitmap转byteArr</td>
        </tr>
        <tr>
            <td>bitmap2Bytes(Bitmap bitmap, Bitmap.CompressFormat format)</td>
            <td>bitmap转byteArr</td>
        </tr>
        <tr>
            <td><bitmap2Bytes(Bitmap bitmap, Bitmap.CompressFormat format, int quality)</td>
            <td>bitmap转byteArr</td>
        </tr>
        <tr>
            <td>bitmap2StrByBase64(Bitmap bitmap)</td>
            <td>将Bitmap转换成Base64字符串</td>
        </tr>
        <tr>
            <td>bitmap2StrByBase64(Bitmap bitmap, int quality)</td>
            <td>将Bitmap转换成Base64字符串</td>
        </tr>
        <tr>
            <td>bitmap2StrByBase64(Bitmap bitmap, Bitmap.CompressFormat format)</td>
            <td>将Bitmap转换成Base64字符串</td>
        </tr>
        <tr>
            <td>bitmap2StrByBase64(Bitmap bitmap, Bitmap.CompressFormat format, int quality)</td>
            <td>将Bitmap转换成Base64字符串</td>
        </tr>
        <tr>
            <td>drawable2Bytes(Drawable drawable)</td>
            <td>drawable转byteArr</td>
        </tr>
        <tr>
            <td>drawable2Bytes(Drawable drawable, int quality)</td>
            <td>drawable转byteArr</td>
        </tr>
        <tr>
            <td>drawable2Bytes(Drawable drawable, Bitmap.CompressFormat format)</td>
            <td>drawable转byteArr</td>
        </tr>
        <tr>
            <td>drawable2Bytes(Drawable drawable, Bitmap.CompressFormat format, int quality)</td>
            <td>drawable转byteArr</td>
        </tr>
        <tr>
            <td>drawable2Base64(Drawable drawable)</td>
            <td>drawable转base64</td>
        </tr>
        <tr>
            <td>drawable2Base64(Drawable drawable, int quality)</td>
            <td>drawable转base64</td>
        </tr>
        <tr>
            <td>drawable2Base64(Drawable drawable, Bitmap.CompressFormat format)</td>
            <td>drawable转base64</td>
        </tr>
        <tr>
            <td>drawable2Base64(Drawable drawable, Bitmap.CompressFormat format, int quality)</td>
            <td>drawable转base64</td>
        </tr>
        <tr>
            <td>bytes2Bitmap(byte[] bytes)</td>
            <td>byteArr转bitmap</td>
        </tr>
        <tr>
            <td>bytes2Bitmap(byte[] bytes, int offset)</td>
            <td>byteArr转bitmap</td>
        </tr>
        <tr>
            <td>bytes2Drawable(byte[] bytes) </td>
            <td>byteArr转drawable</td>
        </tr>
        <tr>
            <td>bytes2Drawable(byte[] bytes, int offset) </td>
            <td>byteArr转drawable</td>
        </tr>
        <tr>
            <td>bitmap2Drawable(final Bitmap bitmap)</td>
            <td>bitmap转drawable</td>
        </tr>
        <tr>
            <td>drawable2Bitmap(final Drawable drawable)</td>
            <td>drawable转bitmap</td>
        </tr>
        <tr>
            <td>view2Bitmap(final View view)</td>
            <td>view转bitmap</td>
        </tr>
        <tr>
            <td>view2Bitmap(final View view, Bitmap.Config config)</td>
            <td>view转bitmap</td>
        </tr>
        <tr>
            <td>toRound(final Bitmap src)</td>
            <td>Bitmap转为圆形图片</td>
        </tr>
        <tr>
            <td>toRound(final Bitmap src,@IntRange(from = 0) int borderSize,@ColorInt int borderColor)</td>
            <td>Bitmap转为圆形图片</td>
        </tr>
        <tr>
            <td>toRoundCorner(final Bitmap src,final float radius)</td>
            <td>Bitmap转为圆角图片</td>
        </tr>
        <tr>
            <td>toRoundCorner(final Bitmap src,final float radius,@IntRange(from = 0) int borderSize,@ColorInt int borderColor) </td>
            <td>Bitmap转为圆角图片</td>
        </tr>
        <tr>
            <td>rotateBitmap(int angle, Bitmap bitmap)</td>
            <td>旋转图片</td>
        </tr>
        <tr>
            <td>rotateBitmap(final Bitmap bitmap, final int degrees, final float px, final float py)</td>
            <td>旋转图片</td>
        </tr>
        <tr>
            <td>rotateBitmap(final Bitmap bitmap, final int degrees, final float px, final float py, final boolean recycle)</td>
            <td>旋转图片</td>
        </tr>
        <tr>
            <td>scale(final Bitmap src, final int newWidth, final int newHeight)</td>
            <td>缩放图片到指定宽高</td>
        </tr>
        <tr>
            <td>scale(final Bitmap src, final int newWidth, final int newHeight, final boolean recycle)</td>
            <td>缩放图片到指定宽高</td>
        </tr>
        <tr>
            <td>scale(final Bitmap src, final float scaleWidth, final float scaleHeight)</td>
            <td>缩放图片到指定倍数</td>
        </tr>
        <tr>
            <td>scale(final Bitmap src, final float scaleWidth, final float scaleHeight, final boolean recycle) </td>
            <td>缩放图片到指定倍数</td>
        </tr>
        <tr>
            <td>clip(final Bitmap src, final int x, final int y, final int width, final int height)</td>
            <td>裁剪图片</td>
        </tr>
        <tr>
            <td>clip(final Bitmap src, final int x, final int y, final int width, final int height, final boolean recycle)</td>
            <td>裁剪图片</td>
        </tr>
        <tr>
            <td>skew(final Bitmap src, final float kx, final float ky)</td>
            <td>倾斜图片</td>
        </tr>
        <tr>
            <td>skew(final Bitmap src, final float kx, final float ky, final boolean recycle)</td>
            <td>倾斜图片</td>
        </tr>
        <tr>
            <td>skew(final Bitmap src, final float kx, final float ky, final float px, final float py)</td>
            <td>倾斜图片</td>
        </tr>
        <tr>
            <td>skew(final Bitmap src, final float kx, final float ky, final float px, final float py, final boolean recycle) </td>
            <td>倾斜图片</td>
        </tr>
        <tr>
            <td>getBitmap(final File file)</td>
            <td>获取bitmap</td>
        </tr>
        <tr>
            <td>getBitmap(final String filePath)</td>
            <td>获取bitmap</td>
        </tr>
        <tr>
            <td>getBitmap(final InputStream is)</td>
            <td>获取bitmap</td>
        </tr>
        <tr>
            <td>getBitmap(final byte[] data, final int offset)</td>
            <td>获取bitmap</td>
        </tr>
        <tr>
            <td>getBitmap(@DrawableRes final int resId)</td>
            <td>获取bitmap</td>
        </tr>
        <tr>
            <td>getBitmap(final FileDescriptor fd)</td>
            <td>获取bitmap</td>
        </tr>
        <tr>
            <td>readPictureDegree(String path)</td>
            <td>获取图片旋转角度</td>
        </tr>
        <tr>
            <td>addCornerBorder(final Bitmap src,@IntRange(from = 1) final int borderSize,@ColorInt final int color,@FloatRange(from = 0) final float cornerRadius)</td>
            <td>添加圆角边框</td>
        </tr>
        <tr>
            <td>addCornerBorder(final Bitmap src,@IntRange(from = 1) final int borderSize,@ColorInt final int color,@FloatRange(from = 0) final float cornerRadius,final boolean recycle)</td>
            <td>添加圆角边框</td>
        </tr>
        <tr>
            <td>ddCircleBorder(final Bitmap src,@IntRange(from = 1) final int borderSize,@ColorInt final int color)</td>
            <td>添加圆形边框</td>
        </tr>
        <tr>
            <td>addCircleBorder(final Bitmap src,@IntRange(from = 1) final int borderSize, @ColorInt final int color,final boolean recycle)</td>
            <td>添加圆形边框</td>
        </tr>
        <tr>
            <td>addBorder(final Bitmap src,@IntRange(from = 1) final int borderSize, @ColorInt final int color,final boolean isCircle, final float cornerRadius,final boolean recycle)</td>
            <td>添加边框</td>
        </tr>
        <tr>
            <td>addReflection(final Bitmap src, final int reflectionHeight)</td>
            <td>添加倒影</td>
        </tr>
        <tr>
            <td>addReflection(final Bitmap src,final int reflectionHeight,final boolean recycle)</td>
            <td>添加倒影</td>
        </tr>
        <tr>
            <td>addTextWatermark(final Bitmap src,final String content, final int textSize,@ColorInt final int color, final float x,final float y) </td>
            <td>添加文字水印</td>
        </tr>
        <tr>
            <td>addTextWatermark(final Bitmap src,final String content,final float textSize,@ColorInt final int color,final float x,final float y,final boolean recycle)</td>
            <td>添加文字水印</td>
        </tr>
        <tr>
            <td>addImageWatermark(final Bitmap src,
                                  final Bitmap watermark,
                                  final int x, final int y,
                                  final int alpha) </td>
            <td>添加图片水印</td>
        </tr>
        <tr>
            <td>addImageWatermark(final Bitmap src,
                                  final Bitmap watermark,
                                  final int x,
                                  final int y,
                                  final int alpha,
                                  final boolean recycle)</td>
            <td>添加图片水印</td>
        </tr>
        <tr>
            <td>toAlpha(final Bitmap src)</td>
            <td>转为alpha位图</td>
        </tr>
        <tr>
            <td>toAlpha(final Bitmap src, final Boolean recycle)</td>
            <td>转为alpha位图</td>
        </tr>
        <tr>
            <td>toGray(final Bitmap src)</td>
            <td>转为灰度图片</td>
        </tr>
        <tr>
            <td>toGray(final Bitmap src, final boolean recycle)</td>
            <td>转为灰度图片</td>
        </tr>
        <tr>
            <td>fastBlur(final Bitmap src,
                         @FloatRange(from = 0, to = 1, fromInclusive = false) final float scale,
                         @FloatRange(from = 0, to = 25, fromInclusive = false) final float radius)</td>
            <td>快速模糊图片<p>先缩小原图，对小图进行模糊，再放大回原先尺寸</p></td>
        </tr>
        <tr>
            <td>fastBlur(final Bitmap src,
                         @FloatRange(from = 0, to = 1, fromInclusive = false) final float scale,
                         @FloatRange(from = 0, to = 25, fromInclusive = false) final float radius,
                         final boolean recycle)</td>
            <td>快速模糊图片<p>先缩小原图，对小图进行模糊，再放大回原先尺寸</p></td>
        </tr>
        <tr>
            <td>renderScriptBlur(final Bitmap src,@FloatRange(from = 0, to = 25, fromInclusive = false) final float radius) </td>
            <td>renderScript模糊图片<p>API大于17</p></td>
        </tr>
        <tr>
            <td>renderScriptBlur(final Bitmap src,
                                 @FloatRange(from = 0, to = 25, fromInclusive = false) final float radius,
                                 final boolean recycle) </td>
            <td>renderScript模糊图片<p>API大于17</p></td>
        </tr>
        <tr>
            <td>stackBlur(final Bitmap src, final int radius)</td>
            <td>stack模糊图片</td>
        </tr>
        <tr>
            <td>stackBlur(final Bitmap src, final int radius, final boolean recycle)</td>
            <td>stack模糊图片</td>
        </tr>
        <tr>
            <td>binaryzation(Bitmap bitmap)</td>
            <td>图片二值化</td>
        </tr>
        <tr>
            <td>save(final Bitmap src, final String filePath)</td>
            <td>保存图片</td>
        </tr>
        <tr>
            <td> save(final Bitmap src, final String filePath, final Bitmap.CompressFormat format)</td>
            <td>保存图片</td>
        </tr>
        <tr>
            <td>save(final Bitmap src, final File file, final Bitmap.CompressFormat format)</td>
            <td>保存图片</td>
        </tr>
        <tr>
            <td>save(final Bitmap src, final String filePath, final Bitmap.CompressFormat format, final boolean recycle)</td>
            <td>保存图片</td>
        </tr>
        <tr>
            <td>isImage(final File file)</td>
            <td>根据文件名判断文件是否为图片</td>
        </tr>
        <tr>
            <td>isImage(final String filePath) </td>
            <td>根据文件名判断文件是否为图片</td>
        </tr>
        <tr>
            <td>getImageType(final String filePath)</td>
            <td>获取图片类型</td>
        </tr>
        <tr>
            <td>getImageType(final File file)</td>
            <td>获取图片类型</td>
        </tr>
        <tr>
            <td>getImageType(final InputStream is)</td>
            <td>获取图片类型</td>
        </tr>
        <tr>
            <td>getImageType(final byte[] bytes)</td>
            <td>获取图片类型</td>
        </tr>
        <tr>
            <td>isJPEG(final byte[] b)</td>
            <td>判断图片类型是否为JPEG</td>
        </tr>
        <tr>
            <td>isGIF(final byte[] b)</td>
            <td>判断图片类型是否为GIF</td>
        </tr>
        <tr>
            <td>isPNG(final byte[] b)</td>
            <td><判断图片类型是否为PNG/td>
        </tr>
        <tr>
            <td>isBMP(final byte[] b)</td>
            <td>判断图片类型是否为BMP</td>
        </tr>
        <tr>
            <td>isEmptyBitmap(final Bitmap src)</td>
            <td>判断bitmap对象是否为空</td>
        </tr>
        <tr>
            <td>compressByScale(final Bitmap src, final int newWidth, final int newHeight)</td>
            <td>按缩放压缩图片</td>
        </tr>
        <tr>
            <td>compressByScale(final Bitmap src, final int newWidth, final int newHeight, final boolean recycle)</td>
            <td>按缩放压缩图片</td>
        </tr>
        <tr>
            <td>compressByScale(final Bitmap src, final float scaleWidth, final float scaleHeight)</td>
            <td>按缩放压缩图片</td>
        </tr>
        <tr>
            <td>compressByScale(final Bitmap src, final float scaleWidth, final float scaleHeight, final boolean recycle)</td>
            <td>按缩放压缩图片</td>
        </tr>
        <tr>
            <td>compressByQuality(final Bitmap src, final long maxByteSize)</td>
            <td>按质量压缩图片</td>
        </tr>
        <tr>
            <td>compressByQuality(final Bitmap src, final long maxByteSize, final boolean recycle)</td>
            <td>按质量压缩图片</td>
        </tr>
        <tr>
            <td>compressByQuality(final Bitmap src, @IntRange(from = 0, to = 100) final int quality)</td>
            <td>按质量压缩图片</td>
        </tr>
        <tr>
            <td>compressByQuality(final Bitmap src, @IntRange(from = 0, to = 100) final int quality, final boolean recycle)</td>
            <td>按质量压缩图片</td>
        </tr>
        <tr>
            <td>compressBySampleSize(final Bitmap src, final int sampleSize)</td>
            <td>按采样大小压缩图片</td>
        </tr>
        <tr>
            <td>compressBySampleSize(final Bitmap src, final int sampleSize, final boolean recycle)</td>
            <td>按采样大小压缩图片</td>
        </tr>
        <tr>
            <td>calculateInSampleSize(final BitmapFactory.Options options, final int maxWidth, final int maxHeight)</td>
            <td>计算采样大小</td>
        </tr>
    </table>

<h2 name="sdcleanutil" id="sdcleanutil">SDCleanUtil说明文档</h2>
    <table>
        <tr>
            <th colspan="2">ClearUtil</th>
        </tr>
        <tr>
            <td>cleanInternalCache()</td>
            <td>清除应用内部缓存</td>
        </tr>
        <tr>
            <td>cleanInternalFiles()</td>
            <td>清除应用内部文件</td>
        </tr>
        <tr>
            <td>cleanInternalDbs()</td>
            <td>清除应用内部数据库</td>
        </tr>
        <tr>
            <td>cleanInternalDbByName(String dbName)</td>
            <td>根据数据库名清除数据库</td>
        </tr>
        <tr>
            <td>cleanInternalSP()</td>
            <td>清除应用内部SharedPreferences</td>
        </tr>
        <tr>
            <td> cleanExternalCache()</td>
            <td>清除外部缓存</td>
        </tr>
        <tr>
            <td>cleanCustomCache(String dirPath)</td>
            <td>清除自定义路径下的文件</td>
        </tr>
        <tr>
            <td>cleanCustomCache(File dir)</td>
            <td>清除自定义路径下的文件</td>
        </tr>
    </table>

<h2 name="sdcloseutil" id="sdcloseutil">SDCloseUtil说明文档</h2>
    <table>
        <tr>
            <th colspan="2">SDCloseUtil</th>
        </tr>
        <tr>
            <td>closeIO(Closeable... closeables)</td>
            <td>关闭多个IO流</td>
        </tr>
    </table>
    
<h2 name="sdcrashhandler" id="sdcrashhandler">SDCrashHandler说明文档</h2>
    <table>
        <tr>
            <th colspan="2">SDCrashHandler</th>
        </tr>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sddatautil" id="sddatautil">SDDateUtil说明文档</h2>
    <table>
        <tr>
            <th colspan="2">SDDateUtil</th>
        </tr>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sddateutil" id="sddateutil">SDDateUtil说明文档</h2>
    <table>
        <tr>
            <th colspan="2">SDDateUtil</th>
        </tr>
        <tr>
            <td>getTimeStamp()</td>
            <td>取得当前时间戳（精确到秒）</td>
        </tr>
         <tr>
            <td>getSDFTimeHm()</td>
            <td>获取当前时间（格式：HH:mm）</td>
        </tr>
         <tr>
            <td>getSDFTimeHmA()</td>
            <td>获取当前时间（格式：3:44 下午）</td>
        </tr>
         <tr>
            <td>getSDFTimeHms()</td>
            <td>获取当前时间（格式：HH:mm:ss ）</td>
        </tr>
         <tr>
            <td>getSDFTimeYMd()</td>
            <td>获取当前时间（格式：yyyy-MM-dd ）</td>
        </tr>
         <tr>
            <td>getSDFTimeYMdHm()</td>
            <td>获取当前时间（格式：yyyy-MM-dd HH:mm）</td>
         </tr>
         <tr>
            <td>getSDFTimeYMdHms()</td>
            <td>获取当前时间（格式：yyyy-MM-dd HH:mm:ss ）</td>
        </tr>
         <tr>
            <td>getSDFTimeYMDHSM()</td>
            <td>获取当前时间（格式 yyyy-MM-dd HH:mm:ss：）</td>
        </tr>
         <tr>
            <td>getSDFTimeCST()</td>
            <td>获取当前时间（格式：2016.08.12 公元 at 15:44:40 CST）</td>
        </tr>
         <tr>
            <td>getStrToTime()</td>
            <td>获取当前时间（格式：yyyy年MM月dd日 HH时mm分ss秒）</td>
        </tr>
         <tr>
            <td>getStrToTime(String str)</td>
            <td>获取当前时间（格式：yyyy-MM-dd HH:mm:ss）</td>
        </tr>
         <tr>
            <td>getStrToTimeHm(String str)</td>
            <td>获取当前时间（格式：HH:mm ）</td>
        </tr>
         <tr>
            <td>getStrToTimeHms(String str)</td>
            <td>获取当前时间（格式：HH:mm:ss）</td>
        </tr>
         <tr>
            <td>getStrToTimeYMdHm(String str)</td>
            <td>获取当前时间（格式：yyyy-MM-dd HH:mm）</td>
        </tr>
         <tr>
            <td>getDateToTimeStamp(String str, String format)</td>
            <td>时间戳转format格式时间</td>
        </tr>
         <tr>
            <td>getSDFTime(String format)</td>
            <td>获取format格式时间</td>
        </tr>
         <tr>
            <td>getStrToSDFTime(String str, String format)</td>
            <td>时间戳转format格式时间</td>
        </tr>
         <tr>
            <td>getConstellation(int month, int day)</td>
            <td>根据日期判断星座</td>
        </tr>
    </table>

<h2 name="sdencryptutil" id="sdencryptutil">SDEncryptUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdfileutil" id="sdfileutil">SDFileUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdphoneutil" id="sdphoneutil">SDPhoneUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdintentutil" id="sdintentutil">SDIntentUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdkeyboardutil" id="sdkeyboardutil">SDKeyboardUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdlogutil" id="sdlogutil">SDLogUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdmathutil" id="sdmathutil">SDMathUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdnetworkutil" id="sdnetworkutil">SDNetworkUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdnumberutil" id="sdnumberutil">SDNumberUtil说明文档</h2>
    <table>
        <tr>
            <td>isNumeric(String str)</td>
            <td>判断字符串是否全是数字</td>
        </tr>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdphoneutil" id="sdphoneutil">SDPhoneUtil说明文档</h2>
    <table>
        <tr>
            <td>getAndroidSystemVersion() </td>
            <td>获取安卓手机系统版本号</td>
        </tr>
        <tr>
            <td>getMobilePhoneTypeInfo()</td>
            <td>获取手机型号</td>
        </tr>
        <tr>
            <td>getDeviceId()</td>
            <td>Android Id设备Id</td>
        </tr>
        <tr>
            <td> getIMIEStatus()</td>
            <td>获取IMEI码（需要权限{@code uses-permission android:name="android.permission.READ_PHONE_STATE"}）</td>
        </tr>
        <tr>
            <td>getLocalMac()</td>
            <td>获取Mac地址（需要权限 {@code uses-permission android:name="android.permission.ACCESS_WIFI_STATE"}）</td>
        </tr>
        <tr>
            <td>getAndroidId()</td>
            <td> 获取Android Id</td>
        </tr>
    </table?

<h2 name="sdprocessutil" id="sdprocessutil">SDProcessUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdregexutil" id="sdregexutil">SDRegexUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdscreenutil" id="sdscreenutil">SDScreenUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdshellutil" id="sdshellutil">SDShellUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdsnackbarutil" id="sdsnackbarutil">SDSnackBarUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdsputil" id="sdsputil">SDSPUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>


<h2 name="sdstorageutil" id="sdstorageutil">SDStorageUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdstringutil" id="sdstringutil">SDStringUtil说明文档</h2>
    <table>
        <tr>
            <td>isEmpty(final CharSequence s)</td>
            <td>判断字符串是否为null或长度为0</td>
        </tr>
        <tr>
            <td>isTrimEmpty(String s) </td>
            <td>判断字符串是否为null或全为空格</td>
        </tr>
        <tr>
            <td>isSpace(String s)</td>
            <td>判断字符串是否为null或全为空白字符</td>
        </tr>
        <tr>
            <td>isHaveString(String str1, String str2)</td>
            <td>str1 中是否包含str2</td>
        </tr>
        <tr>
            <td>equals(final CharSequence a, final CharSequence b)</td>
            <td>判断两字符串是否相等</td>
        </tr>
        <tr>
            <td>equalsIgnoreCase(final String a, final String b)</td>
            <td>判断两字符串忽略大小写是否相等</td>
        </tr>
        <tr>
            <td>null2Length0(final String s)</td>
            <td>如果字符串为null转为长度为0的字符串</td>
        </tr>
        <tr>
            <td>length(final CharSequence s)</td>
            <td>返回字符串长度</td>
        </tr>
        <tr>
            <td>upperFirstLetter(final String s)</td>
            <td>字符串首字母转成大写</td>
        </tr>
        <tr>
            <td>lowerFirstLetter(final String s)</td>
            <td>字符串首字母转成小写</td>
        </tr>
        <tr>
            <td>reverse(final String s)</td>
            <td>反转字符串</td>
        </tr>
        <tr>
            <td>toDBC(final String s)</td>
            <td>全角字符转化为半角字符</td>
        </tr>
        <tr>
            <td>toSBC(String s)</td>
            <td>半角字符转换为全角字符</td>
        </tr>
        <tr>
            <td>removeSpecialString(String str)</td>
            <td>去除特殊字符或将所有中文标号替换为英文标号</td>
        </tr>
    </table>

<h2 name="sdtoastutil" id="sdtoastutil">SDToastUtil说明文档</h2>
    <table>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

<h2 name="sdtransitionutil" id="sdtransitionutil">SDTransitionUtil说明文档</h2>
    <table>
        <tr>
            <td>getDensity(Activity activity)</td>
            <td>获取屏幕密度</td>
        </tr>
        <tr>
            <td>getDensityDpi(Activity activity)</td>
            <td>获取屏幕密度Dpi</td>
        </tr>
        <tr>
            <td>dip2px(float dipValue)</td>
            <td>dip转为px</td>
        </tr>
        <tr>
            <td>px2dip(float pxValue)</td>
            <td>px转为dip</td>
        </tr>
        <tr>
            <td>sp2px(float spValue)</td>
            <td>sp转为px值</td>
        </tr>
        <tr>
            <td>px2sp(float pxValue)</td>
            <td>px转为sp值</td>
        </tr>
        <tr>
            <td>dp2px(float dpValue)</td>
            <td>Api方法转换</td>
        </tr>
        <tr>
            <td>getAmountValue(String value)</td>
            <td>金额格式化</td>
        </tr>
        <tr>
            <td>getRoundUp(double value, int digit)</td>
            <td>四舍五入</td>
        </tr>
        <tr>
            <td>getRoundUp(String value, int digit)</td>
            <td>四舍五入</td>
        </tr>
        <tr>
            <td>getPercentValue(double value)</td>
            <td>获取百分比（乘100,保留两位小数）</td>
        </tr>
        <tr>
            <td>getPercentValue(double value, int digit)</td>
            <td> 获取百分比（乘100）</td>
        </tr>
        <tr>
            <td>stringToInt(String str)</td>
            <td>字符串转换成整数 ,字符串为空时return 0</td>
        </tr>
        <tr>
            <td>stringToIntArray(String s)</td>
            <td>字符串转换成整型数组</td>
        </tr>
        <tr>
            <td>stringToLong(String str)</td>
            <td>字符串转换成long ,字符串为空时 return 0</td>
        </tr>
        <tr>
            <td>stringToDouble(String str)</td>
            <td>字符串转换成double ,字符串为空时 return 0</td>
        </tr>
        <tr>
            <td>stringToFloat(String str)</td>
            <td>字符串转换成浮点型 Float,字符串为空时 return 0</td>
        </tr>
        <tr>
            <td>format2Decimals(String str)</td>
            <td>将字符串格式化为带两位小数的字符串</td>
        </tr>
        <tr>
            <td>StringToInputStream(String str)</td>
            <td>字符串转InputStream</td>
        </tr>
        <tr>
            <td>upperFirstLetter(String s)</td>
            <td>首字母大写</td>
        </tr>
        <tr>
            <td>lowerFirstLetter(String s)</td>
            <td>首字母小写</td>
        </tr>
        <tr>
            <td>reverse(String s)</td>
            <td>反转字符串</td>
        </tr>
        <tr>
            <td>toDBC(String s)</td>
            <td>转化为半角字符</td>
        </tr>
        <tr>
            <td>toSBC(String s)</td>
            <td>转化为全角字符</td>
        </tr>
        <tr>
            <td>oneCN2ASCII(String s) </td>
            <td>单个汉字转成ASCII码</td>
        </tr>
        <tr>
            <td>oneCN2PY(String s)</td>
            <td>单个汉字转成拼音</td>
        </tr>
        <tr>
            <td>getPYFirstLetter(String s)</td>
            <td>获得第一个汉字首字母</td>
        </tr>
        <tr>
            <td>cn2PY(String s)</td>
            <td>中文转拼音</td>
        </tr>
        <tr>
            <td>hexString2Bytes(String hexString)</td>
            <td>hexString转byteArr</td>
        </tr>
        <tr>
            <td>hex2Dec(char hexChar)</td>
            <td>单个字符转int</td>
        </tr>
        <tr>
            <td>chars2Bytes(char[] chars)</td>
            <td>charArr转byteArr</td>
        </tr>
        <tr>
            <td>bytes2Chars(byte[] bytes)</td>
            <td>byteArr转charArr</td>
        </tr>
        <tr>
            <td>byte2Size(long byteNum, SDConstants.MemoryUnit unit)</td>
            <td>以unit为单位的字节数转size</td>
        </tr>
        <tr>
            <td>size2Byte(long size, SDConstants.MemoryUnit unit) </td>
            <td>以unit为单位的size转字节数</td>
        </tr>
        <tr>
            <td>byte2FitSize(long byteNum)</td>
            <td>字节数转合适大小保留3位小数</td>
        </tr>
        <tr>
            <td>input2OutputStream(InputStream is)</td>
            <td>inputStream转outputStream</td>
        </tr>
        <tr>
            <td>inputStream2Bytes(InputStream is)</td>
            <td>inputStream转byteArr</td>
        </tr>
        <tr>
            <td>bytes2InputStream(byte[] bytes)</td>
            <td>byteArr转inputStream</td>
        </tr>
        <tr>
            <td>outputStream2Bytes(OutputStream out)</td>
            <td>outputStream转byteArr</td>
        </tr>
        <tr>
            <td>bytes2OutputStream(byte[] bytes)</td>
            <td>byteArr转outputStream</td>
        </tr>
        <tr>
            <td>inputStream2String(InputStream is, String charsetName)</td>
            <td>inputStream按编码格式转string</td>
        </tr>
        <tr>
            <td>string2InputStream(String string, String charsetName)</td>
            <td><string按编码格式转inputStream/td>
        </tr>
        <tr>
            <td>outputStream2String(OutputStream out, String charsetName)</td>
            <td>outputStream按编码格式转string</td>
        </tr>
        <tr>
            <td>string2OutputStream(String string, String charsetName)</td>
            <td>string按编码格式转outputStream</td>
        </tr>
        <tr>
            <td>output2InputStream(OutputStream out)</td>
            <td>outputStream转inputStream</td>
        </tr>
    </table>

