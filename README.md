# CNM3Q

App Receipt Control —— Thor / Shu / Anubis 系列应用的收据校验与控制配置仓库。

Forked from [passport4869/YNM3K](https://github.com/passport4869/YNM3K)。

- Author: Dake / Chenqi
- Date: 2018/1/11
- Mail: chen423@yeah.net / dake423@gmail.com

## 应用

| 应用 | App Store |
| --- | --- |
| Thor | https://apps.apple.com/app/id1210562295 |
| Shu | https://apps.apple.com/app/id1282297037 |
| Anubis | https://apps.apple.com/app/id1357644265 |
| Thor + Shu | https://apps.apple.com/app/id1333938041 |
| Thor + Anubis | https://apps.apple.com/app/id1558039064 |
| Thor + Shu + Anubis | https://apps.apple.com/app/id1379995720 |

## 目录结构

按应用和渠道组织，每个目录下按协议版本（v1–v4）存放 JSON 控制文件：

```
.
├── v1/ v2/ v3/ v4/     Thor 正式版配置
├── dev/                 Thor 开发版配置
├── tf/                  Thor TestFlight 版配置
├── py/                  Thor 渠道变体配置
├── shu/                 Shu 配置（正式 / dev / tf / py）
└── anubis/              Anubis 配置（正式 / dev / tf / py）
```

常见文件：

- `control.json` / `ctrl.json`：版本控制配置
- `ignore.json` / `ig.json` / `ig2.json` / `ig3.json`：忽略名单
- `banned.json`：封禁名单

## License

见 [LICENSE](LICENSE)。
