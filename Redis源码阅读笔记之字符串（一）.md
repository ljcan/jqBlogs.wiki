## SDS和C语言字符串的比较

### 时间复杂度的比较

C语言获取字符串长度的时间复杂度为O(N)，SDS获取字符串长度的时间复杂度为O(1)。

### 防止缓冲区溢出

C语言在字符串拼接的时候有可能会缓冲区溢出，而SDS API会在拼接字符串时先检查是否有可用空间，如果没有会进行分配然后拼接，因此防止了缓冲区溢出。

`
`/*`
 `* 对 sds 中 buf 的长度进行扩展，确保在函数执行之后，`
 `* buf 至少会有 addlen + 1 长度的空余空间`
 `* （额外的 1 字节是为 \0 准备的）`
 `*`
 `* 返回值`
 `*  sds ：扩展成功返回扩展后的 sds`
 `*        扩展失败返回 NULL`
 `*`
 `* 复杂度`
 `*  T = O(N)`
 `*/`
`sds sdsMakeRoomFor(sds s, size_t addlen) {`

    `struct sdshdr *sh, *newsh;`

    `// 获取 s 目前的空余空间长度`
    `size_t free = sdsavail(s);`

    `size_t len, newlen;`

    `// s 目前的空余空间已经足够，无须再进行扩展，直接返回`
    `if (free >= addlen) return s;`

    `// 获取 s 目前已占用空间的长度`
    `len = sdslen(s);`
    `sh = (void*) (s-(sizeof(struct sdshdr)));`

    `// s 最少需要的长度`
    `newlen = (len+addlen);`

    `// 根据新长度，为 s 分配新空间所需的大小`
    `if (newlen < SDS_MAX_PREALLOC)`
        `// 如果新长度小于 SDS_MAX_PREALLOC `
        `// 那么为它分配两倍于所需长度的空间`
        `newlen *= 2;`
    `else`
        `// 否则，分配长度为目前长度加上 SDS_MAX_PREALLOC`
        `newlen += SDS_MAX_PREALLOC;`
    `// T = O(N)`
    `newsh = zrealloc(sh, sizeof(struct sdshdr)+newlen+1);`

    `// 内存不足，分配失败，返回`
    `if (newsh == NULL) return NULL;`

    `// 更新 sds 的空余长度`
    `newsh->free = newlen - len;`

    `// 返回 sds`
    `return newsh->buf;`
`}`
`

`
`/*`
 `* 将长度为 len 的字符串 t 追加到 sds 的字符串末尾`
 `*`
 `* 返回值`
 `*  sds ：追加成功返回新 sds ，失败返回 NULL`
 `*`
 `* 复杂度`
 `*  T = O(N)`
 `*/`
`/* Append the specified binary-safe string pointed by 't' of 'len' bytes to the`
 `* end of the specified sds string 's'.`
 `*`
 `* After the call, the passed sds string is no longer valid and all the`
 `* references must be substituted with the new pointer returned by the call. */`
`sds sdscatlen(sds s, const void *t, size_t len) {`
    
    `struct sdshdr *sh;`
    
    `// 原有字符串长度`
    `size_t curlen = sdslen(s);`

    `// 扩展 sds 空间`
    `// T = O(N)`
    `s = sdsMakeRoomFor(s,len);`

    `// 内存不足？直接返回`
    `if (s == NULL) return NULL;`

    `// 复制 t 中的内容到字符串后部`
    `// T = O(N)`
    `sh = (void*) (s-(sizeof(struct sdshdr)));`
    `memcpy(s+curlen, t, len);`

    `// 更新属性`
    `sh->len = curlen+len;`
    `sh->free = sh->free-len;`

    `// 添加新结尾符号`
    `s[curlen+len] = '\0';`

    `// 返回新 sds`
    `return s;`
`}`
`