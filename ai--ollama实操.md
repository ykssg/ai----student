# 本地 AI 大模型全套部署方案

> **文档版本**：v1.0
> **更新日期**：2026-07-16
> **部署环境**：Windows 11 + WSL2 Ubuntu + RTX 4060 8GB

------

## 📋 目录

1. 硬件配置
2. 架构概览
3. 部署步骤
4. 关键配置
5. 使用指南
6. 故障记录

------

## 🖥️ 硬件配置

| 设备         | CPU      | 内存 | 显卡            | 显存 | 系统              |
| :----------- | :------- | :--- | :-------------- | :--- | :---------------- |
| **模型主机** | Intel i7 | 32GB | RTX 4060 Laptop | 8GB  | Windows 11 + WSL2 |
| **酒馆电脑** | 任意     | 任意 | 集显即可        | -    | Windows           |

------

## 🏗️ 架构概览

text

```
┌─────────────────────────────────────────────────────────────────┐
│                        模型主机 (Windows)                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                     WSL2 Ubuntu                         │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │   │
│  │  │   Ollama    │  │   Dify      │  │  SillyTavern│   │   │
│  │  │  (推理引擎) │  │ (知识库平台) │  │  (RP前端)   │   │   │
│  │  └──────┬──────┘  └─────────────┘  └─────────────┘   │   │
│  │         │ 监听 0.0.0.0:11434                           │   │
│  └─────────┼──────────────────────────────────────────────┘   │
│            │ Windows 端口转发                                  │
│            ▼                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │   Windows 宿主机: 192.168.x.x:11434                    │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ 局域网访问
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    酒馆电脑 / 手机 (同WiFi)                     │
│              访问地址: http://192.168.x.x:11434                │
└─────────────────────────────────────────────────────────────────┘
```



------

## 🚀 部署步骤

### 第一阶段：WSL2 环境准备

powershell

```
# 1. 安装 WSL2 并指定安装位置（避免占满 C 盘）
wsl --install -d Ubuntu --location "D:\WSL\Ubuntu"

# 2. 设置默认版本为 WSL2
wsl --set-default-version 2

# 3. 进入 Ubuntu 并更新
wsl -d Ubuntu
sudo apt update && sudo apt upgrade -y
```



### 第二阶段：Ollama 安装与配置

bash

```
# 1. 安装 Ollama（脚本安装）
curl -fsSL https://ollama.com/install.sh | sh

# 2. 禁用 systemd 自动启动（避免端口冲突）
sudo systemctl stop ollama
sudo systemctl disable ollama

# 3. 手动启动（监听所有网络接口）
export OLLAMA_HOST=0.0.0.0:11434
ollama serve

# 4. 另开终端下载模型
ollama pull qwen2.5:7b       # 中文能力强
ollama pull dolphin-llama3:8b # RP/无限制专用
```



### 第三阶段：Dify 部署（知识库平台）

bash

```
# 1. 克隆 Dify 并启动
cd ~
git clone --depth 1 https://gitee.com/mirrors/dify.git
cd dify/docker
cp .env.example .env
sudo docker compose up -d

# 2. 访问 Dify
# 浏览器打开 http://localhost
# 注册账号 → 设置 → 模型供应商 → Ollama
# 添加模型：qwen2.5:7b，地址：http://172.x.x.x:11434
```



### 第四阶段：SillyTavern 部署（角色扮演前端）

powershell

```
# Windows 端（非 WSL）
# 1. 克隆 SillyTavern
cd D:\SillyTavern
git clone https://gitee.com/mirrors/sillytavern.git
cd sillytavern

# 2. 安装依赖
npm install

# 3. 启动
npm start

# 4. 访问 http://localhost:8000
```



------

## ⚙️ 关键配置

### Windows 端口转发（解决 WSL2 外部访问问题）

cmd

```
# 以管理员身份运行 CMD
# 获取 WSL 内部 IP（在 WSL 中执行 ip addr show eth0）
# 假设 WSL IP 为 172.27.245.143

netsh interface portproxy add v4tov4 listenport=11434 listenaddress=0.0.0.0 connectport=11434 connectaddress=172.27.245.143

# 查看转发规则
netsh interface portproxy show v4tov4

# 删除转发规则（如需）
netsh interface portproxy delete v4tov4 listenport=11434 listenaddress=0.0.0.0
```



