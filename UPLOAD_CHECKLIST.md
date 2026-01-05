# 📤 GitHub 上传文件清单

## ✅ 应该上传的文件

### 📄 必须上传（核心文件）

```
✓ README.md                  # 项目说明（最重要）
✓ LICENSE                    # MIT 许可证
✓ CONTRIBUTING.md            # 贡献指南
✓ TODO.md                    # 项目清单
✓ .gitignore                 # Git 配置
```

### 🌐 HTML 文件（全部上传）

```
✓ tiedao.html                # 主模型查看器
✓ viewer_2d_to_3d.html       # 2D/3D 联动查看器
✓ zuobiao.html               # 坐标查看器
✓ dix.html                   # 校园模型查看器
✓ 2_liangmian.html           # 两面查看器
✓ 终极.html                   # 终极版本查看器
```

### 📚 文档文件（全部上传）

```
✓ docs/
  ├─ workflow.md             # 航拍技术流程
  ├─ modeling-process.md     # 建模技术详解
  └─ images/                 # 截图目录（需要你添加图片）
      ├─ screenshot1.jpg
      ├─ screenshot2.jpg
      └─ ...
```

### 🗂️ 数据文件（选择性上传）

```
✓ Block_7 (merged block) - AT.kml   # KML 坐标数据（142KB，可上传）
✓ kml_points.csv                    # CSV 坐标数据（8KB，可上传）
✓ kml_summary.txt                   # 坐标汇总（411B，可上传）
```

### 🖥️ Cesium 库（建议上传）

```
✓ Cesium/                   # Cesium.js 库（必需，否则无法运行）
   ├─ Assets/
   ├─ Core/
   ├─ DataSources/
   ├─ Renderer/
   ├─ Scene/
   ├─ Shaders/
   ├─ ThirdParty/
   └─ Widget/
```

**注意：** Cesium 目录较大（约100-200MB），建议上传以便项目可以离线运行。

### 🏗️ 三维模型（重要）

```
✓ Productions/              # 三维模型目录（必需）
  ├─ Production_1/          # 东门新区模型
  │   └─ Scene/
  │       ├─ Data/         # 3D Tiles 数据
  │       └─ Production_1.json
  └─ Production_2/          # 主校区模型
      └─ Scene/
          ├─ Data/
          └─ Production_2.json
```

**建议：**
- ✅ 上传优化后的 3D Tiles 格式（.json + .b3dm）
- ❌ 不要上传原始 OSGB/OBJ 格式（已在 .gitignore 中配置）
- ✅ 如果文件太大，可以考虑使用 Git LFS

---

## ❌ 不应该上传的文件

### 🚫 已被 .gitignore 排除的文件

```
✗ *.ccm                     # ContextCapture 项目配置（包含敏感信息）
✗ *.ccm.bak                 # 配置备份
✗ Project files/            # 原始项目文件（太大，包含中间文件）
  ├─ Block_2/ ~ Block_9/    # 原始数据块
  ├─ Basemaps/              # 底图数据
  ├─ PointClouds/           # 原始点云（太大）
  ├─ keypoints/             # 关键点文件
  └─ previews/              # 预览图

✗ yglc/                     # 其他项目目录（如果不是本项目的一部分）
  ├─ Productions/
  └─ Project files/

✗ 测试ip.py                 # 测试脚本（与项目无关）
✗ .claude/                  # Claude Code 配置目录
```

### 🚫 不应上传的文件类型

```
✗ 原始航拍照片（.jpg, .raw）     # 太大，建议保留在本地
✗ 原始点云数据（.las, .laz）     # 太大
✗ 中间模型文件（.osgb, .obj）    # 已转换，不需要
✗ 临时文件（.tmp, .log）         # 不需要
✗ 个人配置文件（.ccm）           # 包含敏感信息
```

---

## 📊 文件大小参考

### 预估上传大小

| 目录/文件 | 大小 | 是否上传 |
|-----------|------|---------|
| README.md | 10 KB | ✅ 必须 |
| Cesium/ | 100-200 MB | ✅ 推荐 |
| Productions/Production_1/ | 50-200 MB | ✅ 必须 |
| Productions/Production_2/ | 50-200 MB | ✅ 必须 |
| HTML 文件 | ~100 KB | ✅ 必须 |
| docs/ | ~50 KB | ✅ 必须 |
| KML + CSV | ~150 KB | ✅ 推荐 |
| **总计** | **~300-600 MB** | |

