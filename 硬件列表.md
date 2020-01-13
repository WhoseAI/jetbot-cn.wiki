这里列出了构成JetBot所需的一切，以及从供应商购买的链接。

有些零件是3D打印的。我们提供了打印这些零件所需的STL文件。请参阅我们的[3D打印]（3D打印）页面。

### -主体部分

每个JetBot都需要以下组件：（成本部分为“美元”参考价）

|  **料件** | **数量** | **成本** | **URL** | **备注** |
| --- | --: | --: | --- | --- |
| Jetson Nano | 1 |  $99.00 | [NVIDIA](https://developer.nvidia.com/embedded/buy/jetson-nano-devkit)  |  |
| Micro SD card | 1 | $13.99 | [Amazon](https://amzn.to/2Us6bOv) | 64GB |
| 电源适配器 | 1 | $7.50 | [Adafruit](http://bit.ly/af1995) | Micro USB, 5V, 2.5A |
| 电机 | 2 | $5.90 | [Adafruit](http://adafru.it/3777), [Amazon(1)](https://amzn.to/2MYln32), [Amazon(2)](https://amzn.to/2MU9zPb) | "TT"规格 |
| 电机驱动 | 1 | $19.95 | [Adafruit](http://adafru.it/2927), [Amazon](https://amzn.to/2GvJhBA) |  |
| Caster ball | 1 | $6.30 | [Amazon](http://amzn.com/B01N2S7CX6/) | 直径 1英寸 |
| 电池 | 1 | $15.99 | [Amazon](https://amzn.to/2WRcIUe) | 2x 5V/3A output, 10,000mAh |
| USB连接线 | 1 | $6.99 | [Amazon](http://amzn.com/B01N337FQF/) | Type A to Micro, right angle |
| *PiOLED* 显示屏 | 1 | $14.95 | [Adafruit](http://adafru.it/3527), [Amazon](https://amzn.to/2GgxUxX) |  |
| *PiOLED* 接头 | 1 | $5.95 | [Adafruit](http://adafru.it/1541), [Amazon](https://amzn.to/2taLSJf), [Sparkfun](https://www.sparkfun.com/products/12792) | 2x(3+) right angle male |
| 车体 | 1 | -- | [STL file](../../jetbot/blob/master/assets/chassis.stl) | see [3D printing](3d-printing) | |
| 摄像头座 | 1 | -- | [STL file](../../jetbot/blob/master/assets/camera_mount.stl) | see [3D printing](3d-printing) |

### -摄像头

您需要为JetBot配备一个具有适当传感器和视场的摄像头。请选择一个方案

#### 选项 1 (默认) - Leopard Imaging Camera

|  **料件** | **数量** | **成本** | **URL** | **备注** |
| --- | --: | --: | --- | --- |
| Camera | 1 | $29.00 | [Leopard Imaging](https://leopardimaging.com/product/li-imx219-mipi-ff-nano/) | LI-IMX219-MIPI-FF-NANO-**H145**|

#### 选项 2 - RPi Camera V2 + Lens Attachment

|  **料件** | **数量** | **成本** | **URL** | **备注** |
| --- | --: | --: | --- | --- |
| Camera | 1 | $23.90 | [Amazon](https://amzn.to/2MSi6lL), [Adafruit](http://adafru.it/3099) | 树莓派二代 |
| Camera镜头 | 1 | $18.99 | [Amazon(1)](https://amzn.com/B07HMXJ9Y1), [Amazon(2)](https://amzn.com/B07HF81BVL/), [eBay](https://ebay.us/Fz7HGd) | 160度广角 |

### -WIFI无线网卡

您需要为每个JetBot配备网卡。请选择一个方案。

#### 选项 1 (默认) - M2接口+天线

|  **料件** | **数量** | **成本** | **URL** | **备注** |
| --- | --: | --: | --- | --- |
| WiFi网卡 | 1 | $18.95 | [Amazon](https://amzn.to/2WKEkum), [NewEgg](https://www.neweggbusiness.com/Product/Product.aspx?Item=9SIV21M85N2699) | M2, Intel Wireless-AC 8265 |
| WiFi天线 | 2 | $5.06 | [Arrow](https://www.arrow.com/en/products/2042811100/molex) | U.FL connectors |

#### 选项 2 - USB Dongle

> 注意（5/17/2019）：我们正在跟踪下面的USB WiFi网卡的Linux驱动问题，这可能会导致连接问题。您可以在[此论坛帖子](https://devtalk.nvidia.com/default/topic/1049303/jetson-nano/jetson-nano-wifi-/post/5329699/#5329699)中找到信息。 目前，我们建议使用上面列出的选项1。感谢那些发现此问题的人！

|  **料件** | **数量** | **成本** | **URL** | **备注** |
| --- | --: | --: | --- | --- |
| WiFi Dongle | 1 | $9.99 | [Amazon](https://amzn.com/B003MTTJOY/) | RTL8192U chipset |

### -车轮（不同尺寸需搭配不同的脚轮3D打印）

每个JetBot需要带有“TT”电动机轴连接器的车轮。请选择一个方案。

#### 选项 1 - 60mm

|  **料件** | **数量** | **成本** | **URL** | **备注** |
| --- | --: | --: | --- | --- |
| 车轮 | 2 | $5.00 | [Adafruit](http://adafru.it/3757) | 60mm 直径 |
| 脚轮座 | 1 | -- | [STL file](../../jetbot/blob/master/assets/caster_base_60mm.stl) | for 60mm wheel |
| 脚轮罩 | 1 | -- | [STL file](../../jetbot/blob/master/assets/caster_shroud_60mm.stl) | for 60mm wheel |

#### 选项 2 - 65mm

|  **料件** | **数量** | **成本** | **URL** | **备注** |
| --- | --: | --: | --- | --- |
| 车轮 | 2 | $3.00 | [Adafruit](https://www.adafruit.com/product/3763) | 65mm diameter |
| 脚轮罩 | 1 | -- | [STL file](../../jetbot/blob/master/assets/caster_base_65mm.stl) | for 65mm wheel|
| 脚轮罩 | 1 | -- | [STL file](../../jetbot/blob/master/assets/caster_shroud_65mm.stl) | for 65mm wheel |

### -辅助五金工具

您需要以下部分来组装JetBot。它们以散装形式提供，因此请订购要组装JetBots所需的数量。

|  **Part** | **Qty per JetBot** | **Qty per pack** | **Cost per JetBot** | **URL** | **Notes** |
| --- | --- | --: | --: | --: | --- |
|  粘合垫 | 2 | 48 | $0.14 | [Amazon](http://amzn.com/B01FIK56Q4) | 固定电池用 |
|  M2 螺丝 | 20 | 100 | $1.29 | [Amazon](http://amzn.com/B00YBMRAH4) | 8mm long, 自攻 |
|  M3 螺丝 | 4 | 60 | $0.47 | [Amazon](https://amzn.to/2tcdluk) | 固定TT电机用，25mm long|
|  M3 螺母 | 4 | 100 | $0.24 | [Amazon](https://amzn.to/2tb8PMo) |  |
|  杜邦线 | 4 | 40 | $0.13 | [Amazon](https://amzn.to/2tacYQD) | 母-母, ~20cm |

## -下一步

请按照 [硬件安装](硬件安装) 步骤进行组装.