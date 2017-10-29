# imwrite

### 函数原型

bool imwrite(const string& filename, inputArray img, const vector<int>& params=vector<int>());

### 参数说明

|参数          |说明           |
|--------------|--------------|
|filename      |文件名称，带后缀|
|img           |图像数据|
|params        |为特定格式保存的参数编码，一般不需要填写|

<br><br>
# namedWindow

### 函数原型

void namedWindow(const steing & winname, int flags = WINDOW_AUTOSIZE);

### 参数说明

|参数                          |说明                        |
|------------------------------|---------------------------|
|winname                       |窗口名称                    |
|flags                         |窗口的标识                  |

### flags取值

|取值                           |说明                        |
|-------------------------------|---------------------------|
|WINDOW_NORMAL                  |用户可改变大小，无限制       |
|WINDOW_AUTOSIZE                |自动调整大小适应图像，用户不能改变|
|WINDOW_OPENGL                  |支持OpenGL                  |

<br><br>
# imshow

### 函数原型

void imshow(const string& winname, InputArray mat);

### 参数说明
|参数                            |说明                         |
|--------------------------------|----------------------------|
|winname                         |显示的窗口名称                |
|mat                             |需要显示的图像                |

# imread

### 函数原型

<br><br>
Mat imread(const string& filename, int falgs = 1);

### 参数说明

|参数                             |说明                          |
|---------------------------------|-----------------------------|
|filename                         |图像路径，windows支持的格式：<br>windows位图：bmp、dib<br>JPEG：jpeg、jpg、jpe<br>JPEG 2000：jp2<br>PNG：png<br>便携文件：pbm、pgm、ppm<br>Sun rasters光栅：sr、ras<br>TIFF：tiff、tif<br>|
|flags                            |载入标识，指定颜色类型，默认为1，三色通道彩图，枚举类型|