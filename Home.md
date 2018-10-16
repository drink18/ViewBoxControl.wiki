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


