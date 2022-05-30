## 进入 `BIOS`

> Beelink(零刻) 所使用的BIOS为 `American Megatrends`，默认开机选择引导项为： 
>
> `F7` - to enter Boot Menu(进入引导菜单)
>
> `F4` - to Save & Exit(保存并退出)
>
> `F1` - General Help(帮助菜单)

- 打开电源，按键盘的 `DEL` 键进入 `BIOS`
	![Beelink SEi8 BIOS Setup-0001](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0001.png)
	![Beelink SEi8 BIOS Setup-0002](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0002.png)

## 禁用 `Secure Boot`

- 进入 `Security` - `Secure Boot` 选单![BIOS-Setup-0020](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0020.png)
- 将 `Secire Boot` 的状态由 `Enabled` 修改为 `Disabled`![BIOS-Setup-0021](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0021.png)

## 关闭 `CFG Lock`

- 进入 `Advanced` - `Power & Performance` 选单

  ![BIOS-Setup-0005](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0005.png)![BIOS-Setup-0006](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0006.png)

- 进入 `CPU - Power Management Control` 选单

  ![BIOS-Setup-0007](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0007.png)

- 光标移动到最后一行 `CPU Lock Configuration`  选单

  ![BIOS-Setup-0008](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0008.png)

- 将 `CFG Lock` 的状态由 `Enabled` 修改为 `Disabled`

  ![BIOS-Setup-0009](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0009.png)

  ![BIOS-Setup-0010](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0010.png)![BIOS-Setup-0011](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0011.png)

- 按 `ESC` 键退回到主界面

## 修改 `DVMT Pre-Allocated` 为 `64MB` 

修改 `DVMT Pre-Allocated` 为 `64MB` ，以便支持 `4K@60Hz` 显示模式

- 进入 `Chipset` - `System Agent (SA) Configuration` 选单![BIOS-Setup-0015](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0015.png)

-  进入 `Graphics Configuration` 选单![BIOS-Setup-0016](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0016.png)

- 光标移动到 `DVMT Pre-Allocated` ，将内存由 `32M` 修改为 `64M`![BIOS-Setup-0017](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0017.png)

  ![BIOS-Setup-0018](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0018.png)

## 调整 `CSM Support` 选项(非必要)

- 如果只安装支持 `UEFI` 引导的系统，可以禁用 `CSM`

  ![BIOS-Setup-0013](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0013.png)![BIOS-Setup-0014](https://raw.githubusercontent.com/daliansky/Beelink-SEI8-Hackintosh/main/Docs/Images/BIOS/BIOS-Setup-0014.png)

