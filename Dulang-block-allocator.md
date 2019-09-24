How this works:
`void * ptr` stores the actual data, it is heap-allocated (usually with `mmap`)
when object is deallocated, `refcnt` of block referred to deallocated object is decremented.
So when it reaches 0, memory is given back to system.
Brief illustration:![](http://dulang.dev/static/dulang_block_allocator.png)
