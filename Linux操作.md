# 1. 安装软件app
```
sudo apt-get install ...
```

# 2. 基本指令
```
cd documents/ 移动到documents文件夹下
cd .. 返回目录   cd ../../ 返回上上级
cd documents/folder1/
cd -  返回上一个目录
cd ~ 到home

ls 浏览当下的文件
ls -l 浏览文件信息
ls -a 浏览全部文件
ls -lh 
ls --help

touch file2  创建文件
touch file file2 同时创建

cp file1 file1copy 复制old到new
cp -i file1 file1copy 确定要不要覆盖
cp file1 folder1/ 把文件复制到文件夹里（文件夹有斜杠）
cp -R folder1/ folder2/ 把文件夹进行移动
cp file*/4* folder2/ 把那些以..开头/结尾的文件
cp filecopy file2 folder1/ 把前面所有的文件都复制

mv file1 foler1/ 移动

mkdir folder3 创建文件夹
mkdir folder3/f3 在当下文件夹里再创建

rmdir

rm file1
rm -i file1 是否要删除

touch t.py

nano t.py 编辑器
python3 t.py

cat t.py 显示内容
cat t.py > t1.py 移到后面的文件里
cat t3 >> t2.py 移到后面文件的最后
```

# 3. 文件权限
```
chmod u+r t1.py  change mode user+可读权限 到文件t1.py
chmod u- t1.py   去掉权限
chmod ug+r ...
chmod ug-rw ...  
x 可执行运行的权限

#!/usr/bin/python3 加在文件开头以实现
./t1.py 可以直接运行文件
```

