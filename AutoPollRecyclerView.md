# 跑马灯样式的RecyclerView

1. 布局文件
``` xml
<com.sdwfqin.quicklib.view.recyclerview.AutoPollRecyclerView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/recycler"
    android:layout_width="match_parent"
    android:layout_height="match_parent"/>
```
2. Adapter

`BaseAutoPollAdapter`是对`RecyclerView.Adapter`的简易封装，如果想要自己定义`Adapter`请注意`onBindViewHolder`与`getItemCount`实现。

``` java
public class ListPollAdapter extends BaseAutoPollAdapter<String> {

    public ListPollAdapter(int layoutResId, List<String> data) {
        super(layoutResId, data);
    }

    @Override
    protected void convert(BaseViewHolder helper, String item) {
        helper.setText(R.id.k, item);
    }
}
```

3. Activity中的使用

``` java
List<String> list = new ArrayList<>();
for (int i = 0; i < 5; ) {
    list.add(" Item: " + ++i);
}
ListPollAdapter adapter = new ListPollAdapter(R.layout.item_home_auto_poll, list);
mAutoPollRecyclerView.setLayoutManager(new LinearLayoutManager(mContext, LinearLayoutManager.VERTICAL, false));
mAutoPollRecyclerView.setAdapter(adapter);
mAutoPollRecyclerView.start();
```