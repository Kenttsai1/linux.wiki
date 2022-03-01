##
```
本次上課下載putty winscp

```



## terminal
```
# super user
su

# 清除螢幕
clear

# 檢查 iptables 服務是否正在運行
systemctl status iptables

# 停止正在執行的 iptables 服務
systemctl stop iptables

# 將 iptables 服務永久關閉
systemctl mask iptables

# 檢查 firewalld 服務狀態
systemctl status firewalld

# 設定開機自動啟動 firewalld 服務 若要關閉改為disable
systemctl enable firewalld // systemctl disable firewalld 


gedit /etc/selinux/config 基操
SELINUX=disabled
```