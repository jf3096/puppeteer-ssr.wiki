**场景:** 当预渲染一个无限跳转的页面时, 由于永远没有 onload, 页面将被阻塞并最终超时, 此时 headless 的浏览器 tab 由于不关闭依旧死循环跳转中, 这时有潜在可能导致 tab 或 chrome 崩溃

**测试脚本:**
```javascript
<script>
    const search = window.location.search.slice(1);
    window.location.search = '?' + (search + search);
</script>
```

**解决:** 在超时时, 目前将通过 `page['_client'].send('Page.stopLoading')` 将页面停止 loading 以终止无限跳转循环