几个简单用例：

* Create a shape:

```csharp
Line l = new Line(new PointF(0, 0), new Point(10, 10);
vbxImage.AddShape(l);
```

* 创建一个Line并在起点和终点加入标注
```csharp
Line l = new Line(new PointF(0, 0), new Point(10, 10);
line.P0Annotation = "P000000";
line.P1Annotation = "P111111";
vbxImage.AddShape(line);
```

* 创建一个标注文本块
```csharp
TextBlock tb = new TextBlock(new PointF(100, 130), "文本块");
tb.TextColor = Color.Orange;
tb.TextSize = 16;
vbxImage.AddShape(tb);
```


