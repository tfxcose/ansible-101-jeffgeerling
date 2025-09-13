# 🧪 Lab-01: Ansible 環境設置與連線測試

> **對應 Episode**: [Episode 01](../../episodes/episode-01/)  
> **難度等級**: ⭐ 基礎  
> **預估時間**: 30 分鐘  
> **實作目標**: 完成 Ansible 環境設置並建立第一個成功連線

## 🎯 Lab 目標

完成此 Lab 後，你將能夠：
- [ ] 在控制節點上安裝 Ansible
- [ ] 設置 SSH 金鑰認證
- [ ] 建立基本的 inventory 檔案  
- [ ] 執行第一個 ansible 指令成功連線
- [ ] 驗證 Ansible 環境運作正常

## 🛠️ 環境準備

### 系統需求
- **控制節點**: Linux/macOS (本 Lab 使用 Ubuntu 20.04)
- **目標節點**: Linux 主機 (可以是同一台機器)
- **Python**: 3.8+ 
- **SSH**: 已安裝並運行

### 架構圖
```
┌─────────────────┐    SSH    ┌─────────────────┐
│   Control Node  │ ────────► │   Target Node   │
│    (Ansible)    │           │    (目標主機)    │
│   192.168.1.10  │           │   192.168.1.20  │
└─────────────────┘           └─────────────────┘
```

## 📝 實作步驟

### Step 1: 安裝 Ansible

#### Ubuntu/Debian 系統
```bash
# 更新套件清單
sudo apt update

# 安裝 Ansible
sudo apt install ansible -y

# 或使用官方 PPA (取得最新版本)
sudo apt update
sudo apt install software-properties-common -y
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible -y
```

#### CentOS/RHEL 系統  
```bash
# 安裝 EPEL repository
sudo yum install epel-release -y

# 安裝 Ansible
sudo yum install ansible -y
```

#### 使用 pip 安裝
```bash
# 安裝 pip (如果尚未安裝)
sudo apt install python3-pip -y

# 使用 pip 安裝 Ansible
pip3 install ansible

# 確認安裝路徑在 PATH 中
echo 'export PATH=$PATH:~/.local/bin' >> ~/.bashrc
source ~/.bashrc
```

### Step 2: 驗證 Ansible 安裝

```bash
# 檢查 Ansible 版本
ansible --version

# 檢查 Python 版本
python3 --version

# 檢查安裝的模組
ansible-doc -l | head -10
```

**預期輸出**:
```
ansible [core 2.12.x]
  config file = /etc/ansible/ansible.cfg
  configured module search path = [...]
  ansible python module location = [...]
  ansible collection location = [...]
  executable location = /usr/bin/ansible
  python version = 3.8.x
```

### Step 3: 設置 SSH 金鑰認證

#### 產生 SSH 金鑰對
```bash
# 產生新的 SSH 金鑰 (如果還沒有)
ssh-keygen -t rsa -b 4096 -C "ansible-lab@local"

# 按 Enter 使用預設位置 (~/.ssh/id_rsa)
# 可以設置 passphrase 或直接按 Enter 跳過
```

#### 設置本機測試環境
```bash
# 將公鑰加入到本機的 authorized_keys (用於本機測試)
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys

# 設置正確的權限
chmod 600 ~/.ssh/authorized_keys
chmod 700 ~/.ssh

# 測試 SSH 本機連線
ssh localhost "echo 'SSH 連線成功!'"
```

#### 設置遠端主機 (如果有)
```bash
# 複製公鑰到遠端主機
ssh-copy-id username@target-host

# 測試遠端連線
ssh username@target-host "echo 'SSH 遠端連線成功!'"
```

### Step 4: 建立 Inventory 檔案

建立工作目錄：
```bash
# 建立 Lab 工作目錄
mkdir -p ~/ansible-lab-01
cd ~/ansible-lab-01
```

建立 inventory 檔案：
```bash
# 建立 inventory 檔案
cat > inventory << 'EOF'
# Ansible Inventory - Lab 01
# 本機測試組
[local]
localhost ansible_connection=local

# 如果有遠端主機，取消註解並修改
# [remote]
# 192.168.1.20 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa

# 所有主機的群組
[all:children]
local
# remote
EOF
```

### Step 5: 第一個 Ansible 指令測試

#### 基礎連線測試
```bash
# Ping 測試 - 測試所有主機
ansible all -i inventory -m ping

# Ping 測試 - 僅測試本機
ansible local -i inventory -m ping

# 如果出現錯誤，加入 -v 參數查看詳細資訊
ansible all -i inventory -m ping -v
```

**成功輸出範例**:
```
localhost | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

#### 系統資訊蒐集測試
```bash
# 蒐集系統基本資訊
ansible all -i inventory -m setup -a "filter=ansible_distribution*"

