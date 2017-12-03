# imwrite

将图像数据写到文件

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

命名并创建一个窗口，如果winname为已有窗口名，则此函数不会做任何事情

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

展示图像到指定窗口名的窗口中

### 函数原型

void imshow(const string& winname, InputArray mat);

### 参数说明
|参数                            |说明                         |
|--------------------------------|----------------------------|
|winname                         |显示的窗口名称                |
|mat                             |需要显示的图像                |

<br><br>
# imread

从文件读入一幅图像到内存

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

将两幅图像进行线性混合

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

将图像进行多通道分离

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

将多图像数据进行合并

### 函数原型
void merge(const Mat* mv, size_tcount, OutputArray dst);
void merge(InputArrayOfArrays mv, OutputArray dst);

### 参数说明
|参数     |说明                                                                           |
|---------|------------------------------------------------------------------------------|
|mv       |需要被合并的输入矩阵或者vector容器的阵列，这个参数中所有的矩阵必须有着一样的尺寸和深度|
|count    |当mv为一个空白的C数组时，代表输入矩阵的个数，必须大于1                             |
|dst      |输出矩阵，和mv[0]拥有一样的尺寸和深度，并且通道的数量是矩阵阵列中的通道的总数        |

<br><br>
# dft

对一维或二维浮点数数组进行正向或者反向傅里叶变换

### 函数原型

void dft(InputArray src, OutputArray dst, int flags = 0, int nonzeroRows = 0);

### 参数说明
|参数       |说明                                               |
|-----------|--------------------------------------------------|
|src        |输入矩阵，可以为实数或者虚数                         |
|dst        |输出矩阵，尺寸和类型取决于标识符，也就是第三个参数flags|
|flags      |转换的标识符，默认值0，取值可以为下表中的结合         |
|nonzeroRows|默认值0，当非0时，函数会假设只有输入矩阵的第一个非零行包含非零元素，或只有输出矩阵的第一个非零行包含非零元素，这样的话，函数就可以对其他行进行更高效的处理，以节省时间开销|

### flags取值
|标识符               |意义                                                          |
|--------------------|--------------------------------------------------------------|
|DFT_INVERSE         |用一维或二维逆变换代替默认的正向变换                             |
|DFT_SCALE           |缩放比例标识符，输出的结果都会以1/N进行缩放，通常会结合DFT_INVERSE一起使用|
|DFT_ROWS            |对输入矩阵每行进行正向或反向变换，此标识符可以在处理多种矢量的时候用于减小资源开销，这些处理常常是三维或高维变换等复杂操作|
|DFT_COMPLEX_OUTPUT  |进行一维或二维实数矩阵正变换，这样的结果虽然是复数阵列，但拥有复数的共轭对称性，所以可以被写成一个拥有同样尺寸的实数阵列|
|DFT_REAL_OUTPUT     |进行一维或二维复数数组反变换，这样的结果通常是一个大小相同的复矩阵，如果输入的矩阵有复数的共轭对称性，便会输出实矩阵|

<br><br>
# getOptimalDFTSize

函数返回给定向量尺寸的傅里叶最优尺寸大小，为了提高离散傅里叶变换的运行速度，需要扩充图像，而具体扩充多少，就由这个函数来计算得到

### 函数原型

int getOptimalDFTSize(int vecsize);

此函数的唯一一个参数为int型的vecsize，向量尺寸，即图片的rows、cols。

<br><br>
# copyMakeBorder

扩充图像边界

void copyMakeBorder(InputArray src, OutputArray dst, int top, int bottom, int left, int right, int borderType, const Scalar& value = Scalar());

### 参数说明

|参数         |说明                                                               |
|-------------|------------------------------------------------------------------|
|src          |输入图像，填Mat类的对象即可                                         |
|dst          |输出图像，须和src有一样的尺寸和类型，且size应该为Size(src.clos+left+right, src.rows+top+bottom)|
|top/bottom/left/right|在src的四个方向上扩充多少像素                               |
|borderType   |边界类型，常见取值为BORDER_CONSTANT，可参考borderInterpolate获得更多的细节|
|value        |默认值Scalar()，可以理解为默认值0，当borderType为BORDER_CONSTANT时，这个参数表示边界值|

<br><br>
# magnitude

