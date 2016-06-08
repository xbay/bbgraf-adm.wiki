* type: (文件类型) image/audio/video/animation/zip
* url: (url地址)  http://xx/xx.jpg
* mime: (mime类型) image/png 
* sequence: (顺序) 资源文件在一个doodleID中的顺序. from 0 to N
* doodleId: (doodle 的唯一ID) 可选
* id: (唯一ID)leadCloud ObjectId
* createAt: leadCloud createAt
* updateAt: leadCloud updateAt


以上采用LeanCloud - AV.Object().extend('asset')