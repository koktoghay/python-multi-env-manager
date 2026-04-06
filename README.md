# Pyenv + Pipenv 完整安装配置+项目使用手册

这份总结将从**安装工具**、**环境变量配置**到**项目使用**做标准化梳理，适配macOS（Homebrew环境）：

---

## 📦 一、工具安装（仅需一次全局安装）
### 1. 安装基础Python版本（可选，按需）
如果需要提前安装系统级Python版本，可通过Homebrew安装：
```bash
brew install python@3.9 python@3.10 python@3.14
```

### 2. 安装Pyenv（管理多Python版本）
```bash
# Homebrew安装pyenv
brew install pyenv

# 安装你需要的Python版本（示例：3.10.13，可替换为你需要的版本）
pyenv install 3.10.13
```

### 3. 安装Pipenv（用pipx管理全局工具，推荐）
```bash
# 安装pipx（仅需一次，用系统pip安装）
pip install --user pipx

# 将pipx加入系统PATH
pipx ensurepath

# 验证安装（输出版本即成功）
pipx --version

# 通过pipx安装Pipenv
pipx install pipenv
```

---

## ⚙️ 二、全局环境变量配置
**操作**：将以下内容追加到你的shell配置文件（`~/.zshrc` 或 `~/.bash_profile`），配置完成后执行 `source ~/.zshrc` 生效：
```bash
# 1. 优先加载用户本地工具（pipx、自定义脚本），保证命令优先级正确
export PATH="$HOME/.local/bin:$PATH"

# 2. （可选）Maestro工具路径，按需保留
export PATH="$PATH:$HOME/.maestro/bin"

# 3. Pyenv核心配置
export PYENV_ROOT="$HOME/.pyenv"
# 优先加载Pyenv的shims路径，保证pyenv管理的Python优先被调用
export PATH="$PYENV_ROOT/bin:$PATH"
# 初始化Pyenv：启用版本自动切换、shims机制
eval "$(pyenv init --path)"
# （可选）如果你不用pyenv自带虚拟环境，可保持注释（避免和Pipenv冲突）
# eval "$(pyenv virtualenv-init -)"

# 4. 关键配置：强制Pipenv自动使用Pyenv管理的Python，避免版本不匹配
export PIPENV_PYTHON="$PYENV_ROOT/shims/python"
```

---

## 🚀 三、新建/初始化项目使用流程
每个项目只需执行一次基础配置，后续直接运行脚本即可：

### 1. 进入项目目录，锁定项目Python版本
```bash
# 进入你的项目文件夹
cd /path/to/your/project

# 为当前项目绑定指定Python版本（会自动生成 .python-version 文件）
pyenv local 3.10.19

# 验证版本是否生效：输出应为 ~/.pyenv/versions/3.10.19/bin/python 则正确
pyenv which python
```

### 2. 创建匹配版本的虚拟环境
```bash
# 基于当前Pyenv绑定的Python，自动创建Pipenv虚拟环境
pipenv install --python=$(pyenv which python)
```

### 3. 安装项目依赖
```bash
# 示例：安装openpyxl，自动写入Pipfile并生成锁定文件
pipenv install openpyxl

# 如果需要安装开发依赖（如测试工具），加 --dev 参数即可
# pipenv install pytest --dev
```

### 4. 运行Python脚本
两种方式二选一，按需选择：
```bash
# 方式1：单次运行（推荐，无需激活环境）
pipenv run python main.py

# 方式2：开发调试（连续执行多个命令时使用）
# pipenv shell  # 激活虚拟环境（终端前缀会显示环境名）
# python main.py  # 直接运行脚本
# exit  # 用完退出虚拟环境
```

---

## ✅ 核心验证点（配置完成后检查）
执行以下命令，输出符合预期则配置正确：
1. `pyenv which python` → 输出指向 `~/.pyenv/versions/[你的版本]/bin/python`
2. `pipenv run python --version` → 输出和你`pyenv local`指定的版本一致
3. `pipenv run python main.py` → 正常执行脚本，无「模块找不到」错误

---

## 💡 常用快捷命令回顾
| 操作 | 命令 |
|--------------------------|-------------------------------------------|
| 查看已安装Python版本 | `pyenv versions` |
| 重新锁定项目Python版本 | `pyenv local [版本号]` |
| 安装新依赖 | `pipenv install [依赖名]` |
| 安装开发依赖 | `pipenv install [依赖名] --dev` |
| 查看虚拟环境依赖列表 | `pipenv run pip list` |
| 单次执行脚本 | `pipenv run python [脚本名].py` |
| 激活虚拟环境（开发调试） | `pipenv shell` → `exit` 退出 |

