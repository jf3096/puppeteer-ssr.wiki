分析: 考虑到每一次打开一个 tab 时都会有资源开销和时间开销, 故测试一下多种不同策略, 分析最终页面加载时间的差异, 并得出一个最优或相对最优解
测试工具: Adobe Benchmark (AB 压测)
场景: 整个场景建立在已经建立了 browser 和 tab 的对象池实现下, tab 的开启时预热的, 即一个预渲染 ssr 发起前, tab 已经打开了. 而页面加载完成后, tab 将被回收到对象池中, 此时回收过程彩球不同的策略. (以下数据真实可靠, 仅将 hostname 改为 test.com 防止所测网站被滥用测试)

#### 策略1: 回收过程中, 不关闭 tab, 一直复用 tab

命令: `ab -c1 -n20 http://localhost:9999/render?url=http://test.com/mobile/index.html`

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

命令: `ab -c1 -n20 http://localhost:9999/render?url=http://test.com/mobile/index.html`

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

