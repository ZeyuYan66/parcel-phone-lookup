# Parcel Phone Lookup

用本人或已获授权的收件手机号，在已登录的网页账号里查快递。结果按在途、已签收和异常分类，重复运单只保留最新状态。页面查不到记录时，不能据此断定没有包裹。

## 安装与使用

1. 准备支持 Skill 的客户端和能复用登录状态的 `browser-skill` / `bsk`。把本仓库放在 `$CODEX_HOME/skills/parcel-phone-lookup`。
2. 在仓库目录运行 `Copy-Item config.example.json config.local.json`。将 `portal_url` 改成你授权的查件网页。默认入口是菜鸟，实际可用功能取决于账号。
3. 示例请求为“请用 $parcel-phone-lookup 查询我的在途和已签收快递”。按提示提供查询条件。密码、短信验证码和扫码验证只在平台页面完成。

## 范围与隐私

- 仅读取当前查询所需字段，默认隐藏手机号中间四位。不保存登录信息、页面截图或查询结果。用户明确要求导出时仅保存脱敏结果。
- 不绕过登录、限流和付费限制，不执行签收、改址、退货或投诉。
- 可选的快递100轨迹补全默认关闭。只有拿到承运商和运单号、配置并授权服务后，才将 `enable_kuaidi100_enrichment` 设为 `true`。API 密钥只放在本地环境变量 `KUAIDI100_API_KEY` 中。付费前单独确认。

请遵守平台规则和隐私要求。本项目与上述平台和承运商没有隶属关系。

## 本地检查

在已设置 `CODEX_HOME` 的 PowerShell 中运行以下命令。真实查询需账号本人授权，私密数据不得提交。

```powershell
python "$env:CODEX_HOME/skills/.system/skill-creator/scripts/quick_validate.py" .
```

[MIT License](LICENSE)
