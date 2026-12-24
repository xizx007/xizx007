# xizx007 · 嵌入式 Linux 与端侧视觉

我在做传感器采集、设备通信和视频处理。调试时，我习惯把现场问题留下来，写成可以反复运行的测试。

## [Embedded Edge Lab](https://github.com/xizx007/embedded-edge-lab)

[![EG800Z 倾斜告警实测记录](https://raw.githubusercontent.com/xizx007/embedded-edge-lab/main/tilt/trace.svg)](https://github.com/xizx007/embedded-edge-lab/tree/main/tilt)

一次 76.97 秒的倾斜监测中，142 帧里有 63 帧无法给出有效角度。图中青色为倾角，灰色短线表示无效读数，橙色为告警开启时段。设备转动时即使暂时读不到角度，已触发的告警也要保持。

| 我关注的问题 | 项目与实现 |
| --- | --- |
| 采样中断后，告警计时要不要继续？ | [EG800Z 倾斜监测与实测回放](https://github.com/xizx007/embedded-edge-lab/tree/main/tilt) · QuecPython / I²C / UART |
| 断网前已经入库的告警，重发会不会重复？ | [家居网关断线补传实验](https://github.com/xizx007/embedded-edge-lab/tree/main/gateway) · Qt / TCP / SQLite |
| 上一帧的识别结果迟到了，画面怎么处理？ | [视频帧与推理结果同步实验](https://github.com/xizx007/embedded-edge-lab/tree/main/vision) · C++17 / 多线程 / 有界队列 |

[运行全部主机测试](https://github.com/xizx007/embedded-edge-lab#在电脑上运行)
