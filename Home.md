Git global setup

git config --global user.name "gqjdong"

git config --global user.email "xxx@xxx"

情况1：Create a new repository

git clone https://github.com/gqjdong/zzby-netty-qq.git

cd zzby-netty-qq

touch README.md

git add README.md

git commit -m "add README"

git push -u origin master

情况2：Existing folder or Git repository

cd existing_folder

git init

git remote add origin https://github.com/gqjdong/zzby-netty-qq.git

git add .

git commit -m "提交描述"

git push -u origin master


上传本地项目到github参考网址：http://www.tuicool.com/articles/yq22Abr
