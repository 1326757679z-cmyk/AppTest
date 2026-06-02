# Smart Vocabulary - 正式版 v1.0

> 发布日期：2026-06-01

## 📦 包内容说明

此发布包包含以下内容：

### 📱 应用安装文件
- `smart_vocabulary_v1.0.apk` - Android应用安装包 (21.9 MB)

### 📁 源代码
- `smart_vocabulary/` - 完整的Flutter应用源代码
  - `lib/` - Dart源代码
  - `android/` - Android平台配置
  - `assets/` - 词库资源文件
  - `pubspec.yaml` - 项目依赖配置

### 📚 词库包含
- CET4 (大学英语四级)
- CET6 (大学英语六级)
- 高考
- 雅思
- 考研

## 🎯 主要功能

### ✨ v1.0版本特性
- [x] 多词库支持（CET4/CET6/高考/雅思/考研）
- [x] 分阶段学习（认知 → 记忆 → 拼写）
- [x] 学习进度断点续学
- [x] 分词库熟记本
- [x] 每日学习计划
- [x] 自动发音功能
- [x] 反馈音效
- [x] 深色/浅色主题切换
- [x] 学习进度统计
- [x] 本地通知提醒
- [x] 跨平台（Web/Android）

## 📱 安装说明

### Android安装
1. 将 `smart_vocabulary_v1.0.apk` 传输到您的Android设备
2. 打开设备上的文件管理器
3. 点击APK文件开始安装
4. 首次安装可能需要允许"安装未知来源应用"
5. 完成安装后即可使用

### 系统要求
- Android 5.0 (API 21) 或更高版本
- 约50MB可用存储空间

## 🔧 开发者说明

### 环境要求
- Flutter SDK (>=3.4.0)
- Dart SDK (>=3.4.0)
- Android Studio / VS Code

### 构建命令
```bash
# 获取依赖
flutter pub get

# Web开发模式
flutter run -d web-server

# Android构建
flutter build apk --release
```

### 主要文件结构
```
lib/
├── main.dart                          # 应用入口
├── pages/
│   ├── learn_page.dart                # 主学习页面
│   ├── new_word_learning_page.dart    # 新词学习页面
│   ├── review_learning_page.dart      # 复习页面
│   ├── mastered_page.dart             # 熟记本页面
│   ├── ai_practice_page.dart          # AI练习页面
│   └── profile_page.dart              # 设置页面
├── services/
│   ├── word_storage_service.dart      # 数据存储服务（抽象）
│   ├── word_storage_service_web.dart  # Web端数据存储
│   ├── word_storage_service_native.dart # Native端数据存储
│   ├── tts_service_base.dart          # TTS服务基类
│   ├── tts_service_web.dart           # Web端TTS
│   ├── tts_service_native.dart        # Native端TTS
│   └── notification_service.dart      # 通知服务
└── widgets/
    └── word_card.dart                 # 单词卡片组件
```

## 📋 v1.0更新日志

### 新功能
- 完善的TTS跨平台支持（Web和Android）
- 学习断点续学功能（自动保存/恢复）
- 分词库的熟记本功能
- 分阶段差异化交互设计
- 每日学习计划自动更新（跨天检测）
- 每日新词汇量自定义设置（默认12个）
- 配置版本管理（修改计划强制重置）

### 问题修复
- 修复"再来一组"在词库切换时的错误显示
- 实现统计页面的词库数据隔离
- 删除统计页面中的"长期记忆数据"板块
- 优化Native端WordStorageService补全

### 性能优化
- 优化Hive本地存储性能
- 添加TTS服务工厂模式
- 改进条件导入处理

## 📄 许可证

本项目仅供学习和个人使用。

## 📞 技术支持

如有问题，请检查以下内容：
1. 设备是否满足Android 5.0+要求
2. 是否授予必要的权限（存储等）
3. 确保有足够的存储空间

---

**版本：** v1.0.0+1
**构建日期：** 2026-06-01
**平台：** Android (minSdk 21)
