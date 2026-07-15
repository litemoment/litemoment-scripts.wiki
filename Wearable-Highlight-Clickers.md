# Wearable Lite Clickers (Mark highlight during match)

## Option1: Lite Button Clicker (wearable iot hardware by litemoment, $)
   - [Sync Lites](https://www.youtube.com/watch?v=5E7Kuq2Ddmg)
   - [Long Recording and Click Lites Button](https://youtu.be/shwZkDVd3Sw)

## Option 2: webapp.litemoment.com (Web Service, Free)
   - [webapp howto](https://www.youtube.com/watch?v=GRSLn9p5Zzw)

## Option 3: litemoment NX app (Phone App, Free)
   - [Clicker/Agent mode screen button]
---

# Option 4: Flic 2（第三方 IoT 硬件，付费）

Flic 智能按钮官方网站：[www.flic.io](http://www.flic.io/)

## 1. 安装 Flic App

在 iOS 或 Android 上下载并安装 Flic App，按照官网说明完成连接设置。你会在 Flic App 的 **Phone** 选项卡下看到你的按钮。

## 2. 准备 Base64 编码工具

- **iOS**：下载 "Base64 Encoder Decoder"（作者 Ahmad Sattar，含广告）
- **Android**：下载 "Base64 Encoder/Decoder"（作者 Michael Mykhailyk，无广告）
- 或使用在线工具：[base64encode.org](http://base64encode.org)

## 3. 注册账号

在 [webapp.litemoment.com](http://webapp.litemoment.com/) 注册用户，记下刚注册的用户名和密码。

## 4. 生成 Authorization 字符串

1. 将 `用户名:密码` 组合成一个字符串（例如 `publite:publite`）
2. 对该字符串进行 Base64 编码
3. 在编码结果前加上 `Basic `（注意末尾有一个空格），得到最终的 Authorization 字符串

**示例：**

- 原始字符串：`publite:publite`
- Base64 编码后：`cHVibGl0ZTpwdWJsaXRl`
- 最终 Authorization 字符串：`Basic cHVibGl0ZTpwdWJsaXRl`

## 5. 在 Flic App 中配置点击动作

1. 打开 Flic App，点击你要配置的 Flic 按钮
2. 选择一个触发手势（单击 Click、双击 Double Click 或长按 Hold），点击 **+** 图标
3. 选择 **Internet Request**，然后根据端点要求选择 **HTTP Post**

**请求体（Body Text）配置：**

```
eventType=LITE&eventTS=0&devTS=0&devSN=FLIC0313&batLevel=0&evtSource=0&evtCount=0
```

> 你可以使用 `LITE`、`VAR`、`HADD` 类型分别对应 Flic 2 的单击、双击和长按动作。

---

**参考资料：**

- [Flic HTTP Request with Authentication](https://www.sage.uk.net/field-notes/flic-http-request-with-authentication/)
- [Flic Start Guide](https://flic.io/start)
- [SIGNL4 Flic Integration](https://docs.signl4.com/integrations/flic/flic.html)

<img width="800" alt="Flic config" src="https://github.com/litemoment/litemoment-scripts/assets/1862669/86218dd1-7bdd-4a9b-bc2c-2da662e93f7b" />

