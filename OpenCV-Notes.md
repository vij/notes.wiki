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

<br><br>
# imread

### 函数原型

Mat imread(const string& filename, int falgs = 1);

### 参数说明

|参数                             |说明                          |
|---------------------------------|-----------------------------|
|filename                         |图像路径，windows支持的格式：<br>windows位图：bmp、dib<br>JPEG：jpeg、jpg、jpe<br>JPEG 2000：jp2<br>PNG：png<br>便携文件：pbm、pgm、ppm<br>Sun rasters光栅：sr、ras<br>TIFF：tiff、tif<br>|
|flags                            |载入标识，指定颜色类型，默认为1，三色通道彩图，枚举类型|

<br><br>
# Mat类

### 简介

Mat类由两部分组成：矩阵头（包含矩阵尺寸、存储方法、存储地址等信息）和一个指向存储所有像素值的矩阵（根据所选存储方法的不同，矩阵可以是不同的维数）的指针。矩阵头的尺寸是常数值，但矩阵本身的尺寸会依图像的不同而不同，通常比矩阵头的尺寸大数个量级。

Mat类型对象在相互赋值和拷贝时，只拷贝信息头，共享像素矩阵，通过指向同一地址的指针实现，一旦某一个对象对像素矩阵进行改变，其他对象也会同时改变。Mat类采用引用计数机制，每次被复制时引用值加1，释放时引用值减1，当引用值为0时，释放像素矩阵，否则只释放矩阵头。如果需要完整复制Mat对象，可以采用clone或者copyTo。

### 显示创建Mat对象的七种方法

|方法                           |示例                         |说明                                                  |
|-------------------------------|----------------------------|------------------------------------------------------|
|使用Mat()构造函数               |Mat m(2,2,CV_8UC3,Scalar(0,0,255));|首先定义尺寸(2*2)，然后指定存储元素的数据类型以及每个矩阵点的通道数，CV_[The number of bits per item][Signed or Unsigned][Type Prefix]C[The channel number]|
|C/C++构造函数                   |int sz[3] = {2, 2, 2};<br>Mat m(3,sz,CV_8UC,Scalar::all(0));|指定维数，然后传递一个指向数组的指针，数组包含每个维度的尺寸|
|为已存在的IplImage指针创建信息头 |IplImage* img = cvLoadImage("1.jpg", 1);<br>Mat m(img);|从IplImage*到Mat的转换|
|利用Create函数                  |m.Create(4, 4, CV_8UC(2));   |该方法不能为矩阵设初值，只是在改变尺寸时重新为矩阵数据开辟内存|
|Matlab式的初始化方式            |Mat m = Mat::eye(4, 4, CV_64F);<br>Mat m = Mat::ones(2, 2, CV_32F);<br>Mat m = Mat::zeros(3, 3, CV_8UC1);|4\*4单位矩阵<br>2\*2的全1矩阵<br>3\*3的0矩阵|
|对小矩阵使用逗号分隔的初始化函数  |Mat m = (Mat_<double>(2, 2) << 1, 2, 3, 4);|只适用于小矩阵|
|为已存在的对象创建新的信息头      |Mat m1 = m.row(1).clone();|使用clone或者coptTo函数，会完全复制矩阵，包括像素矩阵|

<br><br>
# addWeighted

### 函数原型

void addWeighted(InputArray src1, double alpha, InputArray src2, double beta, double gamma, OutputArraydst, int dtype= -1);

### 参数说明

|参数        |说明                                                   |
|------------|------------------------------------------------------|
|src1        |需要加权的第一个数组，常常填一个Mat                      |
|alpha       |第一个数组的权重                                        |
|src2        |需要加权的第二个数组，需要和第一个数组具有相同的尺寸和通道数|
|beta        |第二个数组的权重                                        |
|gamma       |加到权重总和上的标量值                                   |
|dst         |输出的数组，它和输入的两个数组具有相同的尺寸和通道数        |
|dtype       |输出阵列的可选深度，默认值-1，当两个输入数组具有相同深度时，这个参数设置为-1，即等同于src1.depth()|

<br><br>
# split

### 函数原型

void split(const Mat& src, Mat* mvbegin);
void split(InputArray m, OutputArrayOfArrays mv);

### 参数说明

|参数         |说明                               |
|-------------|----------------------------------|
|m或者src     |需要进行分离的多通道数组             |
|mv或者mvbegin|函数的输出数组或者输出的vector容器   |

<br><br>
# merge

### 函数原型
void merge(const Mat* mv, size_tcount, OutputArray dst);
void merge(InputArrayOfArrays mv, OutputArray dst);

### 参数说明
|参数     |说明                                                                           |
|---------|------------------------------------------------------------------------------|
|mv       |需要被合并的输入矩阵或者vector容器的阵列，这个参数中所有的矩阵必须有着一样的尺寸和深度|
|count    |当mv为一个空白的C数组时，代表输入矩阵的个数，必须大于1                             |
|dst      |输出矩阵，和mv[0]拥有一样的尺寸和深度，并且通道的数量是矩阵阵列中的通道的总数        |