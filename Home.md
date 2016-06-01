资讯列表
http://192.168.177:8080/app/a/cms/article/app/getList
参数：pageNo=第几页
      pageSize=一页几条数据
返回值：
分别为评论数，图片链接，摘要，标题
[
      {
      "id": "0sdsjhdksdslkjskljdsl",
      "commentNum": 2,
      "attUrl": "http://192.168.1.177:8080/app/mechanism/file/image/null",
      "dep": "图四的简介",
      "title": "图四标题图四标题图四标题",
      "categoryId": "saas998asiujdskjkshs"
   },
      {
      "id": "0sdsjhdksdslkjskljdsl",
      "commentNum": 2,
      "attUrl": "http://192.168.1.177:8080/app/mechanism/file/image/null",
      "dep": "图2的简介",
      "title": "图2",
      "categoryId": "saas998asiujdskjkshs"

   }
]

首页轮播：
http://192.168.177:8080/app/a/cms/link/app/getList
无参数
返回值：
分别为图片地址，超链接，标题
[
      {
      "attUrl": "",
      "href": "",
      "title": "123123"
   },
      {
      "attUrl": "http://192.168.1.177:8080/app/mechanism/file/image/WgY9i9Ki7W3Hzqe9DMf",
      "href": "",
      "title": "是德国大使馆"
   }
]

评论列表接口：
http://192.168.1.177:8080/app/a/cms/comment/app/list
参数：pageNo页码,pageSize每页的数量,contentId:文章Id
返回值：badNum踩数goodNum赞数contentModel评论模块content评论实例ID   name评论人昵称  photo评论人头像 hasComment 是否为本人评论（“1”是“0”否）hasAttitude本人是否有点过改条评论的赞（>1是0否）content评论内容 createDate 评论时间
[
      {
      "badNum": 0,
      "contentModel": "article",
      "contentId": "iWEmlltJSfcvRKMy11Y",
      "name": "嘿嘿",
      "photo": "http://192.168.1.177:8080/app/mechanism/file/image/GmLRFmhaHSPbVyrdt1O",
      "id": "fFZ440jUvLRPHvphsO4",
      "hasComment": "0",
      "hasAttitude": 0,
      "content": "哦哦哦",
      "createDate": "2016-05-23 10:15:53",
      "goodNum": 6
   },
      {
      "badNum": 0,
      "contentModel": "article",
      "contentId": "iWEmlltJSfcvRKMy11Y",
      "name": "嘿嘿",
      "photo": "http://192.168.1.177:8080/app/mechanism/file/image/GmLRFmhaHSPbVyrdt1O",
      "id": "i3cSpzo1TVFZGrjZE9r",
      "hasComment": "0",
      "hasAttitude": 1,
      "content": "哈哈哈",
      "createDate": "2016-05-21 17:12:18",
      "goodNum": 16
   }
]
新增评论接口：
http://192.168.1.177:8080/app/a/cms/comment/app/save;JSESSIONID=dlAuV6OPYfOsBjgKpiz
参数：content=评论内容
contentModel=article
contentId=文章ID
返回值：
成功
{
   "msg": "FswbaelqY1rIurbwGAJ",
   "status": "success"
}
失败
{
   "msg": "*******",
   "status": "failed"
}
删除评论：
http://192.168.1.177:8080/app/a/cms/comment/app/delete;JSESSIONID=Hijtt0Qv8P26ITOOBsm
参数：id
返回值：
成功
{
   "msg": "FswbaelqY1rIurbwGAJ",
   "status": "success"
}
失败
{
   "msg": "*******",
   "status": "failed"
}

新增赞踩接口：
http://192.168.1.177:8080/app/a/cms/attitude/app/save;JSESSIONID=dlAuV6OPYfOsBjgKpiz
参数：modelId点赞的文档或评论id
      modelName 资讯为article  评论为comment
      status 1为赞  0为踩
返回值：
成功
{
   "msg": "FswbaelqY1rIurbwGAJ",
   "status": "success"
}
失败
{
   "msg": "*******",
   "status": "failed"
}
获取赞踩数据：
http://192.168.1.177:8080/app/a/cms/attitude/app/num
参数：modelId
返回值：status为1是赞的数，status为0是踩得数
[
      {
      "num": 1,
      "status": "0"
   },
      {
      "num": 2,
      "status": "1"
   }
]
取消赞踩接口：
http://192.168.1.177:8080/app/a/cms/attitude/app/delete;JSESSIONID
参数：modelId
返回值：status为1是赞的数，status为0是踩得数
成功
{
   "msg": "FswbaelqY1rIurbwGAJ",
   "status": "success"
}
失败
{
   "msg": "*******",
   "status": "failed"
}
活动列表
http://192.168.1.177:8080/app/a/cms/activity/app/list
参数：pageNo,pageSize
返回值：
[{"attURL":"http://192.168.1.177:8080/app/mechanism/file/image/9XWNnbGW3mpgflwN7vd","endDate":"2016-05-19 00:00:00","subject":"测试活动","isAvaliable":"0","id":"1Xs8YyykZ8NKXJ28hcI","managerName":"fdfd","url":"","startDate":"2016-05-19 00:00:00"},{"attURL":"http://192.168.1.177:8080/app/mechanism/file/image/tATPcI2rb1mbEMVoyUR","endDate":"2016-05-25 00:00:00","subject":"好看看","isAvaliable":"1","id":"sOuCR6Jacw6SI68FMBv","managerName":"尚德","url":"http://www.baidu.com","startDate":"2016-05-19 00:00:00"}]

活动报名接口
http://192.168.1.177:8080/app/a/cms/apply/app/save
参数：activity.id,name,phone,age,sex,remarks
返回值：
成功
{
   "msg": "FswbaelqY1rIurbwGAJ",
   "status": "success"
}
失败
{
   "msg": "*******",
   "status": "failed"
}

