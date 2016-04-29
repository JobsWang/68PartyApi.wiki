### 备注： 
       iOS 更新使用appstore市场的接口；
###请求方式：
        GET
###请求示例：
       http://www.68party.com/appActivity/appUpdate?type=andriod
###参数说明:
      参数1： type         (必选)    string   // android,iOS;
###请求成功返回数据示例
    {

    "message":"操作成功 ",

    "status":"1000",

    "listPageObject":  {
                          "type":"android",    
                          "version":"1.2.2",  
                          "updateInfo":"1.添加登录功能; 2.添加红包功能。" ,
                          "downloadURL":"http://xxxxxx.apk"              
                        }
     }
