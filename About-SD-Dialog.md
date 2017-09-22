<h1>目录</h1>
&nbsp;&nbsp;&nbsp;&nbsp;<h4><a href="sdcustomdialog">SDCustomDialog</a></h4>
&nbsp;&nbsp;&nbsp;&nbsp;<h4><a href="">SDNiceDialog</a></h4>
&nbsp;&nbsp;&nbsp;&nbsp;<h4><a href="">SDBottomDialog</a></h4>
&nbsp;&nbsp;&nbsp;&nbsp;<h4><a href="">SDEditDialog</a></h4>
&nbsp;&nbsp;&nbsp;&nbsp;<h4><a href="">SDEnsureDialog</a></h4>
&nbsp;&nbsp;&nbsp;&nbsp;<h4><a href="">SDEnsureSubDialog</a></h4>

<h3>
    <a name="sdcustomdialog" id="sdcustomdialog">一、SDCustomDialog</a>
</h3>
* 使用中，只需要传入自定义的Dialog布局和需要给Dialog设置点击事件的控件即可，如：

```
final SDCustomDialog customDialog = new SDCustomDialog(this, R.layout.dialog_layout, new int[]{R.id.dialog_sure, R.id.dialog_cancel});
        customDialog.setOnCenterItemClickListener(new SDCustomDialog.OnCustomDialogItemClickListener() {
            @Override
            public void OnCustomDialogItemClick(SDCustomDialog dialog, View view) {
                switch (view.getId()) {
                    case R.id.dialog_cancel:
                        customDialog.dismiss();
                        SDToast.toast("取消按钮被点击了");
                        break;
                    case R.id.dialog_sure:
                        customDialog.dismiss();
                        SDToast.toast("确定按钮被点击了");
                        break;
                }
            }
        });
        customDialog.show();
```
* 想要支持更多自定义设置，使用如下构造，了解更多请阅读源码
```
   /**
     * 属性说明
     *
     * 第一个属性 context
     * 第二个属性 layoutResID    自己定义的布局
     * 第三个属性 listenedItems  需要设置点击事件的资源id
     * 第四个属性 animationResId dialog 弹出动画，如果不使用自己的，则传0
     * 第五个属性 isDismiss      按钮点击后是否默认取消dialog {@code true}取消 {@code false} 不取消
     * 第六个属性 position       dialog 显示位置，默认CENTER,不设置时可以传0
     */
final SDCustomDialog customDialog = new SDCustomDialog(this, R.layout.dialog_layout, new int[]{R.id.dialog_sure, R.id.dialog_cancel}, 0, true, Gravity.CENTER);
        customDialog.setOnCenterItemClickListener(new SDCustomDialog.OnCustomDialogItemClickListener() {
            @Override
            public void OnCustomDialogItemClick(SDCustomDialog dialog, View view) {
                switch (view.getId()) {
                    case R.id.dialog_cancel:
                        customDialog.dismiss();
                        SDToast.toast("取消按钮被点击了");
                        break;
                    case R.id.dialog_sure:
                        customDialog.dismiss();
                        SDToast.toast("确定按钮被点击了");
                        break;
                }

            }
        });
        customDialog.show();
```

<h3>
    <a name="" id="">二、SDNiceDialog</a>
</h3>
<h3>
    <a name="" id="">三、SDBottomDialog</a>
</h3>
<h3>
    <a name="" id="">四、SDEditDialog</a>
</h3>
<h3>
    <a name="" id="">五、SDEnsureDialog</a>
</h3>
<h3>
    <a name="" id="">六、SDEnsureSubDialog</a>
</h3>

