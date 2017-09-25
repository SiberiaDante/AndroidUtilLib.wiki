# Welcome to the SiberiaDanteLib wiki!
This is a Android development util lib.
## 具体使用请运行sample-apk,并参考sample代码

## gradle依赖方法
    ```
    dependencies {
        compile 'com.github.SibreiaDante:SiberiaDanteLib:v1.0.2'
        }
    ```
## 使用说明

 * 使用之前需要在Application中初始化SiberiaDanteLib.initLib(context);
 * 开启Debug模式：SiberiaDanteLib.setDebug(true);

> [版本更新说明]

## [About-Util]

    <table>
        <tr>
            <td>工具类</td>
            <td>工具类说明</td>
        </tr>
        <tr>
            <td>ToastUtil</td>
            <td>Toast相关工具类</td>
        </tr>
    </table>

## [About-View]
### Dialog相关

    <table>
        <tr>
            <th colspan="2" style="color:red"><a href="https://github.com/SiberiaDante/SiberiaDanteLib/blob/399733e8cfbd337d4e7562cc52cefec48890f545/doc/About-SD-Dialog.md">Dialog相关View具体使用请点这里</a></th>
        </tr>
        <tr>
            <th>Dialog相关封装</th>
            <th>简单说明</th>
        </tr>
        <tr>
            <td>SDNiceDialog</a></td>
            <td>只需要传入布局id,可实现子View事件的监听、设置Dialog相关属性等</td>
        </tr>
        <tr>
            <td>SDBottomDialog</td>
            <td>仿IOS底部弹出可拓展多个item的dialog</td>
        </tr>
        <tr>
            <td>SDCustomDialog</td>
            <td>通用可自定义的dialog,可以传入任何自定义的布局</td>
        </tr>
        <tr>
            <td>SDEditDialog</td>
            <td>仿IOS弹出可编辑dialog</td>
        </tr>
        <tr>
            <td>SDEnsureDialog</td>
            <td>常规提示确认dialog</td>
        </tr>
        <tr>
            <td>SDEnsureSubDialog</td>
            <td>常规提示确认dialog,带标题，可设置log</td>
        </tr>
    </table>

### 标题栏相关

    <table border="1">
        <tr>
            <th colspan="2" style="color:red" ><a href="https://github.com/SiberiaDante/SiberiaDanteLib/wiki/About-Title">标题栏详细说明请点这里</a></th>
        </tr>
        <tr>
            <td>SDTitleBar</td>
            <td>常规的titleBar的封装</td>
        </tr>
        <tr>
            <td>SDTitleLayout</td>
            <td>常规的能够满足开发需求的标题栏的封装</td>
        </tr>
    </table>

### 其他View相关

    <table border="1">
        <tr>
            <th colspan="2" style="color:red">其他View相关</th>
        </tr>
        <tr>
            <td>PicassoCircleTransfer</td>
            <td>Picasso加载图片时将图片转换为圆形工具</td>
        </tr>
        <tr>
            <td>QQStepView</td>
            <td> 自定义View实现仿QQ运动步数功能</td>
        </tr>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

## [About-widget]
    * RoundTextView          取代使用shape给TextView画圆角背景等
    * RoundLinearLayout      取代使用shape给LinearLayout画圆角背景等
    * RoundRelativeLayout    取代使用shape给RelativeLayout画圆角背景等
    * RoundFrameLayout       取代使用shape给FrameLayout画圆角背景等






[About-Util]:https://github.com/SiberiaDante/SiberiaDanteLib/wiki/About-Util







[About-View]:https://github.com/SiberiaDante/SiberiaDanteLib/wiki/About-View
[SDTitleLayout]:https://github.com/SiberiaDante/SiberiaDanteLib/blob/8c050e081e3ca850d094e1feea9faeac05b1b24f/doc/view/SDTitleLayout.md










[About-widget]:https://github.com/SiberiaDante/SiberiaDanteLib/wiki/About-widget










