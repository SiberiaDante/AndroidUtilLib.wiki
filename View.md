<h2 name="SDRatingBarView" id="SDRatingBarView">SDRatingBarView评分组件相关View</h2>
    <table>
        <tr>
            <th colspan="2">SDRatingBarView评分组件相关View</th>
        </tr>
        <tr>
            <td>sd_normalStar</td>
            <td>默认组件图片</td>
        </tr>
        <tr>
            <td>sd_selectStar</td>
            <td>选中组件图片</td>
        </tr>
        <tr>
            <td>sd_starNum</td>
            <td>组件的总数量</td>
        </tr>
        <tr>
            <td>sd_starPadding</td>
            <td>组件的间隔</td>
        </tr>
        <tr>
            <td>setInitRate(int rate)</td>
            <td>设置组件选中个数</td>
        </tr>
        <tr>
            <td>ratingBar.setonRateSelectedListener(
                    new SDRatingBarView.OnRateSelectedListener() {
                            @Override
                            public void onRateSelect(int rate) {
                                SDLogUtil.i("m1Ku", "当前选择级别是" + rate + "级");
                            }
                        });
            </td>
            <td>触摸选中组件个数的监听回调</td>
        </tr>
    </table>
