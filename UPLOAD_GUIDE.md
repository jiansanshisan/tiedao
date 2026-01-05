# 📦 你应该上传的文件 - 简明指南

## 🎯 快速回答

**你应该上传这些文件到 GitHub：**

### ✅ 上传（必需）

```
✅ README.md                    # 项目说明
✅ LICENSE                      # 许可证
✅ .gitignore                   # Git配置
✅ CONTRIBUTING.md              # 贡献指南
✅ TODO.md                      # 待办清单

✅ 所有 HTML 文件               # 核心功能
   ├─ tiedao.html
   ├─ viewer_2d_to_3d.html
   ├─ zuobiao.html
   ├─ dix.html
   ├─ 2_liangmian.html
   └─ 终极.html

✅ Cesium/                      # Cesium库（必需）
   └─ (所有文件)

✅ Productions/                 # 三维模型（核心）
   ├─ Production_1/
   │   └─ Scene/
   │       ├─ Data/
   │       └─ Production_1.json
   └─ Production_2/
       └─ Scene/
           ├─ Data/
           └─ Production_2.json

✅ docs/                        # 技术文档
   ├─ workflow.md
   ├─ modeling-process.md
   └─ images/                  # 截图（需要你添加）

✅ 数据文件
   ├─ Block_7 (merged block) - AT.kml
   ├─ kml_points.csv
   └─ kml_summary.txt
```

---

## ❌ 不要上传

```
❌ tiedao.ccm                  # 配置文件（包含敏感信息）
❌ tiedao.ccm.bak              # 配置备份
❌ Project files/              # 原始数据（太大，约几GB）
❌ yglc/                       # 其他项目（如果不是本项目的）
❌ 测试ip.py                   # 测试脚本
❌ .claude/                    # 编辑器配置
```

---

## 🚀 最简单的上传方法

### 第1步：删除不需要的文件

**手动删除以下文件/文件夹：**
```
❌ 删除这些：
   - tiedao.ccm
   - tiedao.ccm.bak
   - 测试ip.py
   - Project files/（整个文件夹）
   - yglc/（如果不是本项目的）
   - .claude/（整个文件夹）
```

### 第2步：初始化 Git 并上传

```bash
# 进入项目目录
cd d:\tiedao

# 初始化 Git
git init

# 添加所有文件（.gitignore 会自动处理）
git add .

# 检查将上传的文件
git status

# 提交
git commit -m "feat: 初始化无人机航拍三维建模项目"

# 添加远程仓库（先在GitHub创建仓库）
git remote add origin https://github.com/your-username/tiedao.git

# 推送
git branch -M main
git push -u origin main
```

---

## 📊 文件大小说明

### 预估仓库大小

| 文件/目录 | 大小估算 | 说明 |
|----------|---------|------|
| 所有 HTML | ~100 KB | 很小，必须上传 |
| Cesium/ | ~150 MB | 较大，但必须上传 |
| Productions/ | ~200-400 MB | 核心内容，必须上传 |
| docs/ | ~50 KB | 很小，必须上传 |
| **总计** | **~350-550 MB** | 在 GitHub 限制内 |

⚠️ **注意：** GitHub 单个文件不能超过 100 MB

---

## 🔍 如何检查哪些文件会被上传

```bash
# 查看将被跟踪的文件
git add --dry-run -A

# 查看当前状态
git status
```

你应该看到类似这样的输出：

```
✅ 要上传的文件（新文件）：
  new file:   .gitignore
  new file:   CONTRIBUTING.md
  new file:   LICENSE
  new file:   README.md
  new file:   TODO.md
  new file:   Block_7 (merged block) - AT.kml
  new file:   Cesium/...
  new file:   Productions/...
  new file:   docs/...
  new file:   *.html

❌ 不应出现的文件：
  tiedao.ccm           # 如果出现，手动删除
  Project files/       # 如果出现，手动删除
  测试ip.py            # 如果出现，手动删除
```

---

## ⚡ 快速决策树

```
问题：这个文件应该上传吗？

1. 是 HTML 文件吗？
   → 是 ✅ 上传

2. 是 Cesium 库文件吗？
   → 是 ✅ 上传

3. 是 Productions/ 里的模型文件吗？
   → 是 ✅ 上传（.json 和 .b3dm）
   → 否 ❌ 不要上传（.osgb 等原始格式）

4. 是 docs/ 文档吗？
   → 是 ✅ 上传

5. 是 README 或 LICENSE 吗？
   → 是 ✅ 上传

6. 是 .ccm 配置文件吗？
   → 是 ❌ 不要上传

7. 是 Project files/ 里的吗？
   → 是 ❌ 不要上传

8. 是测试脚本或临时文件吗？
   → 是 ❌ 不要上传
```

---

## 🎯 核心原则

**记住这三条：**

1. **传代码和文档** ✅
   - HTML、CSS、JS
   - README、docs

2. **传必需的数据** ✅
   - Cesium 库
   - 优化后的模型（3D Tiles）
   - 坐标数据（KML、CSV）

3. **不传原始数据和大文件** ❌
   - 原始照片
   - 原始点云
   - 项目配置文件
   - 临时文件

---

## 💾 如果仓库太大怎么办？

### 选项1：使用 CDN（推荐新手）

修改 HTML 文件，用 CDN 替代本地 Cesium：

```html
<!-- 替换本地的 Cesium 引用 -->
<script src="https://cesium.com/downloads/cesiumjs/releases/1.110/Build/Cesium/Cesium.js"></script>
<link href="https://cesium.com/downloads/cesiumjs/releases/1.110/Build/Cesium/Widgets/widgets.css" rel="stylesheet">
```

这样就不需要上传 Cesium/ 目录，能减少 ~150 MB。

### 选项2：使用 Git LFS（推荐进阶）

```bash
# 安装 Git LFS
# 下载：https://git-lfs.github.com/

# 初始化
git lfs install

# 跟踪大文件
git lfs track "Cesium/**"
git lfs track "Productions/**/*.b3dm"

# 提交
git add .gitattributes
git add .
git commit -m "feat: 使用 Git LFS"
```

### 选项3：分仓库（不推荐）

- 主仓库：代码 + 文档
- Release：模型文件

---

## 📋 最终检查清单

**上传前必须确认：**

- [ ] ✅ 已更新 README.md 中的个人信息
- [ ] ✅ 已删除 tiedao.ccm 和 tiedao.ccm.bak
- [ ] ✅ 已删除 Project files/ 目录
- [ ] ✅ 已删除测试ip.py
- [ ] ✅ 已删除 .claude/ 目录
- [ ] ✅ 已确认仓库大小 < 1 GB
- [ ] ✅ 已在 docs/images/ 添加截图（可选但推荐）

**全部完成后，执行上传命令：**

```bash
git add .
git commit -m "feat: 初始化项目"
git push -u origin main
```

---

## 🆘 需要帮助？

如果遇到问题，检查以下几点：

1. **文件被忽略？**
   → 检查 .gitignore 配置

2. **仓库太大？**
   → 使用 Git LFS 或 CDN

3. **上传失败？**
   → 检查网络连接和文件大小

4. **模型无法加载？**
   → 检查文件路径是否正确

---

**最简单的做法：直接删除我列出的❌文件，然后 `git add .` 即可！**
