# 这个文档用来完成自研RTL_SDR V4 的类SDR#软件的编写
## 同时也将作为我学习过程的见证，妄想借助他人来达到目的，简直不可理喻,终究需要自己的全力


###### 
在使用该软件之前，默认你已经成功完成了rtl-sdr驱动的安装以及venv的创建和pyrtlsdr,此时你需要获得一个工具包
详见：
https://github.com/Mr-Precise/rtl-sdr/releases?utm_source=chatgpt.com

下载对应系统的包之后，你需要将工具包里面的librtlsdr.dll的包放入你的venv\Scripts里,接下来之后尝试在代码中使用:

from rtlsdr import RtlSdr

确认没有报错


