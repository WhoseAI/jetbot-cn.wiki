本页列出了JetBot随附的Examples。

> 确保按照[软件设置](软件设置)中所述将机器人连接到WiFi。

### 示例 1 - Basic Motion

在此示例中，我们将通过从Web浏览器进行编程控制JetBot。

<a href="http://bbs.gpuworld.cn/resources/Git/JL01_Basic-Motion.png"><img src="http://bbs.gpuworld.cn/resources/Git/JL01_Basic-Motion.png" height="320"></a>

1. 通过浏览器导航至``http://<jetbot_ip_address>:8888``连接Jetbot

2. 使用默认密码登录 ``jetbot``
3. 导航至``~/Notebooks/basic_motion/``
4. 在notebook打开并运行 [``basic_motion.ipynb``](../../jetbot/blob/master/notebooks/basic_motion/basic_motion.ipynb)
    > 确保JetBot有足够的移动空间。

### 示例 2 - Teleoperation 摇杆控制

> 运行此示例需要将游戏手柄连接到您的工作站。

在此示例中，我们将远程遥控JetBot，查看实时视频并保存截图！

<a href="http://bbs.gpuworld.cn/resources/Git/JL02_Teleoperation.png"><img src="http://bbs.gpuworld.cn/resources/Git/JL02_Teleoperation.png" height="320"></a>

1. 通过浏览器导航至``http://<jetbot_ip_address>:8888``连接Jetbot

2. 使用默认密码登录 ``jetbot``
3. 通过选择``Kernel`` -> ``Shutdown All Kernels...``关闭其他所有正在运行的进程
4. 导航至``~/Notebooks/teleoperation/``
5. 打开并运行[``teleoperation.ipynb``](../../jetbot/blob/master/notebooks/teleoperation/teleoperation.ipynb)

### 示例 3 - Collision Avoidance 避障

在此示例中，我们将收集一个 *image classification*数据集，该数据集将用于帮助确保JetBot的安全！我们将教JetBot检测``free``和``blocked``两种情况。我们将使用此AI classifier防止JetBot进入危险区域。

#### Step 1 - 在JetBot上收集数据

> 我们提供了[预先训练的模型](https://drive.google.com/open?id=1UsRax8bR3R-e-0-80KfH2zAt-IyRPtnW) 因此您可以依据需求跳至Step 3，该模型使用带有广角的Raspberry Pi V2 Camera收集的有限数据进行训练。

<a href="http://bbs.gpuworld.cn/resources/Git/JL03a_Data-Collection.png"><img src="http://bbs.gpuworld.cn/resources/Git/JL03a_Data-Collection.png" height="320"></a>

1. 通过浏览器导航至``http://<jetbot_ip_address>:8888``连接Jetbot

2. 使用默认密码登录 ``jetbot``
2. 通过选择``Kernel`` -> ``Shutdown All Kernels...``关闭其他所有正在运行的进程
3. 导航至``~/Notebooks/collision_avoidance/``
4. 打开并运行``data_collection.ipynb``

#### Step 2 - 训练神经网络

<a href="http://bbs.gpuworld.cn/resources/Git/JL03b_Training.png"><img src="http://bbs.gpuworld.cn/resources/Git/JL03b_Training.png" height="320"></a>

##### Option 1 - 在Jetson nano上训练
1. 关闭Jetson Nano并拔下micro usb充电线
2. 使用5V电源为Jetson Nano供电。
3. 通过浏览器导航至``http://<jetbot_ip_address>:8888``连接Jetbot
4. 使用默认密码登录 ``jetbot``
5. 在Jupyter Lab页面导航至``~/collision_avoidance``
6. 将避障[training notebook](../../jetbot/blob/master/notebooks/collision_avoidance/train_model.ipynb)移动到此文件夹
7. 打开并运行``train_model.ipynb``

##### Option 2 - 在其他GPU machine训练
1. 连接到已安装PyTorch且正在运行Jupyter Lab服务器的机器
2. 将避障[training notebook](../../jetbot/blob/master/notebooks/collision_avoidance/train_model.ipynb)移动到此机器
3. 打开并运行``train_model.ipynb``

#### Step 3 - 在JetBot上运行实时演示

<a href="http://bbs.gpuworld.cn/resources/Git/JL03c_Live-demo.png"><img src="http://bbs.gpuworld.cn/resources/Git/JL03c_Live-demo.png" height="320"></a>

1. 通过充电宝为Jetbot供电
2. 重新导航至 ``http://<jetbot_ip_address>:8888``连接Jetbot
3. 使用默认密码登录 ``jetbot``
4. 通过选择``Kernel`` -> ``Shutdown All Kernels...``关闭其他所有正在运行的进程
5. 导航至``~/Notebooks/collision_avoidance``
6. 打开并运行``live_demo.ipynb``
    > 保持谨慎，并给JetBot足够的空间移动。

#### 视频

该视频显示了多个JetBots运行避障

[![](http://img.youtube.com/vi/6cLk9TSgFSw/0.jpg)](http://player.polyv.net/videos/player.swf?vid=ccc3f210f3434a7a292c9f25bfdf3de0_c "Launching of JetBots")

### 示例 4 - Object Following 对象跟随

在这个例子中，我们将使用预先训练的模型使JetBot能够检测像`Person`，`Cup`和`Dog`的普通物体并跟随。在执行此示例时，JetBot将同时运行示例3中的避障模型，以确保其安全！
<a href="http://bbs.gpuworld.cn/resources/Git/JL04_Object-Following.png"><img src="http://bbs.gpuworld.cn/resources/Git/JL04_Object-Following.png" height="320"></a>

1. 通过浏览器导航至``http://<jetbot_ip_address>:8888``连接Jetbot
2. 通过选择``Kernel`` -> ``Shutdown All Kernels...``关闭其他所有正在运行的进程
3. 导航至``~/Notebooks/object_following/``
4. 将预先训练模型[ssd_mobilenet_v2_coco.engine](https://drive.google.com/open?id=1RnNBHPDphIOWwHCSfeMCWQ7XN3w3tKFD) 移动到此文件夹
    > Also make sure the collision avoidance model from 示例 3 is in ``~/Notebooks/collision_avoidance``
4. 打开并运行``live_demo.ipynb``
    > 保持谨慎，并给JetBot足够的空间移动。

#### 视频

该视频显示JetBot跟随人并避免障碍

[![](http://img.youtube.com/vi/MBUEbU9Q6wg/0.jpg)](http://player.polyv.net/videos/player.swf?vid=ccc3f210f39e9fea8b766d54af6757d8_c "Dancing with JetBot")

## Next

使JetBot更智能

* 收集更多避障的数据
* 试用不同的神经网络架构（[torchvision](https://pytorch.org/docs/stable/torchvision/models.html)包中有很多！）
* 在新的任务中修改目标（例：`cat`/ `no cat`.如果有`cat`就`run`）

创建全新的东西！

* 修改自己项目的避撞示例
* 在Jetson Nano上尝试新的配件. 使用Jetson GPIO和[Adafruit Blinka](https://blog.adafruit.com/2019/03/18/adafruit-blinka-support-for-the-nvidia-jetson-series-nvidia-gtc19-nvidiaembedded/)很容易

与我们分享

* [NVIDIA Developer Forums](https://devtalk.nvidia.com/default/board/372/jetson-projects/)
