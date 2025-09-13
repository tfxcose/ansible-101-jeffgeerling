# 🧪 Ansible 101 實作練習 Labs

實作是掌握 Ansible 的關鍵！每個 Lab 都對應一個 Episode，提供循序漸進的動手練習。

## 🎯 Lab 架構說明

每個 Lab 包含：
- **📋 實作目標**: 明確的學習成果
- **🛠️ 環境準備**: 需要的工具和設置
- **📝 步驟指南**: 詳細的操作步驟  
- **✅ 驗證方式**: 如何確認完成成功
- **🚀 進階挑戰**: 額外的延伸練習

## 📚 Labs 目錄

### 🎯 基礎階段 Labs (1-5)

| Lab | 對應 Episode | 實作重點 | 難度 | 預估時間 |
|-----|-------------|----------|------|----------|
| [Lab-01](./lab-01/) | Episode 01 | Ansible 環境設置與連線測試 | ⭐ | 30分鐘 |
| [Lab-02](./lab-02/) | Episode 02 | Ad-hoc 指令實作與系統管理 | ⭐ | 45分鐘 |
| [Lab-03](./lab-03/) | Episode 03 | 第一個 Playbook 編寫與執行 | ⭐⭐ | 60分鐘 |
| [Lab-04](./lab-04/) | Episode 04 | Inventory 檔案管理與分組 | ⭐⭐ | 45分鐘 |
| [Lab-05](./lab-05/) | Episode 05 | Variables 使用與管理 | ⭐⭐ | 60分鐘 |

### 🔧 進階階段 Labs (6-10)

| Lab | 對應 Episode | 實作重點 | 難度 | 預估時間 |
|-----|-------------|----------|------|----------|
| [Lab-06](./lab-06/) | Episode 06 | Facts 蒐集與應用 | ⭐⭐ | 45分鐘 |
| [Lab-07](./lab-07/) | Episode 07 | Handlers 觸發與服務管理 | ⭐⭐⭐ | 45分鐘 |
| [Lab-08](./lab-08/) | Episode 08 | 環境變數與設定管理 | ⭐⭐ | 60分鐘 |
| [Lab-09](./lab-09/) | Episode 09 | Jinja2 樣板引擎實作 | ⭐⭐⭐ | 75分鐘 |
| [Lab-10](./lab-10/) | Episode 10 | Ansible Roles 建立與使用 | ⭐⭐⭐ | 90分鐘 |

### 🚀 企業階段 Labs (11-15)

| Lab | 對應 Episode | 實作重點 | 難度 | 預估時間 |
|-----|-------------|----------|------|----------|
| [Lab-11](./lab-11/) | Episode 11 | Ansible Vault 加密管理 | ⭐⭐⭐ | 60分鐘 |
| [Lab-12](./lab-12/) | Episode 12 | Collections 與 Galaxy 使用 | ⭐⭐⭐ | 75分鐘 |
| [Lab-13](./lab-13/) | Episode 13 | Molecule 測試框架實作 | ⭐⭐⭐⭐ | 120分鐘 |
| [Lab-14](./lab-14/) | Episode 14 | AWX/Tower 企業管理平台 | ⭐⭐⭐⭐ | 90分鐘 |
| [Lab-15](./lab-15/) | Episode 15 | Windows 主機管理實作 | ⭐⭐⭐ | 75分鐘 |

## 🛠️ 環境準備

### 基礎環境需求
- **控制節點**: Linux/macOS (推薦 Ubuntu 20.04+)
- **Python**: 3.8+
- **Ansible**: 最新穩定版本
- **SSH**: 配置金鑰認證

### 測試環境選項

#### 選項1: 本機 + 虛擬機器
```bash
# 使用 Vagrant 建立測試環境
vagrant init ubuntu/focal64
vagrant up
```

#### 選項2: Docker 容器
```bash
# 使用 Docker 建立練習環境
docker run -d --name ansible-target ubuntu:20.04
```

#### 選項3: 雲端實例
- AWS EC2 免費層
- Google Cloud Compute Engine
- DigitalOcean Droplets

### 環境驗證指令
```bash
# 檢查 Ansible 版本
ansible --version

# 測試連線
ansible all -m ping -i inventory

# 驗證 Python 版本
python3 --version
```

## 📊 進度追蹤

### Lab 完成檢查表

**基礎階段**
- [ ] Lab-01: Ansible 環境設置 ✅
- [ ] Lab-02: Ad-hoc 指令實作
- [ ] Lab-03: 第一個 Playbook
- [ ] Lab-04: Inventory 管理
- [ ] Lab-05: Variables 應用

**進階階段**  
- [ ] Lab-06: Facts 蒐集
- [ ] Lab-07: Handlers 實作
- [ ] Lab-08: 環境設定
- [ ] Lab-09: 樣板引擎
- [ ] Lab-10: Roles 建立

**企業階段**
- [ ] Lab-11: Vault 加密
- [ ] Lab-12: Collections 使用
- [ ] Lab-13: Molecule 測試
- [ ] Lab-14: AWX 管理
- [ ] Lab-15: Windows 管理

## 🏆 Lab 成就系統

### 實作成就
- 🔧 **動手達人** - 完成前 5 個 Labs
- 🚀 **進階實作者** - 完成前 10 個 Labs  
- 🎯 **企業專家** - 完成所有 15 個 Labs

### 品質成就
- 💯 **完美主義者** - 所有 Labs 一次通過驗證
- 🔄 **最佳實踐** - 遵循 Ansible 最佳實踐
- 🧪 **測試專家** - 為 Playbooks 加入測試

## 💡 學習建議

### 有效的 Lab 實作方式

1. **預習準備**
   - 先觀看對應 Episode 影片
   - 閱讀相關文檔
   - 準備實作環境

2. **實作過程**  
   - 按步驟操作，不跳過
   - 記錄遇到的問題和解決方法
   - 嘗試理解每個指令的作用

3. **驗證與總結**
   - 確實完成所有驗證步驟
   - 嘗試進階挑戰
   - 記錄學習心得

### 故障排除資源
- [Ansible 官方文檔](https://docs.ansible.com/)
- [Community Forum](https://forum.ansible.com/)
- [GitHub Issues](https://github.com/ansible/ansible/issues)

---

**開始你的實作之旅！記住：學 Ansible 最好的方式就是動手做！** 🚀