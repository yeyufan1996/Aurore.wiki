## 安装
### 切换到WordPress主题的安装路径下下载主题：
```bash
cd /wp-content/themes/
git clone https://github.com/yeyufan1996/Aurore.git
```
这时最新版的主题已经放在 Aurore 文件夹里了，直接启用主题即可

## 更新
### 切换到主题目录：
cd /PATH/TO/wp-content/themes/Aurore
### 检查 Git 更新：
```bash  
git fetch origin 
```
### 下载更新：
```bash
git pull origin
```
这时 Aurore内的主题文件已经更新为最新版了，如有 PHP、WordPress 缓存，刷新缓存即可。