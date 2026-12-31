# 素材

还原校园用的参考资料。网上的照片和卫星图版权归原作者，这里只放链接。

![校园示意图](./campus-map.png)

示意图对照 2018 年航拍和卫星图手绘，位置和尺寸是目测的近似值。"北楼""南楼""扇形楼""圆顶楼"是按位置和外形起的临时叫法。

## 俯视和航拍

- [2018 年航拍](https://www.sohu.com/a/216458675_680916)：从北往南拍，每栋楼都能看清
- [卫星图](https://services.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/export?bbox=120.1878,30.8512,120.1962,30.8584&bboxSR=4326&imageSR=3857&size=1200,1190&format=jpg&f=image)（Esri World Imagery）
- [谷歌卫星图](https://www.google.com/maps/@30.8547,120.1918,650m/data=!3m1!1e3)
- [必应卫星图](https://www.bing.com/maps?cp=30.8549~120.1906&lvl=18.7&style=a)：能放得最大，看楼顶细节用这个
- [历年卫星图](https://livingatlas.arcgis.com/wayback/#mapCenter=120.1918,30.8547,17)（Esri Wayback）：选 2017-02-27 版，树还小，校内的路都看得清
- [OpenStreetMap](https://www.openstreetmap.org/way/464673763)：只有校园边界，没有楼的轮廓

## 照片

校舍早期是白色，后来改成红褐色，存档还原的是红褐色时期。

- [湖边俯瞰，能看到善问楼](https://baijiahao.baidu.com/s?id=1829056958650287047)
- [宿舍、操场、湖边](https://baijiahao.baidu.com/s?id=1836761340374846716)：湖边那张左右镜像了，不能照着建
- [拱门雕塑](https://baijiahao.baidu.com/s?id=1831147132841583254)
- [大门](http://zsb.zust.edu.cn/wzxq/zs2F897F8A14E94F45BA8E6C185AF7C3A8)
- [操场](https://www.zhihu.com/question/39378189)
- [白色时期：圆顶楼和花架](https://baike.so.com/gallery/list?ghid=first&pic_idx=1&eid=24495582&sid=25346322)
- [白色时期：教学楼](https://www.nipic.com/show/6972070.html)、[楼梯](https://www.nipic.com/show/6972071.html)、[大门](https://www.nipic.com/show/6972069.html)

## 学校资料

占地 220 亩，建筑面积约 6.5 万平方米，2005 年启用。有教学楼 3 幢、科技楼 2 幢、图书馆、餐饮中心、学生公寓 5 幢、2600 平方米艺体馆、400 米田径场、12 个篮球场和 4 个排球场。来源：[百度百科](https://baike.baidu.com/item/%E5%90%B4%E5%85%B4%E9%AB%98%E7%BA%A7%E4%B8%AD%E5%AD%A6/3591186)

## 存档布局检查

![布局检查](./layout-check.png)

真实校园整体顺时针偏约 3 度，转正后所有楼都横平竖直，存档的朝向没有问题。比例不统一（格数 ÷ 实际米数，约）：

| 部分 | 比例 |
| --- | --- |
| 操场、球场、艺体馆、环路走向 | 1.0 |
| 宿舍 1 | 长 1.3，宽 1.15 |
| 圆顶楼 | 长 1.2，宽 1.55 |
| 圆顶楼的帆形屋顶 | 长 1.7，宽 1.1 |
| 教学楼 1、2 和间距 | 1.5 |
| 主路宽度 | 1.9 |

## 还没建的楼

| 楼 | 实际尺寸（约） | 建议位置（x，z） |
| --- | --- | --- |
| 教学楼（3） | 60 × 14 米 | -601..-542，-1081..-1067 |
| 北楼 | 78 × 16 米 | -557..-479，-1100..-1084 |
| 南楼 | 62 × 14 米 | -543..-481，-1068..-1054 |
| 宿舍 2 到 5 | 每栋 77 × 15 米 | -793..-694，从 -832 起每隔 53 格一栋 |
| 扇形楼 | 70 × 60 米 | -678..-591，-726..-650 |

还缺的路：湖边步道、宿舍东侧通往湖边的斜路、宿舍南边的路、扇形楼外圈小路、东门广场。湖的南半段也没做完。
