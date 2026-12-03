# watermark-core

PDF 去水印 / 加水印 / PLT 去字（C++，依赖 QPDF）。原 core/wm/，代码未改。
prototype/ 是早期 Python 原型；tests/data_wm 是回归样例。

独立构建：`cmake -B build && cmake --build build && ctest --test-dir build`
