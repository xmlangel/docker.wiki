https://www.zabbix.com/download 에서 소스파일 다운로드.

여기에서 사용된 소스는 
````
http://sourceforge.net/projects/zabbix/files/ZABBIX%20Latest%20Stable/3.4.1/zabbix-3.4.1.tar.gz/download
````
````
tar -xvf zabbix-3.4.1.tar.gz

cd zabbix-3.4.1

./configure --enable-agent

checking for a BSD-compatible install... /usr/bin/install -c
checking whether build environment is sane... yes
checking for a thread-safe mkdir -p... ./install-sh -c -d
checking for gawk... no
checking for mawk... no
checking for nawk... no
checking for awk... awk
checking whether make sets $(MAKE)... yes
checking whether m
~~~~~~
....
중략
....
  Enable Java gateway:   no

  LDAP support:          no
  IPv6 support:          no

***********************************************************
*            Now run 'make install'                       *
*                                                         *
*            Thank you for using Zabbix!                  *
*              <http://www.zabbix.com>                    *
***********************************************************

➜  zabbix-3.4.1 make
Making all in src
Making all in libs
...
중략
...
Making all in upgrades
make[1]: Nothing to be done for `all'.
make[1]: Nothing to be done for `all-am'.
````

Agent의 경로는 아래와 같다.

```
agent : ./src/zabbix_agent/zabbix_agentd
conf file: ./conf/zabbix_agentd.conf
```

디릭토리 생성 및 파일복사
```
sudo mkdir -p /usr/local/etc /usr/local/sbin

```
파일복사
```
sudo cp ./src/zabbix_agent/zabbix_agentd /usr/local/sbin/
sudo cp ./conf/zabbix_agentd.conf /usr/local/etc/
```

실행파일작성
sudo vi /Library/LaunchDaemons/org.zabbix.zabbix_agent.plist
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Label</key>
	<string>org.zabbix.zabbix_agent</string>
	<key>ProgramArguments</key>
	<array>
		<string>/usr/local/sbin/zabbix_agentd</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
	<key>UserName</key>
	<string>zabbix-agent</string>
</dict>
</plist>
```