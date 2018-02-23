# 目录

* [SDCustomDialog](#sdcustomdialog)
* [SDNiceDialog](#sdnicedialog)
* [SDBottomDialog](#sdbottomdialog)
* [SDEditDialog](#sdeditdialog)
* [SDEnsureDialog](#sdensuredialog)
* [SDEnsureSubDialog](#sdensuresubdialog)

<h3 name="sdcustomdialog" id="sdcustomdialog">一、SDCustomDialog</h3>

* 使用中，只需要传入自定义的Dialog布局和需要给Dialog设置点击事件的控件即可，如：

    ```
    final SDCustomDialog customDialog = new SDCustomDialog(this, R.layout.dialog_layout, new int[]{R.id.dialog_sure, R.id.dialog_cancel});
            customDialog.setOnCenterItemClickListener(new SDCustomDialog.OnCustomDialogItemClickListener() {
                @Override
                public void OnCustomDialogItemClick(SDCustomDialog dialog, View view) {
                //默认不处理，点击按钮直接取消Dialog
    //            switch (view.getId()) {
    //                case R.id.dialog_cancel:
    //                    SDToast.toast("取消按钮被点击了");
    //                    break;
    //                case R.id.dialog_sure:
    //                    SDToast.toast("确定按钮被点击了");
    //                    break;
    //            }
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
         * 第三个属性 listenedIds  需要设置点击事件的资源id
         * 第四个属性 animationResId dialog 弹出动画，如果不使用自己的，则传0
         * 第五个属性 isDismiss      按钮点击后是否默认取消dialog {@code true}取消 {@code false} 不取消
         * 第六个属性 isDismissTouchOut 是否触摸dialog外部区域消失dialog显示
         * 第七个属性 isKeyDownForbid   设置Dialog显示时是否拦截返回键事件
         * 第八个属性 position       dialog 显示位置，默认CENTER,不设置时可以传0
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

* 也可以使用Java代码设置部分属性
    ```
        sdCustomDialog.setIsDismissTouchOut(true);
        sdCustomDialog.setKeyDownForbid(true);
    ```
> * 传入了控件id集合（int[] listenedIds)时，必须要实现 OnCustomDialogItemClickListener 接口


<h3 name="sdnicedialog" id="sdnicedialog">二、SDNiceDialog</h3>

* 基本使用：传入dialog布局即可，可通过holder.getView()获取子控件做相应的处理

    ```
    SDNiceDialog.init()
                    .setLayoutId(R.layout.friend_set_layout)
                    .setConvertListener(new ViewConvertListener() {
                        @Override
                        public void convertView(ViewHolder holder, final BaseNiceDialog dialog) {
                            holder.getView(R.id.tv_friend_label).setOnClickListener(new View.OnClickListener() {
                                @Override
                                public void onClick(View view) {
                                    SDToast.toast("设置备注和标签按钮被点击");
                                    dialog.dismiss();
                                }
                            });

                        }
                    })
                    .setShowBottom(true)
                    .setHeight(310)
                    .show(getSupportFragmentManager());
    ```
* 其他属性说明
    <table>
        <tr>
            <td>.setDimAmount(0.3f)</tr>
            <td>调节灰色背景透明度[0-1]，默认0.5f</tr>
        </tr>
        <tr>
            <td>.setShowBottom(true)</tr>
            <td>是否在底部显示dialog，默认flase</tr>
        </tr>
        <tr>
            <td>.setMargin()</tr>
            <td>dialog左右两边到屏幕边缘的距离（单位：dp），默认0dp</tr>
        </tr>
        <tr>
            <td>.setWidth()</tr>
            <td>dialog宽度（单位：dp），默认为屏幕宽度，-1代表WRAP_CONTENT</tr>
        </tr>
        <tr>
            <td>.setHeight()</tr>
            <td>dialog高度（单位：dp），默认为WRAP_CONTENT</tr>
        </tr>
        <tr>
            <td>.setOutCancel(false)</tr>
            <td>点击dialog外是否可取消，默认true</tr>
        </tr>
        <tr>
            <td>.setAnimStyle(R.style.EnterExitAnimation) </tr>
            <td>设置dialog进入、退出的动画style(底部显示的dialog有默认动画)</tr>
        </tr>
        <tr>
            <td>.show(getSupportFragmentManager())</tr>
            <td>显示dialog</tr>
        </td>
    </table>
<h3 name="sdbottomdialog" id="sdbottomdialog">三、SDBottomDialog</h3>

* 一个仿IOS底部弹窗的dialog，可以添加多个条目，并且支持自定义字体颜色

    ```
        new SDBottomDialog(this).builder()
                        .setTitle("选择").setCancelable(false).setCanceled(true)
                        .addSheetItem("相机", SDBottomDialog.SheetItemColor.Blue, new SDBottomDialog.OnSheetItemClickListener() {
                            @Override
                            public void onClick(int which) {
                            }
                        })
                        .addSheetItem("相册", SDBottomDialog.SheetItemColor.Blue, new SDBottomDialog.OnSheetItemClickListener() {
                            @Override
                            public void onClick(int which) {
                            }
                        })
                        .addSheetItem(...)
                        .show();
    ```

<h3 name="sdeditdialog" id="sdeditdialog">四、SDEditDialog</h3>

* 可编辑的、带确认和取消按钮的Dialog
    ```
    final SDEditDialog dialog = new SDEditDialog(this).builder();
            dialog.setTitle("可编辑Dialog");
            dialog.setCancelable(false);
            dialog.setNegativeButton("取消", new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                }
            });
            dialog.setPositiveButton("确定", new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                    final String msg = dialog.getMsg();
                    SDToast.toast("输入内容为：" + msg);
                    dialog.dismiss();
                }
            });
            dialog.show();
    ```
<h3 name="sdensuredialog" id="sdensuredialog">五、SDEnsureDialog</h3>

* 带标题、取消按钮、确认按钮的弹窗提示Dialog，标题、取消、确认对应的文字可以自定义
    ```
    ensureDialog = new SDEnsureDialog(this).builder()
                    .setGravity(Gravity.CENTER)//默认居中，可以不设置
                    .setTitle("这里是一个标题", ContextCompat.getColor(this,R.color.black))//可以不设置标题颜色，默认系统颜色
                    .setCancelable(false)
                    .setNegativeButton("取消", new View.OnClickListener() {//可以选择设置颜色和不设置颜色两个方法
                        @Override
                        public void onClick(View view) {

                        }
                    })
                    .setPositiveButton("确认", getResources().getColor(R.color.red), new View.OnClickListener() {//可以选择设置颜色和不设置颜色两个方法
                        @Override
                        public void onClick(View view) {
                            ensureDialog.dismiss();

                        }
                    });
            ensureDialog.show();
    ```
<h3 name="sdensuresubdialog" id="">六、SDEnsureSubDialog</h3>

* 确认Dialog，可设置logo、标题、内容
    ```
    final SDEnsureSubDialog sdEnsureSubDialog = new SDEnsureSubDialog(this);//提示弹窗
            sdEnsureSubDialog.setLogo(R.drawable.notice);//设置logo
            sdEnsureSubDialog.setTitle("SiberiaDante");//设置标题
            sdEnsureSubDialog.setContent(getString(R.string.about_me));//设置内容
            sdEnsureSubDialog.getTvSure().setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View v) {
                    sdEnsureSubDialog.cancel();
                }
            });
            sdEnsureSubDialog.show();
    ```

