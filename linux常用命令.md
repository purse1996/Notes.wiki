1. 查看当前目录下每个文件大小
```
$ du -h --max-depth=1 ./
```
2. 按时间排序
```
$ ls -lt
$ ls -ltr
```
3. 统计当前目录下文件个数
```
$ ls -l | grep '^-' | wc -l
```
统计当前目录下文件夹个数
```
$ ls -l | grep '^d' | wc -l
```
4. 批量kill进程
```
$ ps aux|grep server|grep -v grep | awk '{print $2}'|xargs kill -9
```