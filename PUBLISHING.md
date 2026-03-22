# 发布指南

本文档说明如何将 manimgl-vs 发布到 GitHub 和 PyPI。

## 前置准备

1. **创建 GitHub 仓库**
   - 在 GitHub 上创建新仓库（例如 `yourusername/manim-vs`）
   - 将本地代码推送到 GitHub

2. **注册 PyPI 账号**
   - 访问 https://pypi.org/ 注册账号
   - 生成 API Token（Account Settings -> API tokens）

3. **配置 GitHub Secrets**
   - 进入 GitHub 仓库 -> Settings -> Secrets and variables -> Actions
   - 添加 `PYPI_API_TOKEN`，值为你的 PyPI API Token

## 发布流程

### 方法一：通过 GitHub Release 自动发布（推荐）

1. **更新版本号**
   - 修改 `pyproject.toml` 和 `setup.cfg` 中的 `version`
   - 修改 `manimlib/__init__.py` 中的版本相关代码

2. **提交更改**
   ```bash
   git add .
   git commit -m "Bump version to x.x.x"
   git push
   ```

3. **创建 GitHub Release**
   - 进入 GitHub 仓库 -> Releases -> Create a new release
   - 点击 "Choose a tag"，输入新版本号（如 `v1.7.3`），选择 "Create new tag"
   - 填写 Release 标题和描述
   - 点击 "Publish release"

4. **自动发布**
   - GitHub Actions 会自动触发构建并上传到 PyPI
   - 在 Actions 标签页查看进度

### 方法二：手动发布

1. **安装构建工具**
   ```bash
   pip install build twine
   ```

2. **构建包**
   ```bash
   python -m build
   ```

3. **上传到 PyPI**
   ```bash
   python -m twine upload dist/*
   ```
   - 输入 PyPI 用户名（使用 API Token 时为 `__token__`）
   - 输入密码（API Token）

## 安装测试

发布后，测试从 PyPI 安装：

```bash
pip install manimgl-vs
```

## 项目信息修改清单

在首次发布前，请修改以下文件中的占位符：

1. **pyproject.toml**
   - `name`: 包名（已设置为 `manimgl-vs`）
   - `version`: 版本号
   - `authors`: 作者信息（第13行）
   - `urls`: GitHub 链接（第65-68行）

2. **setup.cfg**
   - `version`: 版本号
   - `maintainer`: 维护者姓名
   - `maintainer_email`: 维护者邮箱
   - `url`: GitHub 仓库链接
   - `project_urls`: GitHub 相关链接

3. **README.md**
   - 更新项目描述
   - 更新安装说明
   - 更新 GitHub 链接

## 注意事项

1. **版本号规则**：遵循语义化版本（Semantic Versioning），格式为 `主版本.次版本.修订号`
2. **包名唯一性**：PyPI 上的包名必须唯一，`manimgl-vs` 已被占用，如需更改请修改 `pyproject.toml` 和 `setup.cfg`
3. **依赖管理**：确保 `pyproject.toml` 中的 `dependencies` 完整
4. **测试**：发布前在本地测试 `pip install -e .` 能正常安装
