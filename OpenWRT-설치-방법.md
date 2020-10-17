1. 개발 환경 만들기
  . OS : Ubuntu 20.04 LTS
       https://ubuntu.com/
  - UBuntu에서 네트워크 변경 하는 방법
    => sudo vi /etc/netplan/01-network-manager-all.yaml 파일 수정 수 sudo netplan apply
     [파일내용]
     [  
network:
  version: 2
  renderer: NetworkManager
  ethernets:
     enp0s3:
       dhcp6: no
       addresses: [192.168.0.201/24]
       gateway4: 192.168.0.1
       nameservers:
            addresses: [8.8.8.8]
}


2. OpenWRT 소스 받기
   . 컴파일 필요 rpm
     sudo apt install subversion g++ zlib1g-dev build-essential git python time
     sudo apt install libncurses5-dev gawk gettext unzip file libssl-dev wget
     sudo apt install libelf-dev
     sudo apt install build-essential libncurses5-dev python unzip

   . git clone
      git clone https://git.openwrt.org/openwrt/openwrt.git/ openwrt

3. 컴파일
   . openwrt 최상위 디렉토리에서 "make menuconfig" 입력
   . [make menuconfig]
          Target System => Broadcom BCM27xxx
          Subtarget => BCM2710 64bit
          Target Profile => Raspberry Pi 3B/3B+/3CM
        => SAVE 선택 후 종료
   . make V=99



       