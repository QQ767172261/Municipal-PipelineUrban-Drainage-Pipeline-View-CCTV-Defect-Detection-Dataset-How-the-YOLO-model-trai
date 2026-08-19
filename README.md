市政管道-城市排水管道内窥（CCTV）缺陷检测检测数据集，53486张（存在增强），yolo，voc，coco三种标注方式![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ca6dd72d40e148eba1023613d875ca00.png)

图像尺寸:320*320
类别数量:6类
训练集图像数量:48138; 验证集图像数量:3210； 测试集图像数量:2138
类别名称: 每一类图像数 ，每一类标注数
Deformation-管道变形：11410,13498
Obstacle-管内障碍物：13862,15667
Rupture-管道破裂：10930,14214
Disconnect-脱节/接口断开：6831,6895
Misalignment-错口/接口错位：7318,7508
Deposition-管内沉积/淤泥堆积：11632,11647
image num: 53486

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/a96f0208390a43aa8ada9f295d49cd12.png)

# 一、数据集信息表![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/5cec4040654142dab6807ec5c4c736f4.png)

|项目|详情|
| ---- | ---- |
|数据集名称|市政排水管道CCTV内窥缺陷检测数据集|
|图像总量|53486张（包含数据增强样本）|
|图像分辨率|320×320|
|标注格式|YOLO、VOC、COCO 三种格式|
|类别总数|6类|
|训练集|48138张|
|验证集|3210张|
|测试集|2138张|

## 类别分布明细![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2c3fcc4777dd45f48295ce7cb1e2f8dd.png)

|类别英文名称|中文释义|包含该类图像数量|标注框总数|
| ---- | ---- | ---- | ---- |
|Deformation|管道变形|11410|13498|
|Obstacle|管内障碍物|13862|15667|
|Rupture|管道破裂|10930|14214|
|Disconnect|脱节/接口断开|6831|6895|
|Misalignment|错口/接口错位|7318|7508|
|Deposition|管内沉积/淤泥堆积|11632|11647|

# 二、标签
0: Deformation
1: Obstacle
2: Rupture
3: Disconnect
4: Misalignment
5: Deposition

# 三、关键词
市政管道缺陷检测，排水管道CCTV内窥，管道变形，管道破裂，管道错口，管道脱节，管内淤泥沉积，管内障碍物，YOLO目标检测，城市管网运维，地下管道病害识别



# 五、简易YOLO训练yaml配置
```yaml
path: ./cctv_pipe_dataset
train: images/train
val: images/val
test: images/test

names:
  0: Deformation
  1: Obstacle
  2: Rupture
  3: Disconnect
  4: Misalignment
  5: Deposition
```

## 简易训练脚本
```python
from ultralytics import YOLO

if __name__ == "__main__":
    model = YOLO("yolo11n.pt")
    model.train(
        data="cctv_pipe.yaml",
        epochs=60,
        imgsz=320,
        batch=16,
        device=0
    )
```