# 查看主機名稱
ansible all -i inventory -m command -a "hostname"

# 查看系統負載
ansible all -i inventory -m command -a "uptime"
```

### Step 6: 建立簡單的 Ansible 配置檔案

```bash
# 建立 ansible.cfg 檔案
cat > ansible.cfg << 'EOF'
[defaults]
# 預設 inventory 檔案
inventory = inventory

# 關閉主機金鑰檢查 (僅限測試環境)
host_key_checking = False

# 設置預設遠端使用者 (如需要)
# remote_user = ubuntu

# 顯示執行時間
callback_whitelist = timer

[ssh_connection]
# SSH 連線逾時設定
timeout = 30
EOF
```

現在測試簡化的指令：
```bash
# 不需要指定 -i inventory
ansible all -m ping

# 測試配置檔案是否生效
ansible all -m setup -a "filter=ansible_hostname"
```

## ✅ 驗證步驟

完成以下所有驗證項目：

### 1. 安裝驗證
```bash
# ✅ Ansible 版本顯示正常
ansible --version

# ✅ 能找到 ansible-playbook 指令
ansible-playbook --version
```

### 2. 連線驗證  
```bash
# ✅ Ping 測試成功
ansible all -m ping

# ✅ 指令執行成功
ansible all -m command -a "date"
```

### 3. 權限驗證
```bash
# ✅ 可以執行需要權限的指令 (依系統而定)
ansible all -m command -a "id"

# ✅ (Optional) 測試 sudo 權限
ansible all -b -m command -a "whoami"
```

### 4. 配置檔案驗證
```bash
# ✅ 設定檔案載入正確
ansible-config dump --only-changed
```

## 🚀 進階挑戰

完成基礎驗證後，嘗試這些進階練習：

### 挑戰1: 多主機環境
如果你有多台機器或虛擬機器：
```bash
# 加入更多主機到 inventory
[webservers]
web1 ansible_host=192.168.1.21
web2 ansible_host=192.168.1.22

[databases]  
db1 ansible_host=192.168.1.31

# 測試不同群組
ansible webservers -m ping
ansible databases -m ping
```

### 挑戰2: Inventory 變數
```bash
# 在 inventory 中加入變數
[local]
localhost ansible_connection=local custom_message="Hello from local"

# 測試變數使用
ansible local -m debug -a "var=custom_message"
```

### 挑戰3: 使用 Docker 容器作為目標
```bash
# 啟動測試容器
docker run -d --name ansible-target \
  -p 2222:22 \
  ubuntu:20.04 \
  /bin/bash -c "apt update && apt install -y openssh-server && service ssh start && sleep infinity"

# 設置容器的 SSH
# (需要額外的 Docker 和 SSH 設置步驟)
```

## ❓ 常見問題排除

### 問題1: ansible 指令找不到
```bash
# 解決方案：確認安裝路徑
which ansible
echo $PATH

# 如使用 pip 安裝，確保路徑正確
export PATH=$PATH:~/.local/bin
```

### 問題2: SSH 連線失敗
```bash
# 檢查 SSH 金鑰權限
ls -la ~/.ssh/
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub

# 測試直接 SSH 連線
ssh -v target-host
```

### 問題3: Permission denied
```bash
# 確認使用者有執行權限
ansible all -m command -a "whoami"

# 如需 sudo 權限
ansible all -b -m command -a "whoami"
```

## 📝 Lab 完成紀錄

### 執行結果記錄
```bash
# 記錄你的環境資訊
echo "=== Lab-01 完成記錄 ===" > lab-01-results.txt
echo "完成時間: $(date)" >> lab-01-results.txt
echo "Ansible 版本: $(ansible --version | head -1)" >> lab-01-results.txt
echo "Python 版本: $(python3 --version)" >> lab-01-results.txt
echo "" >> lab-01-results.txt

# 測試結果
echo "=== 連線測試結果 ===" >> lab-01-results.txt
ansible all -m ping >> lab-01-results.txt 2>&1

cat lab-01-results.txt
```

### 學習心得
記錄在學習筆記中：
- 安裝過程中遇到的問題
- SSH 設置的重點
- 第一次執行 ansible 指令的感受
- 對 Ansible 架構的初步理解

## 🔗 相關資源

- [Ansible Installation Guide](https://docs.ansible.com/ansible/latest/installation_guide/)
- [SSH Key Management](https://docs.ansible.com/ansible/latest/user_guide/connection_details.html)
- [Inventory Basics](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html)

---

**🎉 恭喜完成 Lab-01！** 

你已經成功建立了 Ansible 環境並完成第一次連線。接下來請：
1. 更新 [progress-tracker.md](../../progress-tracker.md) 中的狀態
2. 前往 [Lab-02](../lab-02/) 繼續學習 Ad-hoc 指令

**完成時間**: ___________