# 一沐洗护会员管理系统

一款专为洗衣店设计的会员管理与消费记录系统，支持会员办卡、消费记录、凭证打印等功能。

## 功能特性

### 会员管理
- 新办会员卡（充值办卡）
- 会员信息查询
- 会员余额管理
- 会员消费历史记录

### 消费管理
- 消费录入（支持多件衣物）
- 消费历史查询
- 消费明细查看（点击流水号）
- 瑕疵记录（红渍、咖啡渍等）

### 凭证打印
- 消费凭证打印（57mm热敏纸）
- 办卡凭证打印
- 条形码生成（CODE39格式）
- 模板对齐（与实体店凭证一致）

## 技术栈

- **前端**: 纯HTML + CSS + JavaScript（单文件应用）
- **条形码**: JsBarcode v3.11.6
- **数据存储**: localStorage（浏览器本地存储）
- **打印**: 浏览器打印API（57mm热敏纸）

## 快速开始

### 1. 下载项目

```bash
git clone https://github.com/yourusername/yimu-wash-care-member-system.git
cd yimu-wash-care-member-system
```

### 2. 运行项目

直接用浏览器打开 `index.html` 文件即可运行。

**推荐方式**：使用本地服务器运行（避免CORS问题）

```bash
# 使用 Python 启动本地服务器
python -m http.server 8080

# 或使用 Node.js
npx http-server -p 8080
```

然后访问：`http://localhost:8080`

### 3. 使用说明

1. **办卡**：进入"办卡管理"标签页，填写会员信息并充值
2. **消费**：进入"消费记录"标签页，选择会员，添加消费项目
3. **打印**：在"凭证打印"标签页选择记录，预览并打印凭证

## 项目结构

```
yimu-wash-care-member-system/
├── index.html              # 主应用文件（单文件）
├── JsBarcode.all.min.js   # 条形码生成库（本地）
├── README.md              # 项目说明文档
├── .gitignore             # Git忽略文件
└── LICENSE                # 开源协议（可选）
```

## 数据说明

- **数据存储**: 使用浏览器 `localStorage` 本地存储
- **Demo数据**: 首次加载会自动创建示例数据（李女士 X00014）
- **数据导出**: 可通过浏览器开发者工具导出 `localStorage` 数据

## 打印设置

### 57mm热敏纸打印设置

1. 打开凭证预览
2. 点击"打印"按钮
3. 在打印设置中：
   - 纸张大小：自定义 57mm × 100mm
   - 边距：无
   - 缩放：100%

## 注意事项

1. **数据备份**: 定期导出 `localStorage` 数据，避免浏览器清理导致数据丢失
2. **多设备同步**: 当前版本不支持多设备数据同步（需手动导出导入）
3. **浏览器兼容**: 推荐使用 Chrome / Edge 最新版本

## 开发计划

- [ ] 数据导出/导入功能
- [ ] 多设备数据同步（云端存储）
- [ ] 统计分析报表
- [ ] 微信小程序版本

## 贡献指南

欢迎提交 Issue 和 Pull Request！

## 许可证

MIT License

## 联系方式

- 项目地址：https://github.com/yourusername/yimu-wash-care-member-system
- 问题反馈：https://github.com/yourusername/yimu-wash-care-member-system/issues

---

**一沐洗护 · 鑫耀光环Live店**
