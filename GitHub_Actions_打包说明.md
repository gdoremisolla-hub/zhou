# GitHub Actions 自动打包 APK 说明

## 准备工作

### 1. 创建 GitHub 仓库

1. 访问 https://github.com
2. 点击右上角的 "New" 创建新仓库
3. 仓库名称可以叫 `library-monitor`（或其他你喜欢的名字）
4. 选择 "Public" 或 "Private" 都可以
5. 点击 "Create repository"

### 2. 初始化 Git 并上传代码

在当前目录打开 PowerShell 或命令行，执行以下命令：

```bash
# 初始化 Git
git init

# 添加所有文件
git add .

# 提交
git commit -m "初始提交"

# 关联到你的 GitHub 仓库（把下面的 YOUR_USERNAME 改成你的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/library-monitor.git

# 添加子模块
git submodule add https://github.com/mx369/WebApkShell.git

# 提交子模块
git add .gitmodules WebApkShell
git commit -m "添加 WebApkShell 子模块"

# 推送到 GitHub
git branch -M main
git push -u origin main
```

## 使用方法

### 方式一：推送代码自动打包

只要你推送代码到 `main` 分支，GitHub Actions 就会自动开始打包！

1. 修改代码后提交并推送
2. 访问你的 GitHub 仓库页面
3. 点击顶部的 "Actions" 标签
4. 等待构建完成（通常需要 2-5 分钟）
5. 构建完成后，点击进入该次构建
6. 在底部的 "Releases" 中可以下载 APK 文件

### 方式二：手动触发（可选）

如果不想每次推送都打包，可以修改 `.github/workflows/android.yml`，在 `on:` 下面添加：

```yaml
workflow_dispatch:
```

这样就可以在 Actions 页面手动点击触发构建了。

## 配置说明

### 修改应用信息

在 `package.json` 中的 `webApkShell` 配置：

```json
{
  "webApkShell": {
    "build_script": "npm run build",
    "dist_path": "./dist",
    "AP_ID": "com.library.monitor",        // 应用包名（唯一标识）
    "AP_NAME": "图书馆监测",                // 应用名称
    "AP_ICON": "./icon.xml",              // 应用图标（可选）
    "AP_VERSION_NAME": "1.0.0"            // 版本号（可选）
  }
}
```

### 修改网页内容

网页文件在 `www/` 目录下，修改里面的 `index.html` 就可以改变应用界面。

## 常见问题

### Q: 构建失败怎么办？

A: 检查 GitHub Actions 的日志，看具体的错误信息。常见原因：
- 子模块没有正确添加
- package.json 配置错误
- 网络问题导致依赖下载失败

### Q: 如何添加应用图标？

A: 
1. 准备一个 SVG 格式的图标
2. 访问 https://svg2vector.com/ 转换成 XML 格式
3. 保存为 `icon.xml` 放在项目根目录
4. 在 package.json 中配置 `"AP_ICON": "./icon.xml"`

### Q: 可以修改应用包名吗？

A: 可以！修改 package.json 中的 `AP_ID` 即可，但要注意：
- 包名格式：com.xxx.xxx
- 只能包含字母、数字、点和下划线
- 不能以数字开头

## 文件结构

```
test/
├── .github/
│   └── workflows/
│       └── android.yml      # GitHub Actions 工作流配置
├── www/                     # 你的网页文件
│   └── index.html
├── dist/                    # 构建输出目录（自动生成）
├── WebApkShell/             # 子模块（自动添加）
├── package.json             # 项目配置
├── build.js                 # 构建脚本
├── genApk.ts                # APK 生成脚本
└── GitHub_Actions_打包说明.md  # 本说明文件
```

## 注意事项

1. **免费使用**：GitHub Actions 对公开仓库完全免费，私有仓库每月有免费额度
2. **首次推送**：必须先添加子模块再推送
3. **网络问题**：GitHub Actions 在海外服务器，可能需要较长时间下载依赖
4. **版本控制**：每次打包都会创建一个新的 Release，方便回溯历史版本

祝打包顺利！🎉
