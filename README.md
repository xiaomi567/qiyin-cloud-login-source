# 栖音音乐手机版 · 云播推荐 + 登录接口（完整版在线源码）

> 独立仓库，与「气泡水Pro」完全隔离：不共用更新链接、不共用仓库、不改动任何线上服务。
> 源码为栖音音乐手机版（Flutter / Dart）完整可编译工程，**云播推荐**与**四家平台登录接口**为本次交付重点，其他模块为编译依赖一并保留。

---

## 一、这是什么

栖音音乐手机版是一款 Flutter 在线音乐客户端。本仓库是它的**完整源码快照**，其中包含两套你点名要的核心能力：

| 能力 | 说明 | 核心源码 |
| --- | --- | --- |
| **云播推荐** | QQ音乐 / 网易云 / 酷狗 / 汽水 四家「每日 30 首」个性化推荐，未登录自动退回各家热歌榜兜底；支持当天缓存、手动刷新「换一批」、长按加入歌单、点歌直达播放页 | `lib/services/cloud_daily_service.dart`、`lib/ui/widgets/cloud_daily_section.dart`、`lib/ui/pages/cloud_daily_page.dart` |
| **我的歌单** | 复用云播推荐同一份登录态，读取四家平台创建/收藏的歌单 | `lib/services/cloud_playlist_service.dart`、`lib/ui/widgets/cloud_playlist_section.dart` |
| **登录接口** | 四种登录方式：QQ 网页 Cookie、网易云网页登录、酷狗扫码、汽水扫码（车机网关） | `lib/services/cloud_music_service.dart`、`lib/services/qishui_login.dart`、`lib/ui/pages/*_login_page.dart` |

云播推荐与登录接口的完整地址、参数、鉴权字段见 **[接口速查.md](接口速查.md)**。

## 二、直接用起来（3 步）

### 1. 环境
- Flutter `3.41+`（Dart `^3.12.2`）、Android SDK 21+
- 网络：可访问公网（源码内的插件/音源/网关地址均为公网真实地址）

### 2. 拉取依赖并运行
```bash
cd qiyin-cloud-login-source
flutter pub get
flutter run
```

> 工程已自带 `android/` 平台骨架与 `assets/` 资源（JS 运行时、平台图标、赞助图）。
> 若本机 Flutter 版本与工程不一致导致平台目录报错，可先备份 `lib/` 与 `pubspec.yaml` 后执行
> `flutter create --org com.miumusic --project-name miu_music .` 补齐平台文件，再 `flutter pub get`。
> 首次运行需要联网让音源插件热更新到最新脚本。

### 3. 关键配置（都已配好，一般无需改）

所有敏感配置集中在 `lib/core/secret.dart`，以**密文 + 运行时异或还原**存储，
源码里看不到明文。当前已配置好的值：

| 配置 | 当前值 | 用途 |
| --- | --- | --- |
| `shareCode` | `BDLSORVVFW` | 公网网关分享码 |
| `gatewayHost` | `a27cf1dbf2c75f88d.app.workbuddy.host` | 取流 / 云更新 / 登录网关 |
| `shareParam` | `sharecode=BDLSORVVFW` | 网关请求公共参数 |

要改成你自己的服务：在 `secret.dart` 中用同样的 `dec(base64)` 编码方式替换对应密文即可（编码工具见文末）。
云播推荐与登录接口**调用的是各平台官方接口**（`music.163.com`、`u.y.qq.com`、`gateway.kugou.com`、`api.qishui.com`），
不依赖我方服务器，拿到源码即可独立工作。

---

## 三、云播推荐是怎么工作的

`CloudDailyService`（`lib/services/cloud_daily_service.dart`）按平台统一封装「每日推荐」：

```
CloudDailyProvider:  qq / netease / kugou / qishui
        │  fetchDaily(provider)
        ▼
  ① 有登录态 → 拉各家「每日推荐」真实接口（个性化）
        │  失败 / 未登录
        ▼
  ② 热歌榜兜底（各家公开榜单 30 首，保证不空窗）
        │
        ▼
  ③ 当天缓存（clouddaily.cache.<平台>.<日期>），0 点自动换新
```

