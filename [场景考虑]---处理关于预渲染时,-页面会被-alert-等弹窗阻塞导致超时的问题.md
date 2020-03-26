**场景:** 当预渲染一个页面时, 如果该页面如一进入就存在一个 alert, 这时 prerender.io 将被阻塞并最终超时.

**解决:** 当前 puppeteer-ssr 提供一个参数 **handleDialog**, 默认值为 true, 用于处理上述场景. 当 true 时将对 alert, beforeunload, confirm 3类弹窗以 "接受" 的操作, 对于 prompt 弹窗以 dismiss 的方式处理.