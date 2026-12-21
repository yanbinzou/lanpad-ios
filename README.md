# LANPad iOS

基于 [VoidLink](https://github.com/The-Fried-Fish/VoidLink-previously-moonlight-zwm) 的 iPad 局域网 Sunshine 客户端试验。复用原生触控编辑器，增加 13 键布局并限制串流目标为私有 IPv4。与网易及 UU 无关，不包含其代码或资源。

## 状态
源码候选，未通过 iPad 真机、断 WAN 或帧率验收。CI 只跑未签名的 iPhoneOS 编译并保存日志，**不会发布可安装的 IPA**。

## 对应源码与构建
上游固定提交 `af4df437642aa2df541565b90e3ed5847120cbfb`。仓库内 `0001-LANPad-source.patch` 是全部修改，应用后为 `31fdaae16a32a970e4bd014eac25ec37950a70ec`。工作流自动获取固定上游、初始化固定依赖，并分别测试原版和 LANPad。手动复跑：Actions → LANPad iPhoneOS compile check → Run workflow。

保留上游 GPL‑3.0 和署名；详见 [LICENSE](LICENSE.txt) 与 [NOTICE](NOTICE.md)。
