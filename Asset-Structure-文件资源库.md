* type: (文件类型) image/audio/video/animation/zip
* url: (url地址)  http://xx/xx.jpg
* mime: (mime类型) image/png 
* sequence: (顺序) 资源文件在一个doodleID中的顺序. from 0 to N
* filePath: (本地文件路径) /Users/mactive/images/a0.jpg 为了保存一些原始信息
* doodleId: (doodle 的唯一ID) 
* id: (唯一ID)leadCloud ObjectId
* createAt: leadCloud createAt
* updateAt: leadCloud updateAt


doodleId 需要 doodle新建完成后 update 回写
以上采用LeanCloud - AV.Object().extend('asset')