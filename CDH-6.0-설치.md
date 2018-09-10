## 사전작업

### 클라이언트 설정(개인 PC 또는 랩탑)

```bash
$ sudo vi /etc/hosts

# sprak test node
10.12.14.215	spark-manager1
10.12.14.220	spark-manager2
10.12.14.210	spark-node1
10.12.14.211	spark-node2
10.12.14.212	spark-node3
10.12.14.213	spark-node4
10.12.14.214	spark-node5
10.12.14.219	spark-node6
```

### 클러스터 설정(8대 노드 동일, 호스트 이름만 변경)

```bash
$ ssh -i dev-bigdata.pem centos@spark-master1

$ sudo vi /etc/ssh/sshd_config
#PasswordAuthentication no
PasswordAuthentication yes

$ sudo systemctl restart sshd
$ sudo systemctl status sshd
● sshd.service - OpenSSH server daemon
   Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; vendor preset: enabled)
   Active: active (running) since 월 2018-09-10 06:48:34 UTC; 5s ago
     Docs: man:sshd(8)
           man:sshd_config(5)
 Main PID: 19168 (sshd)
   CGroup: /system.slice/sshd.service
           └─19168 /usr/sbin/sshd -D

$ sudo adduser spark
$ sudo passwd spark
$ sudo vi /etc/hosts
192.168.2.53    spark-manager1
192.168.2.54    spark-manager2
192.168.2.20    spark-node1
192.168.2.21    spark-node2
192.168.2.22    spark-node3
192.168.2.23    spark-node4
192.168.2.24    spark-node5
192.168.2.25    spark-node6

$ sudo vi /etc/hostname 
spark-manager1

$ sudo vi /etc/sysconfig/network
HOSTNAME spark-manager1

$ sudo hostnamectl set-hostname spark-node1
$ exit
```
나머지 모두 반복해서 설정

