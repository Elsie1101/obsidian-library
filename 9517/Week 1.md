单选题+简答题main+简单计算====>期末背书大会


**Computer science perspective**

Computer vision is the interdisciplinary（跨学科） field that develops theories and methods to allow computers extract（提取） relevant information from digital images or videos

**Computer engineering perspective**

Computer vision is the interdisciplinary field that develops algorithms and tools to automate perceptual（知觉的） tasks normally performed by the human visual system.

**Computer vision**

automates and integrates many information processing and representation approaches useful for visual perception

**Can computers match (or beat) humans?**

Yes and No

• Humans are still better at “hard” tasks

Ambiguous(模糊的) data, leveraging(利用) prior knowledge, continual learning, working across applications(跨app工作)

• Computers can be better at “easy” tasks

High-quality data, using mathematical models, consistent training set(一致的训练集), single well-defined application(单一定义明确的应用程序)

**Goals and challenges of computer vision**

• Extract useful information from images, both metric and semantic度量和语义

• Data ambiguity模糊性, heterogeneity异质性, and complexity are a big challenge

• Significant progress in recent years due to various improvements:

– Processing power – Storage capacity – Memory capacity – Data availability

• Careful design of every step in the computer vision workflow:

images > measurements > representation > algorithms for learning and inference

**Computer vision tasks**

• Obtain simple inferences from individual pixel values 从单个像素值获得简单推论

• Group pixels to separate object regions or infer shape information对像素进行分组以分离物体区域或推断形状信息

• Recognise objects using geometric or statistical pixel information

• Combine information from multiple images into a coherent whole

Requires understanding of the physics of imaging and the use of mathematical and statistical models for information extraction

**Low-level computer vision**

This concerns mostly image processing (image in > image out)

• Sensing: image capture and digitization

• Preprocessing: suppress noise and enhance object features

• Segmentation: separate objects from background and partition them

• Description: compute feature maps which differentiate objects

• Labeling: assign labels to image segments (regions of interest)

**High-level computer vision**

This concerns deeper image analysis (image in > knowledge out)

• Detection: detect, localize, count objects of interest

• Recognition: identify object types based on low-level information

• Classification: assign unique labels to recognized objects

• Interpretation: assign meaning to groups of recognized objects

• Scene analysis: complete understanding of the captured scene

**Student learning outcomes**

After completing this course, you will be able to:

• Explain basic scientific and engineering approaches to computer vision

• Implement and test computer vision algorithms using existing software

• Build larger computer vision applications by integrating software modules

• Interpret and comment on articles in the computer vision literature

**Image Formation**

Image formation occurs when a sensor registers radiation that has interacted with physical objects当传感器记录与物理对象相互作用的辐射时，就会形成图像

Mapping world coordinates (3D) to image coordinates (2D)  3d映射到2d

• Pinhole camera model针孔相机（aperture光圈）

• Projective geometry射影几何

• Projection matrix投影矩阵

第一种方法：直接投影 得不到有效图像

第二种：小孔成像（小孔或光圈）

第三种：lens棱镜

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image002.jpg)

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image004.jpg)

长度和面积不保留， 角度也不会保留

直线还是直线Straight lines are still straight

vanishing point

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image006.jpg)

Projection mathematics

From world coordinates to image coordinates真实世界坐标到图像坐标

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image008.jpg)

Perspective projection透视投影![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image010.jpg)

Affine projection 仿射投影

适用于scene depth is small relative to average distance from camera(场景深度变化相对于相机与场景的平均距离较小)

场景深度小：场景中各个物体到相机的距离变化不大(深度变化小意味着场景中的物体距离相机的距离差异不大)

相机的平均距离：相机与场景中物体的平均距离。

magnification放大

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image012.jpg)

Beyond pinholes: radial distortions

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image014.jpg)

RGB images (Red, Green,Blue)  三通道

每个通道的值范围通常是0到255（在8位色彩深度中），因此每个像素可以有256×256×256=16,777,216 种颜色组合。

像素矩阵：

RGB图像在计算机中表示为一个三维矩阵。对于一幅宽度为W、高度为H的图像，其大小为H×W×3。

每个像素包含三个值，分别对应红色、绿色和蓝色通道的强度。

优点和局限

优点：直观(与人类视觉系统相对应); 广泛支持(几乎所有图像处理库和显示设备都支持RGB格式)

局限：非均匀颜色感知（RGB颜色空间不是均匀的颜色空间，不适合某些颜色计算和处理任务）；不易分离亮度和色度（在某些图像处理应用中，需要单独处理亮度和色度信息，而RGB颜色空间对此不够理想）

HSV images（Hue, Saturation, Value）

Hue（色相）：表示颜色的类型（例如红色、蓝色、绿色）。色相以角度表示，范围为0到360度。在OpenCV中，色相值通常标准化到0到179之间（因为OpenCV的H通道是8位的，最大值为180）。

Saturation（饱和度）：表示颜色的纯度或强度。饱和度越高，颜色越鲜艳；饱和度越低，颜色越灰暗。饱和度的范围是0到100%。在OpenCV中，饱和度值范围是0到255。

Value（明度/亮度）：表示颜色的亮度，取值范围是0到100%。明度越高，颜色越亮；明度越低，颜色越暗。在OpenCV中，明度值范围是0到255。

HSV 颜色空间的应用

颜色分割：通过在HSV颜色空间中定义颜色范围，可以有效地分割特定颜色的区域。例如，分割出图像中的绿色区域。

图像增强：调整图像的饱和度和亮度可以增强图像的视觉效果。例如，提高饱和度可以使图像看起来更加鲜艳。

