# 🖥️ 三维建模技术详解

本文档详细记录了使用 ContextCapture 进行三维重建的完整技术流程和参数配置。

## 📋 目录

- [软件准备](#软件准备)
- [数据预处理](#数据预处理)
- [空三运算](#空三运算)
- [密集重建](#密集重建)
- [网格生成](#网格生成)
- [纹理映射](#纹理映射)
- [模型优化](#模型优化)
- [格式转换](#格式转换)
- [常见问题](#常见问题)

---

## 🛠️ 软件准备

### 推荐配置

#### 软件版本
- **Bentley ContextCapture Center** v10.18 或更高
- **ContextCapture Photo Inspection**（质量检查工具）
- **CloudCompare**（点云查看和编辑）
- **Blender**（模型编辑，可选）

#### 硬件要求

| 组件 | 最低配置 | 推荐配置 | 专业配置 |
|------|---------|---------|---------|
| CPU | Intel i7-8700K | Intel i9-10900K | AMD Threadripper 3970X |
| 内存 | 32GB DDR4 | 64GB DDR4 3200MHz | 128GB DDR4 3600MHz |
| 显卡 | GTX 1660 Ti 6GB | RTX 3070 8GB | RTX 4090 24GB |
| 硬盘 | 500GB SSD | 1TB NVMe SSD | 2TB NVMe SSD + 4TB HDD |
| 显示器 | 1920×1080 | 2560×1440 | 4K × 2 |

### 软件安装与配置

#### ContextCapture Center 安装
```
1. 下载安装包（Bentley官网）
2. 安装主程序
3. 安装授权服务（Licensing Tool）
4. 激活许可证
5. 配置引擎设置

关键设置：
- 引擎数量：等于物理CPU核心数
- 临时目录：设置到高速SSD
- 缓存大小：建议100GB以上
```

---

## 📂 数据预处理

### 1. 照片整理

#### 目录结构
```
project_root/
├── images/                  # 原始照片
│   ├── mission_01/
│   ├── mission_02/
│   └── ...
├── ground_control/          # 地面控制点（如有）
│   ├── gcp_points.csv
│   └── gcp_photos/
└── metadata/                # 元数据
    └── flight_log.json
```

#### 文件命名规范
```
推荐格式：
YYYYMMDD_HHMMSS_区域_序号.jpg
示例：20240115_093045_主校区_001.jpg

避免：
- 中文文件名
- 特殊字符
- 过长文件名
```

### 2. 照片筛选

#### 质量检查
```
需要删除的照片：
□ 模糊照片（快门慢、运动模糊）
□ 曝光异常（过曝/欠曝）
□ 重复照片
□ GPS信息缺失
□ 对焦不准

批量筛选工具：
- Adobe Lightroom（推荐）
- FastStone Image Resizer
- XnView MP
```

#### EXIF 信息验证
```
必需字段：
- GPS Latitude
- GPS Longitude
- GPS Altitude（可选）
- Camera Model
- Date/Time
- Image Size
- Focal Length

验证工具：
exiftool *.jpg > exif_report.txt
```

### 3. 创建工程

#### 新建工程
```
1. 启动 ContextCapture Center
2. File → New Project
3. 设置工程路径（建议在高速SSD）
4. 设置工程名称

工程目录结构：
project/
├── project.def            # 工程定义文件
├── images/                # 照片链接（不复制）
├── 3d/                    # 三维数据
├── report/                # 报告文件
└── production/            # 生产输出
```

---

## 🎯 空三运算 (Aerial Triangulation)

### 1. 导入照片

#### 导入步骤
```
1. Workspace → Add photos
2. 选择照片文件夹
3. 等待预览生成
4. 检查照片数量和位置
```

#### 导入设置
```
Image Orientation:
  ✓ Automatically read from EXIF
  ✓ Use GPS positions
  ✓ Use camera positions（如可用）

Coordinate System:
  选择：WGS84 (EPSG:4326)
  或：CGCS2000 (EPSG:4490)
```

### 2. 空三参数设置

#### 通用设置
```
General Settings:
  Key points density: 1000（默认）
  Matching strategy: Auto
  Generic options: ✓ 所有选项

具体参数：
- Keypoints density: 高（High）
- Matching pairs: 自动
- Relative constraint: ✓
- Use constraint coordinates: ✓
```

#### 相机标定
```
Camera Calibration:
  Mode: Auto（自动）
  Use EXIF: ✓
  Calibration: Self-calibration（自标定）

如使用RTK无人机：
  ✓ Use RTK data
  Accuracy: 高精度
```

### 3. 提交空三运算

#### 运算流程
```
1. Workspace → Aerial Triangulation → Compute
2. 选择运算引擎（全部）
3. 点击 Submit

阶段：
① Feature extraction（特征提取）  - 10%
② Image matching（影像匹配）     - 30%
③ Bundle adjustment（光束法平差） - 60%
```

#### 运算时间估算
```
500张照片：
- 特征提取：30分钟
- 影像匹配：1小时
- 光束法平差：30分钟
总计：约2小时（i9 + 64GB RAM）
```

### 4. 质量检查

#### 检查报告
```
查看：AT Report
关键指标：
✓ RMS Error < 0.5 pixel（理想）
✓ 相机标定残差 < 1.0 pixel
✓ 连接点数量充足
✓ 重投影误差分布均匀
```

#### 可视化检查
```
1. 3D view 查看 tie points
2. 检查是否有明显错误
3. 查看相机位置
4. 识别异常照片（红色标记）
```

#### 问题处理

| 问题 | 原因 | 解决方法 |
|------|------|---------|
| 大量照片未对齐 | 重叠率不足 | 补充照片 |
| 局部扭曲 | GPS误差大 | 添加控制点 |
| 相机参数异常 | 标定失败 | 重新空三 |
| 运算失败 | 内存不足 | 降低照片质量 |

---

## 🌐 密集重建 (Dense Reconstruction)

### 1. 参数设置

#### 重建模式
```
Reconstruction Settings:
  Mode: High（高质量）
    - Quality: 高
    - Point density: 中高
    - Noise filtering: 中等
```

#### 具体参数
```
General:
  ✓ Compute depth maps
  ✓ Use all photos

Depth Maps:
  Resolution: 1/2（推荐）
  Minimum number of photos: 3
  Consistency check: ✓

Dense Cloud:
  Filtering: Aggressive（激进）
  Outlier removal: ✓
```

### 2. 提交运算

#### 运算时间
```
500张照片，高质量模式：
- 单节点：约6-8小时
- 双节点：约4-5小时
- 四节点：约2-3小时

内存占用：
- 峰值：48-60GB
- 平均：32-40GB
```

#### 监控进度
```
查看：Engine Monitor
关键指标：
- CPU使用率（应 > 80%）
- 内存使用（避免溢出）
- 临时文件大小（预计100-200GB）
```

### 3. 质量评估

#### 点云检查
```
使用 CloudCompare：
1. File → Open → 选择 .ply 点云
2. 检查点云密度
3. 查看噪声情况
4. 导入原始照片对比

评估标准：
✓ 点云密度均匀
✓ 建筑边缘清晰
✓ 噪声点较少
✓ 无明显空洞
```

#### 统计信息
```
查看：Dense Reconstruction Report

理想数据：
- 点云数量：5000万-1亿点
- 点密度：500-1000点/平方米
- 平均点间距：2-5cm
```

---

## 🔷 网格生成 (Mesh Generation)

### 1. 参数设置

#### 网格类型
```
Mesh Type:
  ✓ Textured（带纹理）
  Structure: 无约束（Free）

Mesh Settings:
  Face count: 200万（推荐）
    - 最低：100万（快速预览）
    - 标准：200万（平衡）
    - 高：500万（高质量）
```

#### 优化选项
```
Simplification:
  ✓ Enable simplification
  Target face count: 2,000,000
  Preserve edges: ✓

Repair:
  ✓ Remove non-manifold edges
  ✓ Fill small holes
  ✓ Smooth mesh: 中等
```

### 2. 运算与结果

#### 运算时间
```
500万面片：
- 运算时间：30-60分钟
- 内存占用：20-30GB
- 磁盘占用：5-10GB
```

#### 质量检查
```
查看：Mesh Statistics
关键指标：
✓ 三角形数量：接近设定值
✓ 边缘清晰
✓ 无明显破洞
✓ 法线方向一致
```

---

## 🎨 纹理映射 (Texturing)

### 1. 参数设置

#### 纹理质量
```
Texture Settings:
  Size: 8192（推荐）
    - 快速：4096
    - 平衡：8192
    - 高质量：16384

  Format: JPEG
  Quality: 90
  Color correction: ✓
```

#### 映射选项
```
Mapping:
  Method: Orthographic（正射）
  Coverage: 最大
  Blending: 多视图混合

Gap Filling:
  ✓ Fill gaps
  Method: 智能填充
```

### 2. 特殊处理

#### 遮挡区域处理
```
问题：建筑物侧面纹理模糊

解决方案：
1. 选择 Manual Selection
2. 手动选择最佳照片
3. 重新生成纹理
4. 局部修补
```

#### 水体处理
```
问题：水面纹理闪烁

解决方案：
1. 识别水面区域
2. 设置为无纹理区域
3. 使用纯色填充
4. 或使用特定照片的水面
```

### 3. 输出成果

#### 文件格式
```
标准输出：
- Production_1.obj（网格）
- Production_1.mtl（材质）
- Production_1.jpg（纹理，可能多张）

备选格式：
- .osgb（Cesium原生）
- .gltf / .glb（Web标准）
- .fbx（通用交换）
```

#### 纹理集
```
多个纹理文件：
- Production_1_0.jpg（建筑物）
- Production_1_1.jpg（地面）
- Production_1_2.jpg（植被）

总大小：
- 8K纹理：500MB-2GB
- 4K纹理：200MB-800MB
```

---

## ⚙️ 模型优化

### 1. 模型简化

#### LOD 分级
```
LOD0（最高）：
- 面片数：500万+
- 纹理：8K-16K
- 用途：近距离查看

LOD1（标准）：
- 面片数：200万
- 纹理：4K-8K
- 用途：标准浏览

LOD2（简化）：
- 面片数：50万
- 纹理：2K-4K
- 用途：远景

LOD3（粗糙）：
- 面片数：10万
- 纹理：1K-2K
- 用途：背景
```

#### 简化工具
```
使用 Blender 简化：
1. Import → 选择 .obj
2. Modifiers → Decimate
3. Ratio: 0.5（简化50%）
4. Apply
5. Export → 导出

或使用 CloudCompare：
- Filters → Mesh → Simplification
```

### 2. 纹理优化

#### 纹理压缩
```
格式对比：
JPEG：
- 优点：兼容性好，文件小
- 缺点：有损压缩
- 适用：大部分场景

WebP：
- 优点：更小体积，相近质量
- 缺点：兼容性问题
- 适用：现代浏览器

KTX2：
- 优点：GPU直接解码
- 缺点：格式转换复杂
- 适用：高级应用
```

#### 压缩示例
```
原始纹理：8K × 8K = 64MB × 4张 = 256MB

压缩后：
- JPEG 90%：80MB（减少68%）
- WebP 80%：50MB（减少80%）
- JPEG 70%：40MB（减少84%）
```

### 3. 坐标系统转换

#### 坐标系统
```
常用系统：
- WGS84（EPSG:4326）- GPS全球坐标
- CGCS2000（EPSG:4490）- 中国坐标
- Web Mercator（EPSG:3857）- Web地图
```

#### 转换工具
```
使用 FME（推荐）：
1. 读入：OSGB / OBJ
2. 坐标系统：WGS84
3. 转换：Reproject
4. 输出：3D Tiles

使用 GDAL：
gdal_transform -s_srs EPSG:4326 -t_srs EPSG:4490 input.tif output.tif
```

---

## 🔄 格式转换

### 1. OSGB → 3D Tiles

#### 使用 Cesium ion
```
在线转换：
1. 注册 Cesium ion 账户
2. Upload → 上传 OSGB
3. 选择 3D Tiles 格式
4. 等待转换完成
5. 下载转换结果

优点：
- 无需本地软件
- 自动优化
- 在线托管

缺点：
- 需要付费
- 数据上传
- 有大小限制
```

#### 使用 Cesium ion SDK
```
本地转换：
1. 安装 Cesium ion SDK
2. 配置转换参数
3. 执行转换命令

3d-tiles-tools pipeline \
  --input osgb_model/ \
  --output 3dtiles_model/ \
  --format 3d-tiles

参数配置：
{
  "pipeline": [
    {
      "type": "read_osgb"
    },
    {
      "type": "generate_bounding_volume"
    },
    {
      "type": "write_3d_tiles"
    }
  ]
}
```

#### 使用 FME
```
FME Workbench:
1. Reader：OSGB
2. 坐标系统：WGS84
3. 转换器：
   - 3DForcer
   - BoundingBoxReplacer
   - TextureViewer
4. Writer：Cesium 3D Tiles

优点：
- 功能强大
- 批量处理
- 质量好
```

### 2. 3D Tiles 结构

#### 目录结构
```
Production_1/
└── Scene/
    ├── Data/
    │   ├── 0.b3dm（LOD0）
    │   ├── 1.b3dm（LOD1）
    │   ├── 2.b3dm（LOD2）
    │   ├── ...
    │   └── textures/
    │       ├── 0.jpg
    │       ├── 1.jpg
    │       └── ...
    ├── metadata.xml
    └── Production_1.json（tileset.json）
```

#### tileset.json 示例
```json
{
  "asset": {
    "version": "1.0"
  },
  "geometricError": 500,
  "root": {
    "boundingVolume": {
      "region": [
        -1.3197209525146444,
        0.6988042368366894,
        -1.3196390706764565,
        0.6988861186748774,
        0,
        200
      ]
    },
    "geometricError": 100,
    "refine": "ADD",
    "children": [...]
  }
}
```

---

## ❓ 常见问题

### Q1: 空三运算失败
**症状：**
- 大量照片未对齐
- 运算报错退出

**原因：**
- 照片质量差
- 重叠率不足
- GPS数据缺失

**解决：**
```
1. 检查照片EXIF
2. 增加重叠区域照片
3. 手动添加连接点
4. 降低参数重新运算
```

### Q2: 模型有空洞
**症状：**
- 某些区域缺失
- 点云不连续

**原因：**
- 遮挡严重
- 照片不足
- 匹配失败

**解决：**
```
1. 补充环绕拍摄
2. 手动补拍空洞区域
3. 降低匹配阈值
4. 使用其他软件修复
```

### Q3: 纹理拉伸模糊
**症状：**
- 建筑物侧面纹理差
- 色彩不一致

**原因：**
- 俯拍过多
- 光照变化大
- 分辨率不足

**解决：**
```
1. 增加倾斜拍摄
2. 选择晴天拍摄
3. 提高纹理分辨率
4. 手动重新映射
```

### Q4: 模型文件过大
**症状：**
- 文件超过10GB
- Web加载缓慢

**原因：**
- 面片过多
- 纹理未压缩
- 未使用LOD

**解决：**
```
1. 简化模型网格
2. 压缩纹理格式
3. 生成LOD分级
4. 转换为3D Tiles
```

---

## 📊 性能优化

### 1. 处理速度优化

#### 硬件优化
```
CPU：
- 使用多核处理器
- 启用所有引擎
- 设置高性能模式

内存：
- 增加内存容量
- 设置大页面
- 优化临时目录

存储：
- 使用NVMe SSD
- 分离输入输出
- 定期清理临时文件
```

#### 软件设置
```
降低精度（快速预览）：
- Keypoints: 中
- Depth map: 1/4
- Mesh: 100万面片
- Texture: 4K

分批处理：
- 分区域建模
- 分辨率逐步提高
- 增量式重建
```

### 2. 质量优化

#### 参数对比
```
参数选择影响：
+-------------------+-----------+-----------+----------+
| 参数              | 低质量    | 标准质量  | 高质量   |
+-------------------+-----------+-----------+----------+
| Keypoints         | 低        | 中        | 高       |
| Depth map         | 1/4       | 1/2       | 1/1      |
| Mesh faces        | 100万     | 200万     | 500万    |
| Texture           | 4K        | 8K        | 16K      |
| 时间(500张)       | 4小时     | 12小时    | 24小时   |
| 文件大小          | 200MB     | 800MB     | 2GB      |
+-------------------+-----------+-----------+----------+
```

#### 质量评估
```
评估标准：
✓ 几何精度：±5cm
✓ 纹理清晰：可识别细节
✓ 无明显破洞
✓ 色彩一致
✓ 边缘锐利

测试方法：
- 导入原始照片对比
- 测量已知尺寸
- 检查特征点位置
```

---

## 📚 参考资源

### 官方文档
- [ContextCapture 官方文档](https://docs.bentley.com/)
- [Cesium 3D Tiles 规范](https://github.com/CesiumGS/3d-tiles)

### 教程与社区
- [Sketchfab 模型展示](https://sketchfab.com/)
- [Photogrammetry Forum](https://www.photogrammetry.com/)
- [ContextCapture 中文论坛](https://forum.cgs3d.com/)

### 工具软件
- [CloudCompare](https://www.danielgm.net/cc/)
- [Blender](https://www.blender.org/)
- [FME](https://www.safe.com/)

---

**文档版本**: v1.0
**最后更新**: 2024-01-15
**作者**: [你的名字]
**联系方式**: your-email@example.com
