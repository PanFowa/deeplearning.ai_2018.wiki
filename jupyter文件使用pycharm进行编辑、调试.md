 **使用jupyter notebook调试代码极为不方便，需借助jupytext对ipynb和py文件进行管理。当使用IDE编辑py文件内容后，刷新即可在jupyter notebook加载新的内容**
### 1. 安装 
> `pip install jupytext --upgrade`
>  or 
> `conda install -c conda-forge jupytext`

### 2. 配置
>(1). 生成jupyter notebook的配置文件

>`jupyter notebook --generate-config`

>(2). 启用jupyter notebook的内容管理器

>编辑.jupyter/jupyter_notebook_config.py (windows环境中.jupyter在当前用户的路径下，如C:\Users\admin\.jupyter)

>(3). 重启jupyter note book
> `jupyter notebook`

>(4). 用浏览器访问jupyter notebook并配置jupytext文件管理器管理的文件类型
>>进入有cell的页面>Edit,找到Edit Notebook Metadata >进入编辑页面>粘贴以下内容：
`"jupytext": {"formats": "ipynb,py"},`

添加后
```
{

  "jupytext": {"formats": "ipynb,py"},

  "kernelspec": {

    (...)

  },
  "language_info": {
    (...)
  }
}
```
>(5). 在浏览器中访问notebook并进入需要使用IDE进行调试的ipynb文件 > File -> Download as -> Python (.py)

>(6). 将第(5)步中生成的.py文件拷贝到ipynb的同一个目录下，并保持文件名同名(如abc.ipynb则生成后的.py文件应为abc.py)。一般使用jupyter notebook->Download as生成的.py文件与.ipynb文件名一致

### 现在就可以愉快的使用IDE对.py文件进行编辑和调试啦。保存后重新刷新浏览器，新改的内容就在jupyter notebook页面中显示啦

#### 喜欢看英文原文档的童鞋，传送门在此[jupytext](https://github.com/mwouts/jupytext)