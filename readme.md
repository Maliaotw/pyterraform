# pyterraform

用 Python 呼叫 Terraform，在 vSphere 上建立、修改、刪除虛擬機。每台 VM 有自己的 Terraform 工作目錄，參數從 Python 傳進去。

- **建立 VM**：`Create(...)` 從範本複製 `main.tf`、`variables.tf`，把參數寫成 `terraform.tfvars.json`，再依序跑 `init`、`plan`、`apply`。
- **兩種網路設定**：預設用 DHCP；`CustomIPCreate` 用靜態 IP，可以依 IP 所在網段自動選 VLAN 和 gateway。
- **修改、刪除**：`Update(...)` 改 CPU、記憶體、硬碟後重新 apply；`Delete(...)` 執行 destroy，`DeleteF` 跳過檢查強制刪除。
- **每一步都檢查結果**：解析 `plan` 和 `apply` 的輸出，確認新增、變更或刪除的資源數量不是 0，失敗就丟例外。

技術：Python 3、Terraform（vSphere provider）、`subprocess`。

---

## 快速開始

需要先裝好 [Terraform](https://developer.hashicorp.com/terraform/install)，並在 vCenter 準備好要複製的 VM 範本（預設叫 `Centos7`）。

1. 編輯 `conf/settings.py`：

   ```python
   TERRAFORM_DIR = "/path/to/pyterraform"   # 放 conf/ 範本的目錄
   PROJECT_DIR = "/path/to/workdir"         # 每台 VM 的工作目錄會建在 PROJECT_DIR/data/terraform/<hostname>/
   ```

2. 依你的環境修改預設值：`conf/dhcp/terraform_example.tfvars.json`、`conf/customip/terraform_example.tfvars.json`（Datacenter、Resource Pool、Datastore、網路、範本、CPU、記憶體、硬碟大小）。

3. 在 repo 根目錄執行（程式用 `from conf import settings`）：

   ```python
   from terraform import Create, CustomIPCreate, Update, Delete

   vcenter = dict(vcenter_server="vCenter 位址", vcenter_user="帳號", vcenter_pass="密碼")

   # DHCP
   Create(hostname="vm-test90", host="ESXi 主機", **vcenter)

   # 靜態 IP：依 ipaddress 所在網段，自動帶入 network 和 gateway
   CustomIPCreate(
       hostname="vm-test91", host="ESXi 主機",
       ipaddress="192.168.13.91", address="192.168.13.91", netmask="24",
       net_mapping_data=[
           {"lan": "192.168.13.0/24", "network": "VLAN13", "gateway": "192.168.13.1"},
           {"lan": "192.168.10.0/24", "network": "VLAN10", "gateway": "192.168.10.1"},
       ],
       **vcenter,
   )

   Update(hostname="vm-test90", vcpu="1", memory="4096", disk_size="150")
   Delete(hostname="vm-test90")
   ```

執行紀錄長這樣（`import terraform.log` 後會寫到 `logs/terraform.log`，要先建 `logs/` 目錄）：

```
2019/12/18 16:21:13 root     INFO     vm-test90	Create	{'hostname': 'vm-test90', 'ipaddress': '192.168.13.90', 'network': 'VLAN13', 'gateway': '192.168.13.1'}
2019/12/18 16:21:17 root     INFO     vm-test90 terraform init
2019/12/18 16:21:20 root     INFO     vm-test90 plan ok
2019/12/18 16:22:50 root     INFO     vm-test90 complete ok
2019/12/18 16:22:50 root     INFO     vm-test90 valid ok
2019/12/18 16:33:41 root     INFO     vm-test90	Delete	{'hostname': 'vm-test90'}
2019/12/18 16:33:51 root     INFO     vm-test90 complete ok
```

---

## 專案結構

```
terraform/
  base.py      Terraform 基底類別：工作目錄、init、plan、apply 與結果檢查
  create.py    Create（DHCP）、CustomIPCreate（靜態 IP）
  update.py    Update
  delete.py    Delete、DeleteF（強制刪除）
  log.py       寫入 logs/terraform.log 的 logging 設定
conf/
  settings.py  TERRAFORM_DIR、PROJECT_DIR
  dhcp/        DHCP 用的 main.tf、variables.tf、預設參數
  customip/    靜態 IP 用的 main.tf、variables.tf、預設參數
files/demo001/ 一台 VM 工作目錄的範例
test.py        使用範例
```

## 狀態

2019–2022 年寫的版本，用 Terraform 0.12 以後的語法。

- `Delete` 會先跑 `plan`，只有在設定沒被改過（No changes）時才刪除，否則丟例外；確定要刪請用 `DeleteF`。
- 靜態 IP 範本的變數叫 `address`，自動選 VLAN 用的參數叫 `ipaddress`，目前兩個都要傳。
- vCenter 帳密會寫進每台 VM 工作目錄的 `terraform.tfvars.json`，工作目錄不要放進版本控制。
- `conf/` 底下最上層的 `main.tf`、`variables.tf` 是舊版範本，程式實際用的是 `dhcp/`、`customip/`。
