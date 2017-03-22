设定网络

git config --global http.proxy http://proxy.mde.tw:3128

git config --global https.proxy http://proxy.mde.tw:3128

设定账号

git config --global user.name "40423206"

git config --global user.email 40423206@gm……

从GitHub上clone资料 修改后推送回GitHub 步骤

git clone ……

cd 2016fallcadp……

git checkout gh-pages(切换分支)

git branch(gh-pages)

git add -A

git commit -m "add……"

git push origin gh-pages

账号

密码

更新子目录（全组资料）

cd 2015fallcadp……

git submodule update --init --recursive

更新子目录最新版本

git submodule foreach"(git checkout gh-pages;git pull)&"

检查新版本

git statues

新增字模组

git submodule add -b gh-pages ……（clone组员地址）