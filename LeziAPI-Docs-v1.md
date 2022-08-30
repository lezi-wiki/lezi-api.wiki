**Sorry, currently we only have Chinese documents, English documents are not translated at the moment**

注：如果想单纯看一些搞笑言语，请使用text类型的API；如果想要代码中调用还是建议JSON类型的API；Global模式仅支持JSON类型的API，是基于整个数据库文件进行随机检索，不分来源和说出言语的人。

---

## JSON

- **/api/v1/{namespace}/json**

GET POST

| 参数  | 示例  |
| --- | --- |
| namespace：乐子来源 | QingSong ，Thermal |

Return Example:

```json
{
    "code":200,
    "message":"OK",
    "data":{
        "ns":"QingSong",
        "speaker":"Spruce sapling",
        "text":"我在酝酿着一场巨变"
    }
}
```

[点此尝试](https://api.lezi.wiki/api/v1/QingSong/json)

---

- **/api/v1/speaker/{speaker}/json**

GET POST

| 参数  | 示例  |
| --- | --- |
| speaker：说出该乐子言语的人 | Spruce sapling，Thermal code |

Return Example:

```json
{
    "code":200,
    "message":"OK",
    "data":{
        "ns":"QingSong",
        "speaker":"Spruce sapling",
        "text":"I love HTML"
    }
}
```

[点此尝试](https://api.lezi.wiki/api/v1/speaker/Spruce%20sapling/json)

---

## Text

- **/api/v1/{namespace}/text**

GET POST

| 参数  | 示例  |
| --- | --- |
| namespace：乐子来源 | QingSong ，Thermal |

Return Example:

```
我在酝酿着一场巨变
```

[点此尝试](https://api.lezi.wiki/api/v1/QingSong/text)

---

- **/api/v1/speaker/{speaker}/text**

GET POST

| 参数  | 示例  |
| --- | --- |
| speaker：说出该乐子言语的人 | Spruce sapling，Thermal code |

Return Example:

```
他在你群里面暴露我住址
```

[点此尝试](https://api.lezi.wiki/api/speaker/v1/Spruce%20sapling/text)

---

## Global

**/api/v1/global**

GET POST

Return Example:

```json
{
    "code":200,
    "message":"OK",
    "data":{
        "ns":"QingSong",
        "speaker":"Spruce sapling",
        "text":"十六进制前面没有#吗？#FFF0000不是前面有#？"
    }
}
```

[点此尝试](https://api.lezi.wiki/api/v1/global)