目标检测：在复杂背景下，通过色相和饱和度信息，可以更准确地检测特定颜色的目标。例如，在机器人视觉中检测红色物体。

Colour spaces: YCbCr

Colour spaces: L*a*b*

Digital image formation 数字图像形成

采集离散的坐标x和y Sampling discretises the coordinates 𝑥 and y

采样间隔The ∆𝑥 and ∆𝑦 are called the sampling intervals

Each channel is a digital image with the same number of rows and columns每个通道都是一个具有相同行数和列数的数字图像

Spatial resolution空间分辨率number of pixels per unit of length

Quantisation量化

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image016.jpg)  
量化将图像强度或振幅值 𝑓𝑓(𝑥𝑥, 𝑦𝑦) 数字化

– 称为强度或灰度量化

– 根据应用选择灰度分辨率，例如，16、32、64、....、128、256 级

 应足够高，以便人类感知阴影细节

 后者需要大约 100 个级别才能获得逼真的图像

 不应高于必要水平，以避免浪费存储空间

**Image Processing Basics**

• Image processing = image in > image out 图像输入 > 图像输出

• Aims to suppress distortions and enhance relevant information抑制失真增强相关信息

• Used to prepare images for further analysis and interpretation

• Image analysis = image in > features out 图像输入 > 特征输出

• Computer vision = image in > interpretation out图像输入 > 解释输出

Types of image processing

• Two main types of image processing operations:

– Spatial domain operations (in image space) 空间域操作

– Transform domain operations (mainly in Fourier space) 变换域操作（傅里叶空间中）

• Two main types of spatial domain operations:

– Point operations (intensity transformations on individual pixels) 单个像素的强度变换

– Neighbourhood(领域) operations (spatial filtering on groups of pixels) 像素组的空间过滤

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image018.jpg)

对比度拉伸、阈值、反演、对数/幂变换

直方图规范、均衡、匹配

**Spatial domain operations****空间域操作**

General form of spatial domain operations

𝑔( 𝑥, 𝑦) = 𝑇 [𝑓 (𝑥, 𝑦)]

where 𝑓 (𝑥, 𝑦) is the input image; 𝑔 𝑔( 𝑥, 𝑦) is the processed image ;𝑇 [·] is the operator applied at (𝑥, 𝑦)

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image020.jpg)

**Contrast stretching** 对比度拉伸

• Produces images of higher contrast

• Puts values below 𝐿 in the input to the minimum (black) in the output

• Puts values above 𝐻𝐻 in the input to the maximum (white) in the output

• Linearly scales values between 𝐿 and 𝐻 (inclusive) in the input to between the minimum (black) and the maximum (white) in the output

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image022.jpg)

Intensity thresholding强度阈值

• Limiting case of contrast stretching 对比度拉伸的极限情况

• Produces binary images of gray-scale images 灰度图像的二进制图像

• Puts values below the threshold to black in the output

• Puts values equal/above the threshold to white in the output

• Popular method for image segmentation (discussed later)

• Useful only if object and background intensities are very different 仅在对象和背景强度差异很大时才有用

• Result depends strongly on the threshold level (user parameter)

**Automatic intensity thresholding**

• Otsu’s method for computing the threshold automatically

Exhaustively searches for the threshold **minimising the intra-class variance**

𝜎𝑊2 = 𝑝0𝜎02 + 𝑝1𝜎12

Equivalent to **maximising the inter-class variance** (much faster to compute)

𝜎𝐵2 = 𝑝0𝑝1 (𝜇0 − 𝜇1)2

Here, 𝑝0 is the fraction部分 of pixels below the threshold (class 0), 𝑝1 is the fraction of pixels equal to or above the threshold (class 1), 𝜇0 and 𝜇1 are the mean intensities of pixels in class 0 and class 1, 𝜎02 and 𝜎12 are the intensity variances, and 𝑝0 + 𝑝1 = 1 and 𝜎02 + 𝜎12 = 𝜎2

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image024.jpg)

IsoData method for computing the threshold automatically

1. Select an arbitrary initial threshold 𝑡

2. Compute 𝜇0 and 𝜇1 with respect to the threshold

3. Update the threshold to the mean of the means: 𝑡 = (𝜇0 + 𝜇1) /2

4. If the threshold changed in Step 3, go to Step 2

Upon convergence, the threshold is midway between the two class means                                                                                                                

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image026.jpg)

Multilevel thresholding

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image028.jpg)

Intensity inversion

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image030.jpg)

Log transformation

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image032.jpg)

Power transformation

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image034.jpg)

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image036.jpg)

Piecewise linear transformations

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image038.jpg)

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image040.jpg)

Gray-level slicing

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image042.jpg)

Bit-plane slicing

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image044.jpg)

Histogram of pixel values

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image046.jpg)

Histogram based thresholding

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image048.jpg)

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image050.jpg)

Histogram processing 两种方式

• Histogram equalization

Aim: To get an image with equally distributed intensity levels over the full intensity range

Enhances contrast for intensity values near histogram maxima and decreases contrast near histogram minima

![](file:///C:/Users/lenovo/AppData/Local/Temp/msohtmlclip1/01/clip_image052.jpg)

具体计算方法在week1 [Image Processing Basics](https://webcms3.cse.unsw.edu.au/COMP9517/24T2/resources/100706)  P34-36

• Histogram specification (also called histogram matching)

Aim: To get an image with a specified intensity distribution, determined by the shape of the histogram由直方图的形状决定

具体计算方法在week1 [Image Processing Basics](https://webcms3.cse.unsw.edu.au/COMP9517/24T2/resources/100706)  P38-40

Arithmetic and logical operations算术和逻辑运算

加减乘除或且非

Averaging是重点seems
