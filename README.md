# 🎄 星愿冬夜 · 3D 交互圣诞树

一棵可以亲手装扮、会发光、会唱歌的 3D 粒子圣诞树，装扮好之后还能生成专属贺卡链接或海报，分享给想祝福的人。

👉 **在线体验：<https://danicahhh.github.io/interactive_christmas_tree/>**

![预览图](og-image.jpg)

## ✨ 功能特色

- **3D 粒子圣诞树**：拖动旋转、自动旋转，配上飘落的雪花和树顶的伯利恒之星
- **自定义装扮**
  - 4 套主题：经典红金、梦幻粉紫、北欧极简、姜饼童话
  - 树身配色：经典翠绿、冰霜雪白、樱花粉雾、星空幽蓝
  - 树顶星：伯利恒金、极光水晶、甜心粉星、经典红星
  - 灯光模式：暖光、赛博、冰蓝、彩虹、呼吸、关闭
- **亲手挂挂件**：彩球、铃铛、拐杖糖、姜饼人、礼盒、雪花，轻点树冠就能挂上，支持撤销和清空
- **八音盒**：内置《铃儿响叮当》《圣诞快乐》《平安夜》，纯 Web Audio 合成，不加载外部音频
- **降雪调节、星光绽放特效、随机暖心祝福礼盒**
- **分享贺卡**
  - 生成专属链接：收件人、署名、祝福语、装扮和曲目都编码在链接里，对方打开就能看到你装扮的树
  - 生成祝福海报：3 种海报风格，可以直接保存图片

## 🚀 本地运行

项目只有一个 `index.html`，没有任何外部依赖：

```bash
git clone https://github.com/Danicahhh/interactive_christmas_tree.git
cd interactive_christmas_tree
open index.html        # macOS；也可以直接双击文件
```

如果要测试分享链接，建议起一个本地服务器：

```bash
python3 -m http.server 8000
# 然后访问 http://localhost:8000
```

## 🛠 技术栈

- 原生 HTML / CSS / JavaScript（单文件，零依赖）
- Canvas 2D 实现 3D 粒子投影渲染
- Web Audio API 合成八音盒音乐
- GitHub Pages 部署

## 📁 项目结构

```
.
├── index.html     # 全部页面、样式与逻辑
├── og-image.jpg   # 分享链接预览图
└── README.md
```
