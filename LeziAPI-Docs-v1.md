**Sorry, currently we only have Chinese documents, English documents are not translated at the moment**

## Namespace

此 Api 根据 Namespace 获取随机一条数据。

### Gateway

- `GET /api/v1/{namespace}/json` 返回JSON格式
- `GET /api/v1/{namespace}/text` 返回纯文本
- `GET /api/v1/{namespace}/xml`  返回XML格式

### Param

| 参数类型  | 参数        | 示例值      | 用途           |
|-------|-----------|----------|--------------|
| param | namespace | QingSong | 程序将根据指定的NS查找 |


### Response

```json
{
    "code":200,
    "message":"OK",
    "data":{
        "id": "5Rc4",
        "ns":"QingSong",
        "speaker":"Spruce sapling",
        "text":"一心砍一棵树效率才会高，而且质量也高！（注：强行干涉他人活动自由）"
    }
}
```

```xml
<Response>
  <code>200</code>
  <msg>OK</msg>
  <data>
    <Id>Mn6HV</Id>
    <Namespace>QingSong</Namespace>
    <Speaker>Detective_code</Speaker>
    <Text>你们不知道我的实力</Text>
  </data>
</Response>
```

[点此尝试](https://api.lezi.wiki/api/v1/QingSong/json)

## Speaker

根据 Speaker 获取随机一条数据。

### Gateway

- `GET /api/v1/speaker/{speaker}/json` 返回JSON格式
- `GET /api/v1/speaker/{speaker}/text` 返回纯文本
- `GET /api/v1/speaker/{speaker}/xml`  返回XML格式

### Param

| 参数类型  | 参数      | 示例值            | 用途                |
|-------|---------|----------------|-------------------|
| param | speaker | Spruce sapling | 程序将根据指定的Speaker查找 |

### Response

```json
{
    "code": 200,
    "message": "OK",
    "data": {
        "id": "rpFN",
        "ns": "QingSong",
        "speaker": "Spruce sapling",
        "text": "你想想，一个伐木工，同时伐一棵树快，还是两颗树快？懂了吗？效率！（注：强行干涉他人活动自由）"
    }
}
```

```xml
<Response>
  <code>200</code>
  <msg>OK</msg>
  <data>
    <Id>A0cZ</Id>
    <Namespace>QingSong</Namespace>
    <Speaker>Spruce sapling</Speaker>
    <Text>编程平台大战就来了</Text>
  </data>
</Response>
```

[点此尝试](https://api.lezi.wiki/api/v1/speaker/Spruce%20sapling/json)

## Global

在全局中查找随意数据，可指定参数进行筛选。

### Gateway

- `GET /api/v1/global`

### Param

| 参数类型  | 参数      | 示例值            | 用途             |
|-------|---------|----------------|----------------|
| query | format  | json           | 按指定格式返回        |
| query | ns      | QingSong       | 指定搜索的NS范围      |
| query | speaker | Spruce sapling | 指定搜索的Speaker范围 |

### Response

> GET https://api.lezi.wiki/api/v1/global?format=json
```json
{
    "code":200,
    "message":"OK",
    "data":{
        "id":"R2C1",
        "ns":"QingSong",
        "speaker":"Spruce sapling",
        "text":"有些时候，残暴是必须的"
    }
}
```

[点此尝试](https://api.lezi.wiki/api/v1/global)