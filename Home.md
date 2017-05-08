## 使用场景

* 类似微信, QQ的群组头像
* 对头像的自定义矩形, 圆角矩形, 圆形, 描边等
* 支持`url`集合设置, 可以自动下载显示

## 整体流程

![](https://github.com/suzeyu1992/SImageView/blob/master/imgs/project_seq.png)

## UML类图

![](https://github.com/suzeyu1992/SImageView/blob/master/imgs/project_uml.png)


## 有何特点

1. 首先通过**策略模式**将多张图片的排列规则, 和图片的装饰裁剪效果通过两个接口隔离出去. 可以让使用者动态设置不同的展示策略或者传入自定义策略.
    * `QQLayoutManager`qq的环形群头像
    * `WeChatLayoutManager`微信的九宫格头像 
2. 加入**二级缓存机制**, 对操作的图片进行**内存**和**磁盘**缓存. 并对最近使用的图片时所采取的大小进行缓存. 在获取的时候优先获取对应大小图片. 失败再获取内存原尺寸图片. 再失败就获取磁盘原尺寸图片. 再失败就网络加载. 
3. `IDrawingStrategy`的实现类实现了许多常用的图形展示. 供类库调用. 外部只需要设置对应参数即可. 也可以自定义比如心形的装饰规则.
