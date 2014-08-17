获取日历数据只有一个 API，其访问地址和 Query String 如下：

`https://api.nextday.im/api/calendar?from=20130401&to=20130403`

`from` 和 `to` 分别制定开始日期和结束日期（闭区间）。

如果不指定 `from`，则 `from` 缺省为"今天"；同理，如果不指定 `to`，`to` 的缺省值也为今天。因此，`https://api.nextday.im/api/calendar` 将返回当天的数据。

如果 `from` 的值大于 `to` 的值，Server 将自动调转它们的顺序。

返回结果是一个 JSON 对象（`content-type: application/json`）:

```
{
    "result": {
        '20130401': [Daily Info.],
        '20130402': [Daily Info.],
        '20130403': [Daily Info.]
    },
    "hasMore": "false"
}
```

`result` 包含 `from` - `to` 区间内的[日历数据](./日历数据格式)，如果某天的数据不存在，那么对应的数据值为 `null`，例如: `'20110101': null`。

`hasMore` 表示是否还有更多数据没有返回。如果调用者请求的区间范围较大（大于30天），那么 Server 不会一次都返回，将仅仅返回头 30 天的数据，并且通过 `hasMore` 告诉调用者是否还有数据未返回。

## without

由于日历数据信息比较大，调用者可以根据自己的需要，排除掉某些信息的返回，例如:

`https://api.nextday.im/api/calendar?from=20130401&to=20130403&without=thumbnail,video`

这样，返回的日历数据中将不包含缩略图和视频有关的信息。`without` 参数仅对日历数据的第一级属性有效，大小写相关。如果属性名不存在，也不会报错（直接忽略掉）。