- **QQ音乐**：`musicu.fcg` 的 `music.recommend.RecommendFeed/get_recommend_feed`，取 subtype 510 卡片；用 `uin + qm_keyst` 鉴权。
- **网易云**：`/api/v3/discovery/recommend/songs`，用 `MUSIC_U` Cookie 鉴权。
- **酷狗**：`gateway.kugou.com` 的 `/everyday_song_recommend`，用 `userid + token` 鉴权；网关签名与「我的歌单」共用同一台设备号。
- **汽水**：复用汽水漫游的车机网关扫码登录，「推荐 + 熟悉」两条流交错取 30 首。

手动刷新时如果平台当天返回的还是同一批，会从两张榜单里轮换，保证「换一批」有感知。

## 四、登录接口是怎么工作的

| 平台 | 登录方式 | 鉴权产物 | 落地 Cookie / 会话 |
| --- | --- | --- | --- |
| QQ音乐 | 内嵌网页登录（`y.qq.com` 等域名放行） | `uin` + `qm_keyst` | `clouddaily.qq.cookie` |
| 网易云 | 内嵌网页登录 / Cookie | `MUSIC_U` | `cloudmusic.netease.cookie` |
| 酷狗 | 扫码（`login-user.kugou.com/v2/qrcode` + `/get_userinfo_qrcode`，appid 1005） | `userid` + `token` | `cloudmusic.kugou.cookie` |
| 汽水 | 扫码（`api.qishui.com/passport/web/get_qrcode/`），车机网关确认 | 网关会话 token | 车机网关会话 |

登录态统一存 `SharedPreferences`，云播推荐、我的歌单、云盘三处**共用同一份凭据**，登一次全生效。

---

## 五、目录结构

```
lib/
├── core/
│   ├── secret.dart              网关域名/分享码（密文，运行时还原）
│   └── app_config.dart          所有接口地址、插件地址、版本与更新日志
├── models/music_track.dart      曲目模型（四家平台字段统一）
├── services/
│   ├── cloud_daily_service.dart   ★ 云播推荐核心（四家日推 + 兜底 + 缓存 + 换一批）
│   ├── cloud_playlist_service.dart★ 我的歌单（复用云播登录态）
│   ├── cloud_music_service.dart   ★ 网易/酷狗登录、Cookie、云盘、取流签名
│   ├── qishui_login.dart          ★ 汽水扫码登录（二维码 + 轮询 + 用户信息）
│   ├── qishui_car.dart             汽水车机网关（云播推荐/漫游共用）
│   ├── account_service.dart        账号信息
│   └── player_service.dart         播放队列（云播点歌直达依赖）
└── ui/
    ├── widgets/cloud_daily_section.dart  ★ 首页云播推荐卡片
    ├── widgets/cloud_playlist_section.dart★ 我的歌单卡片
    └── pages/*_login_page.dart           ★ 四家登录页
```

★ = 本次交付重点模块；其余为编译/运行所必需的依赖文件。

---

## 六、常见问题

**Q：云播推荐显示的是热歌榜不是每日推荐？**
A：说明该平台未登录或接口临时失败。扫码/网页登录后即为个性化日推；接口失败时保留上次结果并提示。

**Q：点「换一批」没变化？**
A：每天 0 点平台才整体更新日推；手动刷新会保留前 3 首核心推荐，其余 27 首从两张榜单轮换。

**Q：换成自己的网关？**
A：改 `secret.dart` 三处密文即可。`dec()` 的编码是「明文 UTF-8 字节 → 逐字节异或 key → 再异或 `(salt + i)` → base64」，工具见下。

<details>
<summary>secret 密文编码小工具（Dart）</summary>

```dart
import 'dart:convert';
const keyA = [0x71,0x59,0x33,0x6B,0x4C,0x6D,0x39,0x5A];
const keyB = [0x78,0x32,0x54,0x72,0x37,0x56,0x62,0x4E];
const salt = 0x5A;
String enc(String plain) {
  final key = [...keyA, ...keyB];
  final raw = utf8.encode(plain);
  final out = <int>[];
  for (var i = 0; i < raw.length; i++) {
    out.add((raw[i] ^ key[i % key.length]) ^ ((salt + i) & 0xFF));
  }
  return base64.encode(out);
}
```
</details>

---

## 七、免责声明

本项目仅用于 Flutter 技术学习与插件协议研究，音频 / 歌词 / 封面均来自第三方公开接口，
不存储任何版权内容。请勿用于商业用途，并遵守各平台服务条款。
