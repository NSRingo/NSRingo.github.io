# ⚙️ 偏好面板

iRingo 的[偏好面板](https://nsringo.github.io/preferences/)用于配置已安装的 WeatherKit、MapKit 和 TVKit 脚本模块，无需安装 BoxJs。面板使用 [PreferencePanes 配置模板](https://github.com/NSNanoCat/PreferencePanes)。

## 进入设置页面

1. 安装并启用支持偏好面板的脚本模块。可选 [WeatherKit](./Weather/weather-kit)（v4.1.1 起）、[MapKit](./GeoServices/map-kit)（开发版）或 [TVKit](./apple-tv)。纯 Rewrite 订阅不提供面板。
2. 在安装模块的设备上保持代理工具运行，确认模块已启用。模块会将 `nsringo.github.io` 纳入 HTTPS 解密范围，用于面板配置和本机存储 API，无需另行添加该域名。
3. 点击官网导航栏的「偏好面板」，也可直接用浏览器打开 <https://nsringo.github.io/preferences/>。
4. 选择显示版本号的模块入口进入面板。修改选项后自动保存，重新进入可核对已保存的值。

设置保存在当前代理工具的持久化存储中，与 BoxJs 共用原有设置。更换设备或代理工具后，设置不会自动同步。请从官网进入设置，天气、地图和 TV App 内没有面板入口。

MapKit 在 iOS 27.2 及以上版本受证书固定限制。即使面板能显示版本、保存设置，也无法改写受保护的地图请求。

入口显示「未安装」或无法打开时，请检查模块是否已更新并启用、浏览器流量是否经过该代理工具，以及 `nsringo.github.io` 的 HTTPS 解密是否正常。仅打开网页不能代替安装模块。

## 配置来源与优先级

支持面板的新版模块默认采用「持久化存储优先」（`Storage=PersistentStore`）：在线面板或 BoxJs 保存的设置优先，其次使用模块参数，最后回退到脚本默认值。

如需优先使用模块参数，请在代理工具的模块参数中将「储存配置类型」设为 `Argument`。旧安装中已保存的配置类型不会随模块更新自动改变。若选择 `database`，仅脚本默认值生效。使用在线面板前，请确认配置类型为 `PersistentStore`。

## 使用 BoxJs 配置

BoxJs 仍可配置相同的持久化设置，安装与订阅方法见 [BoxJs 指南](./box-js)。在线面板和 BoxJs 修改的是同一份数据，后保存的值生效。
