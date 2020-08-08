<p>1. GNS3 설치
<p>(https://www.gns3.com/software)
<p>GNS3-2.1.17-all-in-one-regular.exe

<p>3. GNS3 실행(Setup Wizard)
<p>1) Run appliances in a virtual machine
<p>2) C:\Program Files\GNS3\gns3server.EXE
<p>127.0.0.1
<p>3080 TCP
<p>3) GNS3 VM download 후 GNS3.ova 파일을 VMWARE WORKSTATION으로 열기
<p>– sudo mkdir /usr/share/ovmf
<p>– GNS3 VM의 /usr/share/ovmf/디렉토리로 “OVMF-20160813.fd” 파일 sftp로 전송
<p>(gns3/gns3)

<p>4. New (appliance) template
<p>File > import an appliance template file > cisco-nxosv9k.gns3a (6k) > Next > Next

<p>5. gns3에서 vnet 등록
<p>C:\Windows\System32\vnetlib.dll 복사

<p>6. VMware 서버 등록
<p>1) Edit > Preferences > VMware > VMware VMs > New > Run this VMware VM on my local computer > VM list 선택
<p>2) Edit > Network Tab > Adapters 2 > Allow GNS3 to override non custom VMware adapter 체크
<p>3) Edit > Preferences > VMware > Advanced local settings > vmnet2 to vmnet19 Configure
<p>
<p>7. VMware 서버 Virtual Machine Settings
<p>1) Network Adapter : Custom(VMnet2) – 스위치 연동
<p>2) Network Adapter2 : NAT – 외부(인터넷) 접속

<p>8. N9K License
<p>config
<p> license grace-period
<p> end