计算二维矢量的幅值

### 函数原型

void magnitude(InputArray x, InputArray y, OutputArray magnitude);

### 参数说明
|参数     |说明                             |
|---------|--------------------------------|
|x        |表示矢量的浮点型X坐标值，也就是实部|
|y        |表示矢量的浮点型Y坐标值，也就是虚部|
|magnitude|输出的幅值，与x有同样的尺寸和类型  |

<br><br>
# log

计算每个数组元素绝对值的自然对数

### 函数原型

void log(InputArray src, OutputArray dst);

第一个参数为输入图像，第二个参数为得到的对数值

<br><br>
# normalize

进行矩阵归一化

### 函数原型

void normalize(InputArray src, OutputArray dst, double alpha = 1, double beta = 0, int norm_type = NORM_L2, int dtype = -1, InputArray mask = noArray());

### 参数说明

|参数      |说明                                                        |
|----------|-----------------------------------------------------------|
|src       |输入图像，Mat类对象即可                                      |
|dst       |输出结果，src有一样的尺寸和类型                               |
|alpha     |归一化后的最大值，默认值1                                    |
|beta      |归一化后的最大值，默认值0                                    |
|norm_type |归一化类型，默认值NORM_L2|
|dtype     |默认值-1，当此参数取负值时，输出矩阵和src有同样的类型，否则，和src有同样的通道数，且此时图像深度为CV_MAT_DEPTH(dtype)|
|mask      |可选的操作掩膜，有默认值noArray()|

<br><br>
# FileStorage

OpenCV中XML和YAML文件的存储类，封装了所有相关信息，它是OpenCV从文件中读取数据或向文件中写数据时必须要使用的一个类。

### 操作步骤

* 实例化一个FileStorage类的对象，并打开要进行操作的文件
* 使用<<操作符进行文件的写操作，使用>>操作符进行文件的读操作，类似c++的文件输入输出流
* 使用FileStorage::release()函数析构掉FileStorage对象，同时关闭文件

### 构造函数

此函数的构造函数有两个重载：

FileStorage::FileStorage();
FileStorage::FileStorage(const string& source, int flags, const string& encoding = string());

对于第一种，可以使用成员函数open来打开文件，例如:

FileStorage fs;
fs.open("abc.xml", FileStorage::WRITE);

对于第二种，可直接打开文件，示例:

FileStorage fs("abc.xml", FileStorage::WRITE);

### 输入和输出

可直接使用<<进行写操作，使用>>进行读操作，需要注意，对于vector结构的输入和输出，要在第一个元素前加上"["，在最后一个元素后加上"]"，
对于map结构的操作，对应的符号为"{"和"}"。

<br><br>
# 线性滤波

### 方框滤波

##### 函数原型

void boxFilter(InputArray src, OutputArray dst, int ddepth, Size ksize, Point anchor = Point(-1, -1), boolnormalize = true, int borderType = BORDER_DEFAULT);

##### 参数说明

|参数         |说明                                                   |
|-------------|------------------------------------------------------|
|src          |输入图像，该函数对通道独立处理，可以处理任意通道的图像，但是深度需要是CV_8U、CV_16U、CV_16S、CV_32F、CV_64F之一|
|dst          |输出图像，需要和源图片有一样的尺寸和类型                  |
|ddepth       |输出图像的深度，-1代表使用源图的深度                     |
|ksize        |内核的大小，一般用Size(w, h)来表示内核的大小，w为像素宽度，h为像素高度|
|anchor       |锚点（即被平滑的点），如果坐标为负值，表示取核的中心为锚点  |
|normalize    |表示内核是否被其区域归一化了                             |
|borderType   |推断图像外部像素的某边界模式，一般采取默认值               |

### 高斯滤波

##### 函数原型

void GaussianBlur(InputArray src, outputArray dst, Size ksize, double sigmaX, double sigmaY = 0, int borderType = BORDER_DEFAULT);

##### 参数说明

