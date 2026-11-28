# Face Attendance System

**基于 OpenCV + PyQt5 的人脸识别考勤系统** · 本科毕业设计

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.8.1-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)
[![PyQt5](https://img.shields.io/badge/PyQt5-5.15.9-41CD52?logo=qt&logoColor=white)](https://riverbankcomputing.com/software/pyqt/)
[![SQLite](https://img.shields.io/badge/SQLite-3-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![LBPH](https://img.shields.io/badge/Recognizer-LBPH-orange)](https://docs.opencv.org/4.x/df/d25/classcv_1_1face_1_1LBPHFaceRecognizer.html)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

一个可离线运行的人脸识别考勤桌面应用：**人脸采集 → LBPH 模型训练 → 实时识别 → 自动打卡 → 考勤查询与 Excel 导出**。界面使用 PyQt5，数据存储在本地 SQLite，摄像头画面由 OpenCV 处理。

> **隐私说明：** 本仓库不包含任何人脸照片、考勤数据库或训练好的模型。`data/faces/`、`data/attendance.db`、`data/model/` 均在 `.gitignore` 中，只保留代码、Haar 级联模型和论文示意图。

---

## 功能

- **人脸采集**：为每位学生采集 8 张不同角度的人脸样本
- **模型训练**：基于 LBPH 算法训练识别模型，生成 `data/model/lbph_model.yml`
- **实时识别**：摄像头实时人脸检测与身份识别，输出置信度
- **自动考勤**：识别成功后自动写入 SQLite，5 分钟内防止重复打卡
- **考勤查询**：按学生/日期范围查询考勤记录
- **数据导出**：一键导出考勤记录为 Excel
- **人员管理**：学生信息与人脸样本的增删改查
- **系统状态**：摄像头状态、实时 FPS、最近打卡提示

## 界面预览

| 主界面 | 摄像头就绪 |
|--------|------------|
| ![主界面](docs/images/main-window.png) | ![摄像头就绪](docs/images/camera-ready.png) |

## 系统架构

![系统架构](docs/images/architecture.png)

## 技术方案

| 模块 | 实现 |
|------|------|
| 人脸检测 | Haar 级联分类器（`assets/haarcascade_frontalface_default.xml`） |
| 人脸识别 | LBPH（radius=1, neighbors=8, grid=8×8），置信度阈值 85.0 |
| 图形界面 | PyQt5 5.15 |
| 数据存储 | SQLite（`students` / `attendance` / `config` 三张表） |
| 数据处理 | pandas + openpyxl（Excel 导出） |
| 摄像头 | OpenCV VideoCapture（DirectShow 优先，兼容 Windows） |

人脸预处理流程：

![人脸预处理流程](docs/images/pipeline.png)

核心模块划分：

![核心模块](docs/images/modules.png)

数据库 ER 图：

![ER 图](docs/images/er-diagram.png)

## 快速开始

### 1. 环境要求

- Windows 10 / 11
- Python 3.11
- 可用摄像头

### 2. 安装依赖

```bash
pip install -r requirements.txt
```

### 3. 启动程序

```bash
python main.py
```

### 4. 首次使用流程

1. **人脸注册**：输入学号、姓名，采集 8 张人脸样本
2. **训练模型**：点击「训练模型」，生成 LBPH 模型文件
3. **开始考勤**：摄像头实时识别，识别成功自动打卡
4. **考勤查询**：按学生或日期查询记录
5. **导出 Excel**：将查询结果导出为 `.xlsx`

> 首次使用必须先注册并训练模型；仓库不附带训练好的模型，避免上传生物特征数据。

## 项目结构

```text
FaceAttendance_System/
├── assets/
│   └── haarcascade_frontalface_default.xml   # Haar 人脸检测模型
├── core/
│   ├── camera.py          # 摄像头采集
│   ├── database.py        # SQLite 封装
│   ├── face_detector.py   # 人脸检测
│   ├── recognizer.py      # LBPH 识别
│   └── trainer.py         # 模型训练
├── ui/
│   ├── main_window.py     # 主窗口
│   ├── register_dialog.py # 人脸注册
│   ├── manage_dialog.py   # 人员管理
│   └── query_dialog.py    # 考勤查询 / 导出
├── utils/
│   ├── config.py          # 全局配置（阈值、路径、摄像头参数）
│   └── helper.py          # 工具函数
├── docs/images/           # 论文示意图与界面截图
├── data/                  # 运行时生成（已 gitignore）
│   ├── faces/             # 人脸样本
│   ├── model/             # 训练产物
│   └── attendance.db      # 考勤数据库
├── main.py                # 程序入口
├── requirements.txt
└── LICENSE
```

## 数据与隐私

- 仓库**只**包含源代码、Haar 检测模型和论文示意图
- 人脸照片、考勤数据库、训练模型均在本地生成，且被 `.gitignore` 排除
- 请只使用你拥有使用权的照片进行训练；不要将真实人脸数据提交到公开仓库
- 如需演示，建议使用本人照片或合成数据

## License

本项目代码采用 [MIT License](LICENSE)。Haar 级联模型来自 OpenCV 官方数据，遵循其原始许可。
