
# Cisco Router Modes Explanation (Khmer Translation with Keywords)

### 🔹 1) **User EXEC Mode** (គេហៅថា *exec mode*)
- **Prompt:** `Router>`
- **គោលបំណង:** មើលព័ត៌មានមូលដ្ឋាន ប៉ុន្តែមិនអាចកែប្រែការកំណត់បានទេ  
- **ពាក្យបញ្ជាឧទាហរណ៍:** `ping`, `show ip interface brief`, `show version`  
👉 ស្រដៀង **read-only mode** សម្រាប់ពិនិត្យលឿនៗ

---

### 🔹 2) **Privileged EXEC Mode**
- **Prompt:** `Router#`
- **ចូលទៅកាន់ Mode នេះ:** ពី `Router>` វាយ `enable`  
- **ចេញមកវិញ:** `disable`
- **គោលបំណង:** មើលព័ត៌មានលម្អិត និងចូលទៅកាន់ **configuration modes**  
- **ពាក្យបញ្ជាឧទាហរណ៍:** `show running-config`, `copy running-config startup-config`, `reload`  
👉 ស្រដៀង **admin mode**

---

### 🔹 3) **Global Configuration Mode**
- **Prompt:** `Router(config)#`
- **ចូលទៅកាន់ Mode នេះ:** ពី `Router#` វាយ `configure terminal`  
- **ចេញ/បិទ:** `exit` ឬ `end`
- **គោលបំណង:** កែប្រែ **router configuration** ហើយអាចចូល **sub-modes** ដូចជា interface, line, router protocol
- **ពាក្យបញ្ជាឧទាហរណ៍:**  
  - `hostname MyRouter`  
  - `interface GigabitEthernet0/0`  
  - `router rip`

---

### ⚡ តារាងសង្ខេប

| Mode | Prompt | វិធីចូល | អ្វីដែលអាចធ្វើបាន |
|---|---|---|---|
| User EXEC | `Router>` | Login | ពិនិត្យមូលដ្ឋាន |
| Privileged EXEC | `Router#` | `enable` | ពិនិត្យលម្អិត, ចូល config |
| Global Config | `Router(config)#` | `configure terminal` | កែប្រែការកំណត់ |
