分析: 考虑到每一次打开一个 tab 时都会有资源开销和时间开销, 故测试一下多种不同策略, 分析最终页面加载时间的差异, 并得出一个最优或相对最优解
测试工具: Adobe Benchmark (AB 压测)
场景: 整个场景建立在已经建立了 browser 和 tab 的对象池实现下, tab 的开启时预热的, 即一个预渲染 ssr 发起前, tab 已经打开了. 而页面加载完成后, tab 将被回收到对象池中, 此时回收过程彩球不同的策略. (以下数据真实可靠, 仅将 hostname 改为 test.com 防止所测网站被滥用测试)

#### 策略1: 回收过程中, 不关闭 tab, 一直复用 tab

命令: `ab -c1 -n20 http://localhost:9999/render?url=http://test.com/mobile/index.html` <br />
策略目的: 不关闭 tab, 那么无需预热且理应能够复用 tab 自身内部初始化好的对象, 缓存等.
潜在风险: 如果 tab 存在内存泄漏, gg. 目前 tab 历史栈不清理, 会爆栈. 

```bash
Percentage of the requests served within a certain time (ms)
  50%    317
  66%    319
  75%    323
  80%    334
  90%    402
  95%    402
  98%    402
  99%    402
 100%    402 (longest request)

Percentage of the requests served within a certain time (ms)
  50%    313
  66%    314
  75%    319
  80%    319
  90%    321
  95%    321
  98%    321
  99%    321
 100%    321 (longest request)
```

#### 策略2: 先销毁/关闭 tab, 重新打开 tab, 然后再进行对象池回收
命令: `ab -c1 -n20 http://localhost:9999/render?url=http://test.com/mobile/index.html` <br />
策略目的: 清理缓存, 开一个新的 tab 理应能够一定程度上避免潜在 chromium 在 tab 中出现的内存泄漏等问题.

```bash
Percentage of the requests served within a certain time (ms)
  50%    526
  66%    567
  75%    585
  80%    601
  90%    662
  95%    684
  98%    684
  99%    684
 100%    684 (longest request)

Percentage of the requests served within a certain time (ms)
  50%    491
  66%    502
  75%    520
  80%    523
  90%    542
  95%    561
  98%    561
  99%    561
 100%    561 (longest request)
```

#### 策略3A: 首次打开的 tab 进行压测
命令: `ab -c1 -n20 http://localhost:9999/render?url=http://test.com/mobile/index.html` <br />
条件: 首次打开的 tabs, 这些 tabs 没有进行任何预热 <br />
结论: 没有预热的 tabs 加载页面时间有时长有时短 <br />
测试方式: 重启 ssr 服务, 首次测试 <br />
```bash
Percentage of the requests served within a certain time (ms)
  50%    553
  66%    561
  75%    563
  80%    567
  90%    617
  95%   1091
  98%   1091
  99%   1091
 100%   1091 (longest request)

Percentage of the requests served within a certain time (ms)
  50%    477
  66%    478
  75%    482
  80%    482
  90%    493
  95%    603
  98%    603
  99%    603
 100%    603 (longest request)
```

#### 策略3: 先销毁/关闭 tab, 重新打开 tab, 打开一个空页面, 然后再进行对象池回收
命令: `ab -c1 -n20 http://localhost:9999/render?url=http://test.com/mobile/index.html` <br />
策略目的: 与策略2类似, 多了 "打开一个空页面", 这一步期望浏览器可以提前预热 tab 内部变量, 期望能够达到策略1的请求时间

```bash
Percentage of the requests served within a certain time (ms)
  50%    550
  66%    554
  75%    559
  80%    560
  90%    560
  95%    581
  98%    581
  99%    581
 100%    581 (longest request)

Percentage of the requests served within a certain time (ms)
  50%    554
  66%    569
  75%    575
  80%    585
  90%    635
  95%    647
  98%    647
  99%    647
 100%    647 (longest request)
```

#### 策略4: 先销毁/关闭 tab, 重新打开 tab, 打开一个其他内容丰富的页面 (http://test.com/), 然后再进行对象池回收
命令: `ab -c1 -n20 http://localhost:9999/render?url=http://test.com/mobile/index.html` <br />
策略目的: 与策略2类似, 多了 "打开一个 http://test.com/", 这一步期望浏览器可以提前预热 tab 内部变量, 期望能够达到策略1的请求时间
```bash
Percentage of the requests served within a certain time (ms)
  50%    543
  66%    548
  75%    550
  80%    552
  90%    554
  95%    590
  98%    590
  99%    590
 100%    590 (longest request)

Percentage of the requests served within a certain time (ms)
  50%    556
  66%    563
  75%    570
  80%    572
  90%    590
  95%   1039
  98%   1039
  99%   1039
 100%   1039 (longest request)
```