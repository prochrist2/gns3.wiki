1. GNS3 설치
(https://www.gns3.com/software)
GNS3-2.1.17-all-in-one-regular.exe

3. GNS3 실행(Setup Wizard)
1) Run modern IOS
2) C:\Program Files\GNS3\gns3server.EXE
127.0.0.1
3080 TCP
3) GNS3 VM download 후 GNS3.ova 파일을 VMWARE WORKSTATION으로 열기
– sudo mkdir /usr/share/ovmf
– GNS3 VM의 /usr/share/ovmf/디렉토리로 “OVMF-20160813.fd” 파일 sftp로 전송
(gns3/gns3)

4. New appliance template
File > import an appliance template file > cisco-nxosv9k.gns3a (6k) > Next > Next

5. gns3에서 vnet 등록
C:\Windows\System32\vnetlib.dll 복사

6. zabbix 서버 등록
1) Edit > Preferences > VMware > VMware VMs > New > Run this VMware VM on my local computer > VM list 선택
2) Edit > Network Tab > Adapters 2 > Allow GNS3 to override non custom VMware adapter 체크

7. zabbix 서버 Virtual Machine Settings
1) Network Adapter : Custom(VMnet2) – 스위치 연동
2) Network Adapter2 : NAT – 외부(인터넷) 접속