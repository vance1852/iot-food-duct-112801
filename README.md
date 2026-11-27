# 同楼餐饮开户的排烟组合试验与开业许可

fixtures/site.json 保存场地、设备和业务约定。fixtures/shift.ndjson 为合成班次记录，所有人、设备及凭据编号用于室内联调。

## 现场记录

店内烟罩的档位及共用风机实际读回代表两类设备状态。风量单位是 L/s，压差为相对室内的 Pa，示踪为演练读值，无真烟或控制协议。tracer 的 detected=false 与观测值小于有效下限且质控失败不同。所有试验端使用同一站时钟，interval 为左闭右开区间。
combination 表明登记的一组实际运行档，许可可分别约定单店上限和不兼容的邻店档。connection_change 更换实际支路，未更换的其它店还能核对旧观测。test_request 中的 states 是希望同时验证的组合。

## 本地回放

使用 Python 3.11 或更新版本，程序仅依赖标准库。在仓库根目录运行 `python3 -m unittest -v` 可检查数据与回放连接。运行 `python3 device_feed.py inspect` 查看设备消息数。`python3 device_feed.py serve` 在本机 9060 端口开启 HTTP 服务。可通过 --port、--trace 和 --outbox 调整监听端口、输入记录和发件文件。

设备信封每行包含 cursor、device、event 和 payload。cursor 从 1 开始，表示消息到达顺序；设备自身的时刻、序列和身份保留在 payload。可能晚到的现场消息按样本中的到达顺序回放。

GET /events 的 after 参数是最后读到的 cursor，缺省为 0，limit 在 1 到 250 之间。返回 events 以及可供下次读取的 after。POST /outbox 接收包含 device 和 payload 的 JSON 对象，返回 HTTP 202 表示发件已记入本地文件。实际设备的接收、读回和动作由各设备输入提供。

## 补充现场字段

试验区间和营业 term 都按站时钟计。season_demands 给出各店拟营业时间、档位和能否移时。declined_change 表示原经营方拒绝改变已经许可的时段。
