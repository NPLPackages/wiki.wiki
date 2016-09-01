# 设计文档
- http://wikicraft.cn 

## `个人作品网站`目标：
- 2016.9-2016.10： 让所有Paracraft的现有用户拥有自己的个人作品网站。 可以从网站上看到每天用户编辑的3D作品和统计信息。 用户可以相互关注彼此的作品。
- 2016.11：用户可以通过个人作品网站提交参赛作品并举办官方的3D创作大赛。
- 2016.9-2016.12：用作品网站发布官方教学视频大全。
- 2016-2017推广：面向Paracraft优秀用户，中小学，大学推广个人作品网站系统，举办大赛。鼓励用户发布教学视频， 形成新的线上社区

### v1.0 核心功能
- 支持github数据源备份，强力引导用户绑定至少一个数据源提供商，我们自己只提供文本的本地存储。 例如当用户保存页面时或上传图片时首次要求用户绑定Github账号。
- Web编辑器
   - 支持HTML混合markdown
   - 文本+即时预览（左右或上下结构）
   - 类似github issue提交页面: 支持直接从disk drag或clipboard 复制粘贴文件。 
- 个人头像上传：上传到默认的个人github上
- Paracraft部分
   - 用户可随时登陆/登出 NPL Code WIKI （客户端启动本地Server）. 并可本地保存登录状态。
   - 保存世界时可自动同步到github对应项目中
   - 可将github上的文件同步到本地
   - 参考子项目： [[https://github.com/tatfook/GitUploader]]

## `文联作品网站`目标：    
参考 [[https://www.scribd.com/books]]，

### v1.0 核心功能
- 让作家可以直接通过上传PDF,PPT，WORD,TEXT等文档建立个人作品集
- 参考 https://github.com/GitbookIO/gitbook ： 需要一个服务器端的C++任务队列用于处理请求


## 参考项目
- https://github.com/
- https://www.scribd.com/books
A digital documents library that allows users to publish, discover and discuss original writings and documents in various languages.
- https://www.gitbook.com/  : GitBook is a modern publishing toolchain. Making both writing and collaboration easy.
- https://github.com/GitbookIO/gitbook




