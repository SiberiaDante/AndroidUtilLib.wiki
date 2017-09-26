<h1>
    Util相关说明文档
</h1>

* [SDActivityUtil](#sdactivityutil)
* [SDAppUtil](#sdapputil)
* [SDBitmapUtil](#sdbitmaputil)
* [SDClearUtil](#sdclearutil)
* [SDCloseUtil](#sdcloseutil)
* [SDCrashHandlerUtil](#sdcrashhandlerutil)
* [SDDateUtil](#sddateutil)
* [SDEncryptUtil](#sdencryptutil)
* [SDFileUtil](#sdfileutil)

<h2 name="sdactivityutil" id="sdactivityutil">SDActivityUtil:页面工具类</h2>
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
    </table>

<h2 name="sdbitmaputil" id="sdbitmaputil">SDBitmapUtil说明文档</h2>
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
                <td><bitmap2Bytes(Bitmap bitmap, Bitmap.CompressFormat format, int quality)/td>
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
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td></td>
            </tr>
    </table>

<h2 name="sdclearutil" id="sdclearutil">SDClearUtil说明文档</h2>
    <table>
        <tr>
            <th colspan="2">ClearUtil</th>
        </tr>
        <tr>
            <td>clearInternalCache()</td>
            <td>清除应用内部缓存</td>
        </tr>
        <tr>
            <td>clearInternalFiles()</td>
            <td>清除应用内部文件</td>
        </tr>
        <tr>
            <td>clearInternalDbs()</td>
            <td>清除应用内部数据库</td>
        </tr>
        <tr>
            <td>clearInternalDbByName(String dbName)</td>
            <td>根据数据库名清除数据库</td>
        </tr>
        <tr>
            <td>clearInternalSP()</td>
            <td>清除应用内部SharedPreferences</td>
        </tr>
        <tr>
            <td> clearExternalCache()</td>
            <td>清除外部缓存</td>
        </tr>
        <tr>
            <td>clearCustomCache(String dirPath)</td>
            <td>清除自定义路径下的文件</td>
        </tr>
        <tr>
            <td>clearCustomCache(File dir)</td>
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

* [DateUtil] ：时间、日期转换
    * getSDFTime(String str, String format):支持输出各种格式的日期、时间
    * date2TimeStamp(String date_str, String format):日期格式字符串转换成时间戳
    * getTimeStamp():取得当前时间戳（精确到秒）
* [EncryptUtil] :加密算法相关工具类
    * encryptMD5StrLow32(String str)：生成MD5 32位小写密文
    * encryptMD5StrUp32(String str):生成MD5 32位大写
* [FileUtil] :文件处理相关工具类
    * getFileByPath(String filePath)：根据路径获取文件
    * isFileExists(String filePath)：根据路径判断文件是否存在
    * isFileExists(File file)：根据文件判断文件是否存在
    * rename(String filePath, String newName):重命名文件
    * rename(File file, String newName)：重命名文件
    * isDir(String dirPath):根据路径判断是否为目录/文件夹
    * isDir(File file)：根据文件判断是否为目录/文件夹
    * isFile(String filePath)：根据路径判断是否为文件
    * isFile(File file)：根据文件判断是否为文件
    * createOrIsExistsDir(String dirPath):根据路径判断目录是否存在，存在返回true，不存在则创建目录
    * createOrIsExistsDir(File file)：根据目录判断目录是否存在，存在返回true，不存在则创建目录
    * createOrIsExistsFile(String filePath)：根据路径判断文件是否存在，存在返回true，不存在则创建文件
    * createOrIsExistsFile(File file)：根据文件判断文件是否存在，存在返回true，不存在则创建文件
    * createFileByDeleteOldFile(String filePath):判断文件是否存在，存在则先删除，再创建
    * createFileByDeleteOldFile(File file) ：判断文件是否存在，存在则先删除，再创建
* [IntentUtil]
* [LogUtil] ：日志打印控制工具类
* [NetWorkUtil] :网络连接、类型等
    * isNetWorkConnected()：判断网络是否连接
    * isWifiConnected()：判断是否无线连接
    * is4GConnected()：判断是否4G连接
    * getNetworkState()：获取连接网络的状态类型
    * openNetworkSettings():打开网络设置面板
* [NumberUtil] :数字工具类
    * isNumeric(String str):是否全为数字
* [ProcessUtil]
* [ScreenUtil] :屏幕相关工具类
    * getDensity(Activity activity)：dp/px转换的倍率
    * getScreenWidthPx(Activity activity)：取屏幕的宽 单位：px
    * getScreenHeightPx(Activity activity)：获取屏幕的高 单位：px
    * getScreenWidthDp(Activity activity)：获取屏幕的宽 单位：dp
    * getScreenHeightDp(Activity activity)：获取屏幕的高 单位：dp
    * setStatusTranslucent(Activity activity):设置状态栏透明
    * setNavigationTranslucent(Activity activity)：设置导航栏透明
    * setTranslucent(Activity activity)：设置导航栏和状态栏同时透明
    * setFullScreen(Activity activity) ：设置页面全屏
    * getStatusBarHeight()：计算手机状态栏的高度
* [SDCardUtil]
* [ShellUtils]
* [SPUtil] ：SharedPreference的封装，用来储存数据([使用:sample/src/constants/AppInfo.java])
* [StringUtil] :字符处理相关工具类
    * toSBC(String text):半角转换为全角
    * removeSpecialString(String str):去除特殊字符或将所有中文标号替换为英文标号
    * isHaveString(String str1, String str2)：str1 中是否包含str2
* [ToastUtil] :toast吐司工具类(看下代码自己就可以用Toast写出各种各样的界面）
    * toast(String content):常用的单例Toast
    * showSingletonLong(String content)：Toast文本，单例，长时间
    * showSingletonShort(String content)：Toast文本，单例，短时间
    * showTextShort(String content)：Toast文本，非单例，短时间
    * showTextLong(String content)：Toast文本，非单例，长时间
    * showSingletonText(String content,int duration,int position ):Toast文本，自定义时长、位置
    * showSNBacText(String content, int duration, int position)：Toast 无背景透明的文本
    * showSingletonImageCenter(int resId, int duration): Toast一张图片，单例，居中
    * showImageCenter(int resId,int duration)：Toast一张图片，非单例，居中
    * showSingletonImage(int resId, int duration, int position):Toast一张图片，单例，自定义位置
    * showImage(int resId, int duration, int position)：Toast一张图片，非单例，自定义位置
    * showImage(Bitmap bitmap, int duration, int position):Toast一张图片，非单例，自定义位置
    * showITSingleton(int resId, String content, int duration, int position)：Toast图文，单例，自定义时长，自定义位置
    * showIT(int resId, String content, int duration, int position)：Toast图文，非单例，自定义时长，自定义位置
    * showLines(List<String> contents, int size):Toast 多行文本 非单例
    * showSingletonLines(List<String> contents, int size):Toast 多行文本 单例
    * showLayout(View view, int duration, int position):Toast 自定义布局 非单例
    * howSingletonLayout(View view, int duration, int position):Toast 自定义布局 单例
    * showThread(String url)：异步线程下载图片并Toast
    * cancel():取消一个Toast，当弹出多个toast时，只会在最后一次toast被创建时取消
    * cancelAll():取消创建的所有的toast
* [TransitionTools] :dp、px转换
    * getDensity():屏幕设备屏幕dip
    * dip2px( float dipValue): dp转px
    * dp2px( float dpValue): dp转px-API方法转
    * px2dip( float pxValue): px转dp
    * px2sp( float pxValue)：px转sp
    * sp2px( float spValue): sp转px



<!--  util-->
[ActivityUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/ActivityUtil.java
[AppUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/AppUtil.java
[ClearUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/ClearUtil.java
[CloseUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/CloseUtil.java
[DateUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/DateUtil.java
[EncryptUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/EncryptUtil.java
[FileUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/FileUtil.java
[IntentUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/IntentUtil.java
[LogUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/LogUtil.java
[NetWorkUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/NetWorkUtil.java
[NumberUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/lib/util/NumberUtil.java

[ScreenUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/ScreenUtil.java
[StringUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/StringUtil.java
[TransitionTools]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/TransitionTools.java
[ToastUtil]:https://github.com/SibreiaDante/SiberiaDanteLib/blob/master/siberiadante/src/main/java/com/siberiadante/lib/util/ToastUtil.java


