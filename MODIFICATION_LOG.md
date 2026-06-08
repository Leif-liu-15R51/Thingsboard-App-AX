# 修改记录

日期：2026-06-08

## 本次修改内容

1. 应用图标与品牌名称替换
   - 使用 `F:\47--Thingsboard\flutter_thingsboard_app-release-1.7.0\downloaded-image.png` 替换应用图标资源。
   - 更新资源文件：
     - `assets/branding/icon_filled.png`
     - `assets/branding/icon_foreground.png`
     - `assets/branding/icon_monochrome.png`
     - `assets/images/company_logo.png`
   - Android 默认应用名改为“昕钰科技”。
   - iOS 默认应用名改为“昕钰科技”。
   - Flutter 国际化标题 `appTitle` 改为“昕钰科技”。

2. 去除启动与加载过程中的 ThingsBoard 图标
   - 原生启动页去除 ThingsBoard 图片，仅保留白色背景。
   - 应用内自定义 ThingsBoard 旋转加载图标替换为 Flutter 默认圆形加载条。

3. 去除登录页品牌标识
   - 移除登录页面左上角的 ThingsBoard 图标和 ThingsBoard 字体。

4. 去除登录后内部 ThingsBoard 图标
   - 移除 Dashboard 顶部栏的 ThingsBoard Logo。
   - 移除区域选择页面的 ThingsBoard 大 Logo。
   - 确认代码中不再引用以下内部 ThingsBoard 品牌图标：
     - `thingsBoardWithTitle`
     - `thingsboard`
     - `thingsboardOuter`
     - `thingsboardCenter`
     - `thingsboardBigLogo`

## 执行过的生成命令

```bash
flutter pub run flutter_launcher_icons
flutter pub run flutter_native_splash:create
```

## 验证结果

已执行静态检查：

```bash
flutter analyze
```

结果：

```text
No issues found!
```

---

## 2026-06-08 图标二次替换

1. 使用新版图标文件替换当前应用图标资源：
   - 来源文件：`F:\47--Thingsboard\flutter_thingsboard_app-release-1.7.0\downloaded-image1.png`
   - 更新资源文件：
     - `assets/branding/icon_filled.png`
     - `assets/branding/icon_foreground.png`
     - `assets/branding/icon_monochrome.png`
     - `assets/images/company_logo.png`

2. 重新生成 Android / iOS 原生启动图标：

```bash
flutter pub run flutter_launcher_icons
```

3. 验证结果：

```bash
flutter analyze
```

结果：

```text
No issues found!
```
