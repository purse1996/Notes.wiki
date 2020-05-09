1. 创建一个环境
```
conda create --name <enviroment_name> python=3.4
```
2. 激活这个环境
```
source activate <enviroment_name>
```
3. 退出这个环境
```
source deactivate
```
4. 安装相关的包
```
conda install ***
conda install pytorch==1.1.0 torchvision==0.3.0 cudatoolkit=9.0 pytorch
conda install pytorch==1.0.0 torchvision==0.2.1 cuda90 pytorch


```
5. 列出当前所有的环境
```
conda env list
```
6. 删除已有的环境
```
conda remove --name tensorflow --all
```
7. 设置国内镜像
```
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/pytorch/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge/
conda config --set show_channel_urls yes
```

