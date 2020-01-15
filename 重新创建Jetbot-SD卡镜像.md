本页详细介绍如何从头开始创建JetBot SD卡镜像。

如果您想分发修改版的镜像，这篇文章将对您有用。

1. 参阅[Getting Started with Jetson Nano Developer Kit](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit)教程烧录SD卡
    * 使用用户名/密码 `jetbot / jetbot`
    * 确认系统设定为`log in automatically`
2. 将SD卡插入Jetson Nano并启动
3. 启用i2c权限

    ```
    sudo usermod -aG i2c $USER
    ```

4. 安装pip及其他python依赖

    ```
    sudo apt-get update
    sudo apt install python3-pip python3-pil
    sudo pip3 install --upgrade numpy 
    ```
5. 按照[教程](https://docs.nvidia.com/deeplearning/frameworks/)安装pre-built TensorFlow pip wheel。

6. 安装我们为该项目提供的pre-built PyTorch [pip wheel](https://drive.google.com/open?id=1Eq641Jqb2Q0KBKsVpAhU-vxB_Mqcfrjd)。
    ```
    sudo pip3 install torch-1.0.0a0+18eef1d-cp36-cp36m-linux_aarch64.whl
    sudo pip3 install torchvision
    ```
7. 安装traitlets (master, to support the `unlink()` method)
    ```
    sudo python3 -m pip install git+https://github.com/ipython/traitlets@master
    ```
8. 安装jupyter lab
    ```
    sudo apt install nodejs npm
    sudo pip3 install jupyter jupyterlab
    sudo jupyter labextension install @jupyter-widgets/jupyterlab-manager
    sudo jupyter labextension install @jupyterlab/statusbar
    jupyter lab --generate-config
    jupyter notebook password
    ```
    您输入的密码为`jetbot`（除非您使用了自定义密码）。
9. 安装此repo
    ```
    cd
    sudo apt install python3-smbus
    git clone https://github.com/NVIDIA-AI-IOT/jetbot
    cd jetbot
    sudo apt-get install cmake
    sudo python3 setup.py install
    ```
10. 安装Jetbot服务
    ```
    cd jetbot/utils
    python3 create_stats_service.py
    sudo mv jetbot_stats.service /etc/systemd/system/jetbot_stats.service
    sudo systemctl enable jetbot_stats
    sudo systemctl start jetbot_stats
    python3 create_jupyter_service.py
    sudo mv jetbot_jupyter.service /etc/systemd/system/jetbot_jupyter.service
    sudo systemctl enable jetbot_jupyter
    sudo systemctl start jetbot_jupyter
    ```
11. Make swapfile
    ```
    sudo fallocate -l 4G /var/swapfile
    sudo chmod 600 /var/swapfile
    sudo mkswap /var/swapfile
    sudo swapon /var/swapfile
    sudo bash -c 'echo "/var/swapfile swap swap defaults 0 0" >> /etc/fstab'
    ```
12. 将JetBot notebooks复制到主目录
    ```
    cp -r ~/jetbot/notebooks ~/Notebooks
    ```