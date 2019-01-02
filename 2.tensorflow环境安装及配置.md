## 一、tensorflow 环境安装几配置
### 1. 安装
##### **修改anaconda的镜像路径**
  `conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/`

  `conda config --set show_channel_urls yes`

### 2. 安装nb_conda
##### nb_conda用于jupyter多环境的管理
`conda install nb_conda`

### 3. 创建虚拟环境
`conda create -n tensorflow python=3.5`
### 4. 激活虚拟环境
`activate tensorflow`

### 5.安装cpu版
`conda install tensorflow`

### 6. jupyter notebook切换到tensorflow
(1).启动jupyter notebook

(2).进入有cell的页面

(3).kernel ->change kernel->切换到 tensorflow的虚拟环境
