- # 🧩 ApkLeaks (Enhanced CN Edition)

  > 本项目基于 [dwisiswant0/apkleaks](https://github.com/dwisiswant0/apkleaks) 二次开发。  
  > 原项目作者：[@dwisiswant0](https://github.com/dwisiswant0)  
  > 原项目 License：MIT  
  > 原项目最后更新版本：v2.6.3（2024-10）

  ---

  ## 📖 项目简介

  ApkLeaks (Enhanced CN Edition) 是对原版 [ApkLeaks](https://github.com/dwisiswant0/apkleaks) 的增强与本地化改进版，主要面向中文使用者优化了规则与功能配置。  
  该工具可用于从反编译的 APK 中提取潜在的敏感信息，如 API Key、Token、密钥、URL 等。

  ---

  ## 🆕 二次开发内容

  | 改进项                     | 说明                                                         |
  | :------------------------- | :----------------------------------------------------------- |
  | 🧩 **新增匹配规则**         | 补充 32 条 HaE 规则，增强国内常见服务识别能力                |
  | ⚙️ **支持自定义 jadx 路径** | 可通过配置项手动指定 jadx 的绝对路径                         |
  | 📁 **优化结果输出路径**     | 默认将扫描结果保存至当前目录下的 `result/` 文件夹            |
  | 🔍 **改进正则规则**         | 移除不必要的匹配项（如 hackerone flag 等），更贴合国人使用需求 |
  | 🚀 **兼容性调整**           | 适配新版 Python 运行环境与依赖库                             |

  ---

  ## ⚡ 使用方式

  ```bash
  # 克隆仓库
  git clone https://github.com/ThestaRY7/apkleaks-cn.git
  cd apkleaks-cn
  
  # 安装依赖
  pip install -r requirements.txt
  
  # 使用示例
  python apkleaks.py -f example.apk --jadx < jadx 的绝对路径>
