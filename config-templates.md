# OpenClaw 配置备份

## 邮箱配置示例 (email-manager)

注意：请勿提交真实密码到公开仓库！

```yaml
account:
  email: YOUR_EMAIL@example.com
  password: YOUR_PASSWORD_OR_APP_TOKEN
  imap:
    host: imap.example.com
    port: 993
    ssl: true
  smtp:
    host: smtp.example.com
    port: 465
    ssl: true
    from: YOUR_EMAIL@example.com
```

## Obsidian 配置示例 (obsidian-windows-manager)

```json
{
  "default_vault": "C:\\Users\\用户名\\Documents\\My Notes",
  "auto_backup": true,
  "max_search_results": 100
}
```

## 注意事项
- 配置文件包含敏感信息（密码、授权码）
- 建议仅提交模板文件，真实配置留在本地
- 如需版本控制敏感配置，建议使用环境变量或加密