圈子列表
http://192.168.1.177:8080/app/a/cms/category/app/cateList
参数：module=group parentId上级ID   owner（如果要我关注的圈子，传mine）
返回值：
[{
   "attURL": "http://192.168.1.177:8080/app/mechanism/file/image/38mg6fuwiOOeSbPjZEU",
   "name": "青草联盟",
   "id": "2MTJrl374Ei9yD370ry"
}]
建帖子
http://192.168.1.177:8080/app/a/cms/postMain/app/save;JSESSIONID
参数：subject(标题)content(内容)group.id(圈子ID)
返回值：
{
   "msg": "发帖成功",
   "status": "success"
}
帖子列表
http://192.168.1.177:8080/app/a/cms/postMain/app/list
参数：group.id圈子id;pageNo;pageSize;orderBy(热门postNum)
返回值：
[
      {
      "groupName": "青草联盟",
      "postName": "123123",
      "groupId": "2MTJrl374Ei9yD370ry",
      "creatorId": "1",
      "creatorName": "扣子体育",
      "postImg": "http://192.168.1.177:8080/app/mechanism/file/image/xrKeO35Dt8vQESMWT4k;http://192.168.1.177:8080/app/mechanism/file/image/xrKeO35Dt8vQESMWT4k",
      "postContent": "98098098908908098980989080",
      "postNum": 0,
      "creatorPhoto": "http://192.168.1.177:8080/app/mechanism/file/image/xrKeO35Dt8vQESMWT4k",
      "postId": "imEHljsVyX9A82qyUfG"
   }
]

新增关注接口：
http://192.168.1.177:8080/app/a/cms/focus/app/save;JSESSIONID
参数：modelId(关注的实体ID)    modelName(关注的模块。圈子为group。人为user，分类为category)
返回值：
{
   "msg": "关注成功",
   "status": "success"
}

回帖列表接口：
http://192.168.1.177:8080/app/a/cms/post/app/list
参数：pageNo,pageSize,postMain.id,mode(我创建的create)
Pop是评论的回复
返回值：[{
   "pop":    [
            {
         "postMainId": "dzBMIxGPTV0mrUPh48Z",
         "createByName": "扣子体育",
         "createByPhoto": "http://192.168.1.177:8080/app/mechanism/file/image/xrKeO35Dt8vQESMWT4k",
         "createById": "1",
         "id": "dzBMIxGPTV0mrUPhdds",
         "postId": "dzBMIxGPTV0mrUPh2wd",
         "content": "回复扣子体育:dddddddddddddddd",
         "createDate": 1464314452000
      },
            {
         "postMainId": "dzBMIxGPTV0mrUPh48Z",
         "createByName": "扣子体育",
         "createByPhoto": "http://192.168.1.177:8080/app/mechanism/file/image/xrKeO35Dt8vQESMWT4k",
         "createById": "1",
         "id": "dzBMIxGPTV0mrUPhsda",
         "postId": "dzBMIxGPTV0mrUPh2wd",
         "content": "回复扣子体育:cccccccccccccccccc",
         "createDate": 1464314423000
      }
   ],
   "photo": "http://192.168.1.177:8080/app/mechanism/file/image/xrKeO35Dt8vQESMWT4k",
   "time": "2016-05-26 17:52:23",
   "pname": "扣子体育",
   "content": "aaaaaaaaaaa"
}]

回帖接口：
http://192.168.1.177:8080/app/a/cms/post/app/save:JSESSIONID
参数：postMain.id=帖子&postId=评论ID&content=内容&remarks=回复ID
如果回复评论或回复回复，请在content中写明“回复****：*******”
返回值：
{
   "msg": "回复成功",
   "status": "success"
}

帖子查看接口
http://192.168.1.177:8080/app/a/cms/postMain/app/view?id=
参数：id帖子ID
返回值。Html页面

队伍列表：
http://192.168.1.177:8080/app/a/cms/team/app/list;JSESSIONID
参数：group.id 圈子ID，pageNo,pageSize,orderBy(最热focusNum),mode(我创建的create我关注的focus我加入的join)
返回值：createBYId,createByName创建者id和昵称 groupId,groupName圈子id和名称 position，positionX,positionY位置和经纬度，name,id队伍名称和id；remarks备注，hasFocus(int)大于1为已关注。CreateDate创建日期
[{
   "createByName": "扣子体育",
   "groupId": "1snLS7Z0HF9MkIksj8D",
   "positionX": "116.397337",
   "positionY": "39.913743",
   "groupName": "丽都网球",
   "photo": "http://akjfalsfjasflasf;las;fksa;lkf;askf;",
   "name": "小狗对",
   "createById": "1",
   "id": "tqL4VQnruR1B7HFZWmI",
   "position": "天安门西",
   "hasFocus": 1,
   "remarks": "我发的速度",
   "createDate": "2016-05-30 13:51:08"
}]
队伍新建：
http://192.168.1.177:8080/app/a/cms/team/app/save;JSESSIONID
参数：
name,photo,group.id,position,positionX,positionY,files图片字符,modelName:team；members(格式：JSON数组字符串。包含队员信息，需要的字段有name,phone,role特长,isCaptain是否是队长0为否1为是,remarks备注)
返回值：
{
   "msg": "新建队伍成功",
   "status": "success"
}

新增圈子接口：
http://192.168.1.177:8080/app/a/cms/category/app/save;JSESSIONID
参数：module:group;name:圈子名称；parent.id ：所属分类id；description:描述；files图片字符,modelName:group
返回值：
{
   "msg": "圈子创建成功",
   "status": "success"
}


