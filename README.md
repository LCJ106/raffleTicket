# raffleTicket
基于autojs6实现 刷广告脚本


bounds(205, 1296, 874, 1468)
centerX(539, 540).centerY(1382)
点击坐标: 599, 1452
正确x   750
width 670
x需要宽度的偏移1/3

bounds(205, 1366, 874, 1538)
centerX(539, 540).centerY(1452)
点击坐标: 762, 1452
正确y 1516
y需要偏移高度的0.37

右下角退出键：centerX(985, 986).centerY(2316, 2317)


匹歪的广告弹窗显示：
 com.android.systemui  package  com.miui.securitycenter  com.miui.home
12:45:25.284/D: android.widget.FrameLayout   activity
<!-- 退出广告时可以忽视，因为切回steampy的次数有限；超时返回线程需要优化，要么所有超时只返回一次，要么在一直超时一直返回的方案中增加判断 排除这几种package-->


todolist
下载减时长跳转后，应该减少超时返回的时间，因为没有触发下载











​            