### Windows 防火墙放行端口

1. 打开 **Windows Defender 防火墙** → **高级设置**
2. **入站规则** → **新建规则**
3. 端口 → TCP → 特定本地端口 `11434`
4. 允许连接 → 全部勾选 → 名称 `Ollama`

### Dify 中的系统提示词（知识库检索）

text

```
你是一个专业的问答助手。请根据以下【参考内容】来回答用户的问题。

【参考内容】
{{#context#}}

如果参考内容中没有相关信息，请明确告知用户"根据现有资料无法回答这个问题"，不要自己编造答案。
```



### SillyTavern 连接配置

| 配置项      | 值                         |
| :---------- | :------------------------- |
| API 类型    | Chat Completion            |
| Source      | Ollama                     |
| API Address | `http://192.168.x.x:11434` |
| Temperature | 0.9 ~ 1.2（RP 推荐）       |

------

## 📱 使用指南

### 命令行对话

bash

```
ollama run qwen2.5:7b
ollama run dolphin-llama3:8b --num-ctx 8192
```



### Dify 知识库问答

1. 创建知识库 → 上传文档
2. 创建工作流 → 开始 → 知识检索 → LLM → 结束
3. 在 LLM 节点中正确配置上下文变量

### SillyTavern 角色扮演

1. 从 [Chub.ai](https://www.chub.ai/) 下载角色卡
2. 拖入 SillyTavern 左侧栏
3. 调整温度至 0.9-1.2
4. 开始对话

### 模型管理命令

bash

```
ollama list                              # 查看已安装模型
ollama pull <model_name>                 # 下载模型
ollama rm <model_name>                   # 删除模型
ollama run <model_name>                  # 运行对话
ollama cp <source> <target>              # 复制模型
```



------

## 🐛 故障记录

### 问题 1：Docker 安装失败（GPG 密钥错误）

**现象**：`NO_PUBKEY 7EA0A9C3F273FCD8`

**解决**：使用阿里云镜像源

bash

```
curl -fsSL https://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://mirrors.aliyun.com/docker-ce/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install docker-ce
```



### 问题 2：WSL 端口转发失效（外部无法访问）

**现象**：WSL 内 `curl 127.0.0.1:11434` 成功，Windows 宿主机和外网失败

**解决**：手动添加 Windows 端口转发规则（见上方关键配置）

### 问题 3：systemd 服务抢占端口

**现象**：`Error: listen tcp 0.0.0.0:11434: bind: address already in use`

**解决**：

bash

```
sudo systemctl stop ollama
sudo systemctl disable ollama
sudo pkill -f ollama
# 然后手动启动 ollama serve
```



### 问题 4：Dify 知识库检索无输出

**现象**：模型回答"无法回答此问题"

**解决**：

1. 确保 LLM 节点的**上下文**输入框正确连接到知识检索节点的 `result`
2. 系统提示词中使用 `{{#context#}}` 引用上下文
3. 检查知识检索节点的查询变量是否为 `sys.query`
4. 调低 Score 阈值（0.1 或关闭）

------

## 📊 性能参考

| 模型              | 显存占用 | 推理速度       | 推荐场景         |
| :---------------- | :------- | :------------- | :--------------- |
| qwen2.5:7b        | ~5.5GB   | 35-45 tokens/s | 中文问答、知识库 |
| dolphin-llama3:8b | ~5.2GB   | 35-45 tokens/s | 角色扮演、无审查 |

------

## 🔗 相关链接

- [Ollama 官网](https://ollama.com/)
- [Dify GitHub](https://github.com/langgenius/dify)
- [SillyTavern GitHub](https://github.com/SillyTavern/SillyTavern)
- [Chub.ai 角色卡](https://www.chub.ai/)

------

> **维护提醒**：
>
> - WSL 重启后 IP 地址可能变化，需更新 Dify 和 SillyTavern 中的 API 地址。
> - 端口转发规则在系统重启后仍有效，无需重复添加。
> - 如需外网访问，可考虑 FRP、Tailscale 或 Ngrok。

**文档结束** 📄