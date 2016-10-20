第一次add到一半的时候我中断程序了。下次再想add的时候发现进程占用。
```
删除掉.git文件中的 .lock文件即可
```



## 创建gh pages分支后如何让master和gh page分支同步

参考网上教程说添加两行代码，尝试后无效
方法一（失败）
[地址](http://www.ghugo.com/github-tip-easily-sync-your-master-to-github-pages/)
```
push = +refs/heads/master:refs/heads/gh-pages
push = +refs/heads/master:refs/heads/master
```

方法二
```
git push myremote master 
git push myremote gh-pages
```
可以但不够简洁。

方法三
未验证
```
git merge -s subtree master 
```
待发现，下次push了再尝试