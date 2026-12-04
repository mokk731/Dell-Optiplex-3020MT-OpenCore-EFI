可以正常引导！！！但网卡，声卡不正常。 

加入网卡驱动，改声卡驱动，就能正常使用。共享显存1.5GB


1, 加入RTL8111网卡驱动

    Kernel--Add---RealtekRTL8111.kext

    或进入Mac OS 后，先解锁S/L/E权限.
    
    cp -r ~/Desktop/RealtekRTL8111.kext /System/Library/Extensions/

2, 改声卡驱动

    Realtek ALC280 alcid=3，4，11，13，15，16，17,18,21
  
       NVRAM → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args   alcid=11  （临时用）

       或.DP--PciRoot---layout-id  11000000    (正式用)

   
3，在 OCAuxiliaryTools 中给 P4600 仿冒 HD4600，...   --202611

    核心是在 DeviceProperties --PciRoot(0x0)/Pci(0x2,0x0) 里为核显路径添加 device-id 和 AAPL,ig-platform-id 这两个键值
    AAPL,ig-platform-id：  填入 0600260A ,显存 1.5Gb   ,    这是 Haswell 桌面端用于显示输出的缓冲帧 ID。   
                           填入  0300220D  ,不亮黑屏 。   
                           填入  07002216 ，0A002E0A ，  Intel HD Graphics P4600 7 MB  太小了 。
    device-id：          填入 12040000。                这是把设备 ID 伪装成 HD4600 的 ID（0x0412 倒序）。


4，将 SMBIOS 改为 iMac16,1 ....安装 黑苹果macOS12  Monterey...   --202611


