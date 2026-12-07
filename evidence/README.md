# 2026-12-07 真机取证记录（xsys 基线同步）

设备：iQOO Neo9（PD2338），Android 17 / API 37 / arm64 / 4 KB 页；PDVM00（OPPO A32），Android 11 / API 30 / arm64。
包：本分支 `ab6a476e` + 本次改动，Debug 1.76，签名 1cd3db28（与正式包不同，测试后已还原正式 1.76）。

- `iqoo-engine3.png`：引擎页 System4 引擎列表显示 `xsystem4-89d4269a`（已集成）。
- `rance1-run1.png`：兰斯01 汉化版启动进入免责声明页（中文渲染正常）。
- `rance1-run2.png`：兰斯01 进入标题页（图像正常；菜单文字未设 GBK 编码故乱码）。
- `rance7-run2.png`：战国兰斯中文版到开场，报 `movie\戦国ランス.alm 読み込みに失敗`（SJIS 文件名经 ADB 传输后乱码，属环境问题）。

夹具与 A/B（logcat 摘要）：

- 新库 `f5d21ba0…`：`libsys4 : All tests passed`，断言合计 262（33+46+85+15+43+2+38），退出时 `FORTIFY: pthread_mutex_lock called on a destroyed mutex` → SIGABRT。
- 旧库 `15eff2d5…`（HEAD 回替后重打包）：同样 262 断言通过，退出时同样 `pthread_mutex_lock on destroyed mutex` → SIGABRT（既有问题）。
- xsys35 夹具：新库（`88f268e8…`）框架层 abort、旧库（`63072b36…`）SIGSEGV，均在 `SDL_main` 后 0.4–0.6 s 退出且无断言输出（两版一致，夹具/设备层面的既有问题）。
