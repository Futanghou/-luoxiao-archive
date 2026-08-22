落枭 OC 世界观设定站 · v1.2
================================

一、这次更新包含什么
--------------------

1. 整体视觉改为纯黑底的宇宙神秘学档案风格。
2. 移除旧版背景中的大面积几何线条，仅保留更克制的边框、分割线与神秘学装饰。
3. 底部导航图标依次替换为：观测台、故事、角色、档案。
4. 洛落立绘替换为最新版本；白奕枭与洛落的立绘统一居中。
5. 右上角品牌标识替换为新的“落枭”Logo，并调整为适合黑色背景的旧银色。
6. 加入“长座核心”与“律桥”两张意向插图。
7. 保留地点星云、人物阶段档案、时间线、IF 线、AU 等现有交互和内容。


二、重要：不要把 ZIP 文件直接放进仓库
-----------------------------------

请先解压 luoxiao-webapp-v1.2.zip，再上传解压后的内容。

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

index.html 必须位于仓库根目录，不能再套一层 luoxiao-webapp-v1.2 文件夹。


三、电脑端更新方式（推荐）
--------------------------

1. 解压 luoxiao-webapp-v1.2.zip。
2. 打开 GitHub 仓库：
   https://github.com/MechanicFrankenstien/-luoxiao-archive
3. 进入 Code 页面，点击 Add file → Upload files。
4. 把解压目录中的所有文件和三个文件夹一起拖入上传区域。
5. 等待文件上传完成。
6. Commit message 可填写：Update Luoxiao archive to v1.2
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

  https://mechanicfrankenstien.github.io/-luoxiao-archive/?v=1.2

若仍是旧内容，可在 iPhone / iPad 中进入：

  设置 → Safari → 高级 → 网站数据

搜索 github.io，删除对应网站数据后重新打开。


八、以后每次更新的最短流程
--------------------------

解压新版本 → 覆盖上传同名文件与文件夹 → Commit changes → 等待 Pages 部署 → Safari 刷新。