|参数         |说明                                                         |
|-------------|------------------------------------------------------------|
|src          |输入图像，深度需要是CV_8U、CV_16U、CV_16S、CV_32F、CV_64F之一  |
|dst          |输出图像，需要和源图有一样的尺寸和类型                          |
|ksize        |高斯内核大小，其中ksize.width和ksize.height可以不同，但是必须为正奇数或零，由sigma计算而来|
|sigmaX       |高斯函数在X方向的标准偏差                                      |
|sigmaY       |高斯函数在Y方向的标准偏差，若为0，则等于sigmaX，若sigmaX和sigmaY都为0，则由ksize.width和ksize.height计算而来|
|borderType   |推断图像外部像素的某边界模式，一般采取默认值                     |

<br><br>
# 非线性滤波

### 中值滤波

##### 函数原型

void medianBlur(InputArray src, OuputArray dst, int ksize);

##### 参数说明

|参数    |说明                                          |
|--------|---------------------------------------------|
|src     |输入图像，填1、3或4通道的Mat类型图像，当ksize为3或者5的时候，图像深度需为CV_8U、CV_16U、CV_32F之一，对于较大孔径尺寸图片，只能是CV_8U|
|dst     |输出图像，需要和src有一样的尺寸和类型           |
|ksize   |孔径的线性尺寸，必须是大于1的奇数               |

### 双边滤波

##### 函数原型

void bilateralFilter(InputArray src, OutputArray dst, int d, double sigmaColor, double sigmaSpace, int borderType=BORDER_DEFAULT);

##### 参数说明

|参数      |说明                                          |
|----------|---------------------------------------------|
|src       |输入图像，需要8位或浮点型单通道、三通道图像      |
|dst       |输出图像，需要和src有一样的尺寸和类型           |
|d         |过滤过程中每个像素邻域的直径，若为非正数，则会从sigmaSpace来计算得到|
|sigmaColor|颜色空间滤波器的sigma值，值越大，表明该像素邻域内有越宽广的颜色会被混合到一起，产生较大的半相等颜色区域|
|sigmaSpace|坐标空间中滤波器的sigma值，值越大，越远的像素会相互影响，从而使更大的区域中足够相似的颜色获取相同的颜色|
|borderType|推断图像外部像素的某种边界模式，默认值BORDER_DEFAULT|

<br><br>
# 膨胀与腐蚀

### 膨胀

##### 函数原型(腐蚀类似，erode())

void dilate(InputArray src, OutputArray dst, InputArray kernel, Point anchor = Point(-1, -1), int iterations = 1, int borderType = BORDER_CONSTANT, const Scalar& borderValue = morphologyDefaultBorderValue());

##### 参数说明

|参数      |说明                                                        |
|----------|-----------------------------------------------------------|
|src       |输入图像，任意通道数，但深度应为CV_8U、CV_16U、CV_16S、CV_32F、CV_64F之一|
|dst       |输出图像，需要和原图片有一样的尺寸和类型                       |
|kernel    |膨胀操作的核，当为NULL时，表示使用参考点位于中心的3*3的核       |
|anchor    |锚的位置，默认值(-1, -1)，表示锚位于中心                      |
|iterations|迭代使用erode()函数的次数，默认值为1                          |
|borderType|用于推断图像外部像素的某种边界模式，默认值BORDER_DEFAULT       |
|borderValue|当边界为常数时的边界值，一般不用管                           |

<br><br>
# 形态学滤波

### 核心函数

void morphologyEx(InputArray src, OutputArray dst, int op, InputArray kernel, Point tanchor = Point(-1, -1), int iterations = 1, int borderType = BORDER_CONsTANT, const Scalar& borderValue = morphologyDefaultBorderValue());

### 参数说明

|参数          |说明                                                         |
|--------------|------------------------------------------------------------|
|src           |输入图像，位深需要CV_8U、CV_16U、CV_16S、CV_32F、CV_64F之一    |
|dst           |输出图像，需要和源图有一样的尺寸和类型                          |
|op            |形态学运算的类型                                              |
|kernel        |形态学运算的内核，若为NULL，表示参考点位于中心的3*3核            |
|anchor        |锚的位置，默认值(-1, -1)，表示锚位于中心                       |
|iterations    |迭代使用函数的次数，默认值为1                                  |
|borderType    |推断图像外部像素的某种边界模式                                 |
|borderValue   |当边界为常数时的边界值，一般不去管它                            |

<br><br>
#漫水填充

### 函数原型

int floodFill(InputArray image, Point seedPoint, Scalar newVal, Rect* rect = 0, Scalar loDiff = Scalar(), Scalar upDiff = Scalar(), int flags = 4);

