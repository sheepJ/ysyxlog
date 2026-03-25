## ysyx的tracer-ysyx分支破损
tracer-ysyx无法记录，也无法查看
执行git log tracer-ysyx 报错
``` bash
error: object file .git/objects/ef/73a1dbfa402740651330439cff7cd34d375fc9 is empty
error: object file .git/objects/ef/73a1dbfa402740651330439cff7cd34d375fc9 is empty
fatal: loose object ef73a1dbfa402740651330439cff7cd34d375fc9 (stored in .git/objects/ef/73a1dbfa402740651330439cff7cd34d375fc9) is corrupt
```

原因在于tracer-ysyx的head因为某些原因指到了空的地方，当前的hash值为 ef73a1dbfa402740651330439cff7cd34d375fc9
需要把head恢复到出错前最新的位置，
查看 .git/logs/refs/heads/tracer-ysyx最新的几行
```
74809d5082848dc29e7efbc682b5840859a8df4e 86c526c46b680663e5cb30bae754c1b3951b1e1e ysyx_23060296_xpj <2936338452@qq.com> 1764773692 +0800	commit: > run NEMU
86c526c46b680663e5cb30bae754c1b3951b1e1e 9f85c2b93db078f35af53f990c67c0c65bf431d9 ysyx_23060296_xpj <2936338452@qq.com> 1764823598 +0800	commit: > compile NEMU
9f85c2b93db078f35af53f990c67c0c65bf431d9 0a231621c36b78d0caba95a09092d69a7691f424 ysyx_23060296_xpj <2936338452@qq.com> 1764823600 +0800	commit: > run NEMU
0a231621c36b78d0caba95a09092d69a7691f424 f36a9944b40fd6116af57447e36eb0a3d8b1dfae ysyx_23060296_xpj <2936338452@qq.com> 1764823770 +0800	commit: > compile NEMU
f36a9944b40fd6116af57447e36eb0a3d8b1dfae 4c440161c89ec99d506228f8f45d61c94f4067cc ysyx_23060296_xpj <2936338452@qq.com> 1764823771 +0800	commit: > run NEMU
4c440161c89ec99d506228f8f45d61c94f4067cc fc8fa76ebd205e2ea7fde912023223ea16a9b895 ysyx_23060296_xpj <2936338452@qq.com> 1764824060 +0800	commit: > compile NEMU
fc8fa76ebd205e2ea7fde912023223ea16a9b895 a088725eb1329411ce09761180de0c2e09037891 ysyx_23060296_xpj <2936338452@qq.com> 1764824061 +0800	commit: > run NEMU

## 删除下面行 ##
- a088725eb1329411ce09761180de0c2e09037891 1d800a7d5c9ba640ccb928219b4951efd76e907e ysyx_23060296_xpj <2936338452@qq.com> 1764842356 +0800	commit: > compile NEMU
- 1d800a7d5c9ba640ccb928219b4951efd76e907e ef73a1dbfa402740651330439cff7cd34d375fc9 ysyx_23060296_xpj <2936338452@qq.com> 1764842362 +0800	commit: > compile NEMU
```
1d800a7d5c9ba640ccb928219b4951efd76e907e 和 ef73a1dbfa402740651330439cff7cd34d375fc9 都是破损的，把包含他们的行删掉
(这样是让后续修改tracer-ysyx的head后，使用git log tracer-ysyx能够正常显示)


**重点：**
执行命令将tracer-ysyx的head恢复到正常位置，这里选择 a088725eb1329411ce09761180de0c2e09037891
``` bash
git update-refs refs/heads/tracer-ysyx a088725eb1329411ce09761180de0c2e09037891
```
执行后tracer-ysyx的head恢复到正常状态，git log tracer-ysyx能够正常显示


## 删除其他空文件
使用git fsck命令发现还有很多空文件，使用rm命令将它们逐个删除
同时 .git/logs/HEAD文件中还记录有上面的空文件，使用git reflog命令也会出现错误
使用命令
``` bash
git prune --expire=now # 将过期的对象自动删除掉，这会把.git/logs/HEAD清空，但是这并不影响git log
```

完成后，再执行git fsck，没有空文件，git仓库恢复完成了