**注意：** GitHub 免费账户单文件限制 100 MB，仓库总大小建议 1 GB 以内。

---

## 🎯 推荐上传方案

### 方案一：完整上传（推荐）

```bash
# 1. 删除不应上传的文件
# 手动删除或移动到其他位置

# 2. 初始化 Git
git init

# 3. 添加所有文件（.gitignore 会自动排除不需要的）
git add .

# 4. 检查已添加的文件
git status

# 5. 提交
git commit -m "feat: 初始化无人机航拍三维建模项目"

# 6. 推送到 GitHub
git remote add origin https://github.com/your-username/tiedao.git
git push -u origin main
```

### 方案二：最小化上传（如果仓库太大）

如果 Cesium 库导致仓库太大，可以考虑：

**选项A：使用 CDN**
```html
<!-- 在 HTML 文件中修改 -->
<script src="https://cesium.com/downloads/cesiumjs/releases/1.110/Build/Cesium/Cesium.js"></script>
```

**选项B：使用 Git LFS（大文件存储）**
```bash
# 安装 Git LFS
git lfs install

# 跟踪大文件
git lfs track "Cesium/**"
git lfs track "Productions/**/*.b3dm"
git lfs track "Productions/**/*.json"

# 正常提交
git add .gitattributes
git add .
git commit -m "feat: 初始化项目（使用 Git LFS）"
```

**选项C：分仓库存储**
- 主仓库：代码 + 小文件
- 子仓库/Release：Cesium 库 + 模型文件

---

## 📋 上传前检查清单

### ✅ 必须检查

- [ ] 更新 README.md 中的个人信息
- [ ] 更新 LICENSE 文件中的名字
- [ ] 删除或移动敏感文件（*.ccm, *.ccm.bak）
- [ ] 删除或移动无关文件（测试ip.py）
- [ ] 确认 .gitignore 配置正确
- [ ] 检查仓库总大小（建议 < 1GB）

### 🎨 建议添加

- [ ] 在 docs/images/ 添加项目截图
- [ ] 更新 README.md 中的截图链接
- [ ] 添加在线演示链接（GitHub Pages）

---

## 🔍 如何检查哪些文件会被上传

```bash
# 查看将被跟踪的文件
git add --dry-run -A

# 查看文件状态
git status

# 查看 .gitignore 生效情况
git check-ignore -v [文件名]
```

---

## ⚠️ 重要提示

### 1. 不要上传的内容

```
❌ 个人隐私信息（密码、Token、邮箱等）
❌ 超大文件（> 100 MB 的单个文件）
❌ 原始数据（可以保留在本地）
❌ 临时文件和缓存
❌ 其他人的版权文件
```

### 2. 必须保留的文件

```
✅ 所有 HTML 文件（项目的核心）
✅ Cesium 库或 CDN 链接
✅ 三维模型文件（3D Tiles 格式）
✅ 文档文件（README, docs/）
✅ 开源许可证（LICENSE）
```

### 3. 关于 Project files/

这个目录包含原始数据，很大且包含中间文件：
```
❌ 不建议上传整个 Project files/
✅ 如果需要，可以只上传 metadata/
```

---

## 🚀 快速上传命令

```bash
# 1. 进入项目目录
cd d:\tiedao

# 2. 删除不需要的文件（手动）
#    - tiedao.ccm
#    - tiedao.ccm.bak
#    - 测试ip.py
#    - Project files/
#    - yglc/（如果不是项目的一部分）

# 3. 初始化 Git
git init

# 4. 添加所有文件
git add .

# 5. 检查状态
git status

# 6. 提交
git commit -m "feat: 初始化无人机航拍三维建模项目

- 完成500+张航拍照片采集
- 使用ContextCapture完成三维建模
- 开发基于Cesium.js的Web可视化平台
- 添加完整技术文档

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"

# 7. 添加远程仓库（先在 GitHub 创建仓库）
git remote add origin https://github.com/your-username/tiedao.git

# 8. 推送
git branch -M main
git push -u origin main
```

---

## 📞 需要帮助？

如果在上传过程中遇到问题：

1. **仓库太大**：使用 Git LFS 或分离仓库
2. **文件被忽略**：检查 .gitignore 配置
3. **上传失败**：检查网络和文件大小限制
4. **模型无法加载**：检查文件路径是否正确

---

**建议：先在 GitHub 创建一个空仓库，然后按照上面的步骤上传。**