int floodFill(InputArray image, InputOutputArray mask, Point seedPoint, Scalar newVal, Rect* rect = 0, Scalar loDiff = Scalar(), Scalar upDiff = Scalar(), int flags = 4);

### 参数说明

|参数      |说明                                                                   |
|----------|----------------------------------------------------------------------|
|image     |输入/输出1或3通道图像，8位或浮点图像                                     |
|mask      |操作掩码，单通道8位长宽都比image大两个像素点的图像                        |
|seedPoint |漫水填充算法的起始点                                                    |
|newVal    |像素点被染色的值，即在重绘区域像素的新值                                  |
|rect      |默认0，设置floodFill函数将要重绘区域的最小边界矩形区域                    |
|loDiff    |当前观察像素值与其部件邻域像素值或待加入该部件的种子像素之间的亮度或颜色之负差的最大值|
|upDiff    |当前观察像素值与其部件邻域像素值或待加入该部件的种子像素之间的亮度或颜色之正差的最大值|
|flags     |操作标识符，包含三部分                                                   |

<br><br>
# resieze

### 函数原型

void resize(InputArray src, OutputArray dst, Size dsize, double fx = 0, double fy = 0, int interpolation = INTER_LINEAR);

### 参数说明

|参数       |说明                                                                     |
|-----------|------------------------------------------------------------------------|
|src        |输入图像，填Mat类型对象即可                                               |
|dst        |输出图像，当其非零时，有着dsize的尺寸，或者由src.size()计算出来             |
|dsize      |输出图像的大小，如果为零，则计算为 dsize = Size(round(fx * src.cols), round(fy * src.rows)),其中dsize，fx，fy不能为0|
|fx         |沿水平轴的缩放系数，默认值0，当为0时，计算为(double)dsize.width / src.cols|
|fy         |沿垂直轴的缩放系数，默认值0，当为0时，计算为(double)dsize.height/ src.rows|
|interpolation|指定插值方式，默认值为INTER_LINEAR，即线性插值                          |

<br><br>
# 边缘检测

### 边缘检测的一般步骤

* 滤波
* 增强
* 检测

### findContours

##### 函数原型

void findContours(InputOutputArray image, OuputArrayOfArrays contours, OutputArray hierarchy, int mode, int method, Point offset = Point());

##### 参数说明

|参数       |说明                                                              |
|-----------|-----------------------------------------------------------------|
|image      |源图像，二值图，可以用compare()、inrange()、threshold()、adaptivethreshold()、canny()函数由灰度图或者彩图创建，此函数会在提取图像轮廓的同时修改图像的内容|
|contours   |检测到的轮廓、运算后的结果存在这里，每个轮廓存储为一个点向量，即用Point类型vector表示|
|hierarchy  |可选输出向量，包含图像的拓扑信息，其作为轮廓数量的表示，包含了许多元素，如果没有对应项，对应的hierarchy[i]值设置为负数|
|mode       |轮廓的检索模式                                                    |
|method     |轮廓的近似办法                                                    |
|offset     |每个轮廓点的可选偏移量                                             |

### drawContours

##### 函数原型

void drawContours(InputOutputArray image, InputArrayOfArrays contours, int contourIdx, const Scalar& color, int thickness = 1, int lineType = 8, InputArray hierarchy = noArray(), int maxLevel = INT_MAX, Point lffset = Point());

##### 参数说明

|参数        |说明                                                              |
|------------|-----------------------------------------------------------------|
|image       |目标图像                                                          |
|contours    |所有的输入轮廓，每个轮廓存储为一个点向量，即point类型的vector         |
|contourIdx  |轮廓绘制的指示变量，如果为负值，则绘制所有轮廓                       |
|color       |轮廓的颜色                                                        |
|tickness    |轮廓线条的粗细度，默认值1，如果为负值，便会绘制在轮廓的内部           |
|lineType    |线条的类型，默认值8                                                |
|hierarchy   |可选的层次结构信息，默认值noArray()                                 |
|maxLevel    |用于绘制轮廓的最大等级，默认值INT_MAX                               |
|offset      |可选的轮廓偏移参数，用指定的offset = (dx, dy)偏移需要绘制的轮廓       |