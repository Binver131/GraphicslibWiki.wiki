## 当前已实现的绘制线型功能与接口：
* 支持实线与虚线的绘制
* 支持3种线宽，通过GraphicsAttribute.i_lineWidth控制
* 支持7种线型，通过GraphicsAttribute.i_lineStipple控制
* 支持colorTable中的所有颜色，通过GraphicsAttribute.i_lineColor控制
* 支持笛卡尔坐标和极坐标两种坐标格式，通过GLine.e_pointFormat控制
* 支持同时输入多个顶点，通过GLine.i_numOfVertex控制
* 支持实线的光滑模式，通过GLine.b_PolygonSmooth控制

### 未实现及可优化功能：
* 线的光晕模式，包含光晕颜色属性
* 虚线的抗锯齿模式
* 实现与虚线的透明度属性