###请求方式：
       GET
###请求示例：
        http://www.68party.com/app/checkBind?userId=84
###参数说明:
      参数1 ：userId          string    可选  //当userId="",之前没有用68登录，userId="84",登录用户已经登录。
    备注：
       第三方帐号登陆的不能查询，绑定情况。 68帐号登陆才可以查询绑定信息。

###请求成功返回数据示例

    { 

    "status" : "1000", 
    "message" : "操作成功",  
    "data" : {    
               "userId":"84",
               "username":"603369821@qq.com",
               "signName":"it",
               "userImage" : "http:/xxx/xxx/xxx.jpg",  
               "qq":{                      //有值，说明绑定，没有绑定返回空：qq=""；
                     "uuid":"uuid",
                     "qqName":"名称";
                   },
               "sian":{
                     "uuid":"";
                     "sianName":"";
                    },
                "aliyun":{
                     "uuid":"";
                     "zhifubaoName":"";
                    }
           }
  
    }