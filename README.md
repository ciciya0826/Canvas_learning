### application1 放大镜

创建两个画布一个可见一个不可见
根据鼠标移动获取坐标，在可见画布中绘制圆形，将不可见画布作为 img 填充进来

### application2 刮刮乐

一直监听 mousedown,mousemove,mouseup
ctx.globalCompositeOperation = "destination-out";
mouseup 时 ctx.globalCompositeOperation="source-over"
