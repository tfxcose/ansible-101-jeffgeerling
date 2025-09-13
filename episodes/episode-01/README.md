# 📺 Episode 01: Introduction to Ansible

> **YouTube 連結**: [Ansible 101 - Episode 1](https://www.youtube.com/watch?v=goclfp6a2IQ&list=PL2_OBreMn7FqZkvMYt6ATmgC0KAGGJNAN)  
> **難度等級**: ⭐ 基礎  
> **預估時間**: 30 分鐘  
> **狀態**: ⏳ 待開始

## 🎯 學習目標

完成本集學習後，你將能夠：
- [ ] 理解 Ansible 的基本概念和用途
- [ ] 了解 Ansible 與其他自動化工具的差異
- [ ] 掌握 Ansible 的核心特性 (agentless, idempotent, declarative)
- [ ] 完成 Ansible 環境的基礎設置

## 📋 課程大綱

### 🔍 1. Ansible 是什麼？
- Configuration Management 工具
- Infrastructure as Code (IaC) 概念
- Push-based vs Pull-based 架構

### 🔧 2. Ansible 核心特性
- **Agentless**: 無需在目標主機安裝代理程式
- **Idempotent**: 重複執行結果一致
- **Declarative**: 描述期望狀態，而非操作步驟
- **Simple**: YAML 語法，易於閱讀和維護

### 🏗️ 3. Ansible 架構概念
- Control Node (控制節點)
- Managed Nodes (被管理節點) 
- Inventory (清單)
- Modules (模組)
- Playbooks (劇本)

### ⚙️ 4. 環境設置
- Python 環境需求
- Ansible 安裝方式
- SSH 金鑰設置
- 基本連線測試

## 🛠️ 實作練習

### 練習 1: 安裝 Ansible
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install ansible

# CentOS/RHEL
sudo yum install epel-release
sudo yum install ansible

# 使用 pip
pip install ansible

# 驗證安裝
ansible --version
```

### 練習 2: 設置 SSH 金鑰
```bash
# 生成 SSH 金鑰對
ssh-keygen -t rsa -b 4096 -C "ansible@example.com"

# 複製公鑰到目標主機
ssh-copy-id user@target-host

# 測試 SSH 連線
ssh user@target-host
```

### 練習 3: 第一個 Ansible 命令
```bash
# ping 測試
ansible all -m ping -i "localhost," --connection=local

# 檢查系統資訊
ansible all -m setup -i "localhost," --connection=local
```

## 📚 重要概念筆記

### Configuration Management vs Orchestration
- **Configuration Management**: 確保系統處於期望狀態
- **Orchestration**: 協調多個系統協同工作

### Push vs Pull Model
- **Push** (Ansible): 控制節點主動推送設定
- **Pull** (Puppet, Chef): 節點主動拉取設定

### Ansible 與競品比較
| 特性 | Ansible | Puppet | Chef | SaltStack |
|------|---------|--------|------|-----------|
| Agent | ❌ | ✅ | ✅ | ✅ |
| 語言 | YAML | Ruby DSL | Ruby | YAML/Python |
| 學習曲線 | 平緩 | 陡峭 | 陡峭 | 中等 |

## ✅ 檢查清單

完成本集學習請確認：
- [ ] 已觀看完整影片
- [ ] 成功安裝 Ansible
- [ ] 完成 SSH 金鑰設置
- [ ] 執行第一個 ansible 命令成功
- [ ] 理解 Ansible 基本架構概念
- [ ] 更新 [progress-tracker.md](../../progress-tracker.md) 狀態

## 🔗 相關連結

- [Ansible 官方文檔](https://docs.ansible.com/)
- [Ansible Installation Guide](https://docs.ansible.com/ansible/latest/installation_guide/index.html)
- [Jeff Geerling 的書: Ansible for DevOps](https://www.ansiblefordevops.com/)

## 💡 小提示

1. **環境準備**: 建議使用 Linux 環境學習，Windows 可使用 WSL
2. **SSH 設置**: 確保能無密碼 SSH 連線到目標主機
3. **版本選擇**: 使用穩定版本的 Ansible (避免開發版本)

## 📝 學習筆記區

### 我的理解
<!-- 記錄你對 Ansible 概念的理解 -->

### 遇到的問題
<!-- 記錄學習過程中遇到的問題 -->

### 解決方案
<!-- 記錄問題的解決方法 -->

---

**完成時間**: ___________  
**下一集**: [Episode 02: Ad-hoc commands](../episode-02/README.md)