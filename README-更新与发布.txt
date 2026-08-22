落枭 OC 世界观设定站 · v1.3
================================

一、这次更新包含什么
--------------------

1. 使用新提供的透明底 PNG，重新替换观测台、故事、角色、档案四个导航图标。
2. 使用新透明底立绘替换洛落人物图，并清除多余透明留白，使人物在各版式中稳定居中。
3. 使用新透明底文件替换“长座核心”与“律桥”两张意向插图，不再沿用旧版抠图。
4. 为样式、脚本和替换素材加入 v1.3 缓存标记，减少 Safari 继续显示旧图片的情况。
5. 保留 v1.2 的纯黑宇宙神秘学调性、内容结构与现有交互。


二、重要：不要把 ZIP 文件直接放进仓库
-----------------------------------

请先解压 luoxiao-webapp-v1.3.zip，再上传解压后的内容。

仓库根目录应直接看到：

  index.html
  app.js
  styles.css
  brand-logo.png
  stage-youth.png
  stage-young.png
  stage-adult.png
  stage-luoluo.png
  youyouyisong-web.ttf
  MysteryTypewriter-web.ttf

并且还应看到以下文件夹：

  nav-icons
  ornaments
  illustrations

index.html 必须位于仓库根目录，不能再套一层 luoxiao-webapp-v1.3 文件夹。


三、电脑端更新方式（推荐）
--------------------------

1. 解压 luoxiao-webapp-v1.3.zip。
2. 打开 GitHub 仓库：
   https://github.com/MechanicFrankenstien/-luoxiao-archive
3. 进入 Code 页面，点击 Add file → Upload files。
4. 把解压目录中的所有文件和三个文件夹一起拖入上传区域。
5. 等待文件上传完成。
6. Commit message 可填写：Update Luoxiao archive to v1.3
7. 选择 Commit directly to the main branch。
8. 点击 Commit changes。
9. 等待 GitHub Pages 自动部署，通常几分钟内完成，偶尔可能需要约 10 分钟。


四、iPhone / iPad Safari 更新方式
---------------------------------

1. 在“文件”App 中点击 ZIP，系统会自动生成同名解压文件夹。
2. 用 Safari 打开仓库：
   https://github.com/MechanicFrankenstien/-luoxiao-archive
3. 进入 Code 页面，点击 Add file → Upload files。
   如果手机页面没有显示 Add file，可在 Safari 地址栏菜单中选择“请求桌面网站”。
4. 先上传根目录文件：index.html、app.js、styles.css、字体、Logo 和四张 stage-*.png。
5. 对于文件夹：
   - 打开仓库中的 nav-icons 文件夹，再选择 Add file → Upload files，上传其中 4 张图标。
   - 打开 ornaments 文件夹，上传其中 3 张装饰图。
   - 打开 illustrations 文件夹，上传其中 2 张插图。
6. 每次上传后均选择 Commit directly to the main branch，再点击 Commit changes。
7. 上传完成后，回到仓库根目录，确认 index.html、三个文件夹均可见。

说明：手机端分文件夹上传会比电脑端麻烦。如果可以使用电脑，优先采用第三部分的方式。


五、首次设置或 404 时检查 GitHub Pages
----------------------------------------

1. 打开仓库 Settings。
2. 找到左侧 Pages。
3. 在 Build and deployment 中，将 Source 设为 Deploy from a branch。
4. Branch 选择 main，目录选择 / (root)。
5. 点击 Save。
6. 等待部署完成后打开：
   https://mechanicfrankenstien.github.io/-luoxiao-archive/

如果仍然 404：

1. 确认仓库为 Public。
2. 确认文件名严格为小写 index.html。
3. 确认 index.html 位于 main 分支根目录。
4. 查看仓库 Actions 页面，确认 Pages build and deployment 已成功。


六、用户名更改后的网址
----------------------

你的新用户名是 MechanicFrankenstien，因此默认 GitHub Pages 地址变为：

  https://mechanicfrankenstien.github.io/-luoxiao-archive/

GitHub 仓库旧链接通常会自动重定向，但 GitHub Pages 请以后使用新用户名对应的网址。


七、Safari 仍显示旧版本怎么办
----------------------------

部署完成后，可以先打开：

  https://mechanicfrankenstien.github.io/-luoxiao-archive/?v=1.3

若仍是旧内容，可在 iPhone / iPad 中进入：

  设置 → Safari → 高级 → 网站数据

搜索 github.io，删除对应网站数据后重新打开。


八、以后每次更新的最短流程
--------------------------

解压新版本 → 覆盖上传同名文件与文件夹 → Commit changes → 等待 Pages 部署 → Safari 刷新。
