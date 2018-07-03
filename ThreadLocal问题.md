每一个Thread线程都有属于自己的ThreadLocalMap,里面有一个弱引用的Entry(ThreadLocal,Object),如下：
```
Entry(ThreadLocal k, Object v) {
                super(k);
                value = v;
    }
```