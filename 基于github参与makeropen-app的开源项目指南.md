1. 在github页面上fork一份自己的repo，所有的修改都在自己私有的repo上进行；(github网站上执行一次)
2. 用GitHub来Clone或者用Git Shell来Clone自己的代码库；（本地执行一次）
Git Shell里面 ```git clone git@github.com:yourusername/makeropen-app.git```
3. 获取Lokki的远程更新与合并；（本地定期执行，在每次修改前执行）
获取更新
```git fetch upstream```
将Lokki的远程更新合并到本地分支
```git merge upstream/master```
4. 提交自己的修改到自己的远程库；（本地定期执行）
```git push origin master```
5. 修改完成，测试通过提交到自己的远程库之后，通过给Lokki的repo发pull request请求合并； (在github网站定期执行）
6. 主repo（zhoufenglokki/makeropen-app）收到pull request请求后，review代码，合并进来； 