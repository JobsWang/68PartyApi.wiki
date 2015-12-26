###请求方式：
        GET
###请求示例：
        http://www.68party.com/appActivity/banner?addressId=1101&userId=60

###参数说明:

  参数1：addressId    (可选)   string    //城市Id,不传参数时,默认为：北京的Id(1101)。

  参数2：userId      （可选）   int      //登陆用户的id,没有登录传空。
  
###请求成功返回数据示例

{

"message":"操作成功 ",

"status":"1000",

"data":

           [
                {
                     "activeId":"9082",
                     "activeName":"68服务产品",
                     "activeImage":"http://www.68party.com/cloud/images/20150118/6251421514855456.jpg",
                     "activeTime":"2015-01-13",
                     "activeAddress ":"北京北京市朝阳区望京SOHO",
                     "activeStatus":"1",
                     "activeType":"IT/计算机",
                     "activeUploader":"68活动网",  //活动主办方
                     "joinNumber":100,            //参加人数
                     "favNumber":50,               //收藏人数
                     "moneyType":{
                       "type":"1",                 //1为收费，0为免费。
                       "money":100
                     }
                     "activeTrackTime": "5",          //5天后结束，没有值，返回空值，0，表示活动结束。
                     "jionState": "1",              //1表示用户参加，0，表示没有参加。
                     "favState": "1",               //1表示用户收藏，0，表示没有收藏。
                     "shareURL":"http://www.68party.com/.....html",
                     "introduction":"68产品..."
                   }
           ]

}
