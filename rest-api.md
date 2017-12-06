
# all question 
/question/all
https://www.todaynowork.group/wechat-du-1.0/question/all

# question detail 
question/{question id}/detail
https://www.todaynowork.group/wechat-du-1.0/question/9/detail

# all questions created by current user
question/my/{user id} - get from app.js app.globalData.userInfo.userId
https://www.todaynowork.group/wechat-du-1.0/question/my/10

# update question , if have id supplied
/question 
POST 
{"id":9,"desc":"ddddesc","owner":10,"creditId":null,"favoritesId":null,"updateTime":1511748996169} https://www.todaynowork.group/wechat-du-1.0/question 

# create new question , if have no id supplied
/question 
POST 
{"desc":"ddddesc","owner":10,"creditId":null,"favoritesId":null,"updateTime":1511748996169} https://www.todaynowork.group/wechat-du-1.0/question 

# create two dimension code, objectId=you object(for example course id), scene- you define scene, replace - true will renew exist entry, false - get exist entry if have.
wechatConf - refer to https://mp.weixin.qq.com/debug/wxadoc/dev/api/qrcode.html 接口C 部分的描述

/2_d_code
POST
{
	wechatConf:{
		"path" : "pages/index/index?index=678dd99"
	},
	objectId:"12345678",
	scene:"CREG",
	replace:true
}

# refer to two dimension code - 链接结尾的反斜线，不可以删除
/2_d_code/{file name , returned by create two dimension code, or select by object id and scene }/
https://www.todaynowork.group/wechat-du-1.0/2_d_code/8b2d5898-5b09-4c93-bbd2-84623e164763.jpg/

# fetch  two dimension code 
/2_d_code
GET
{
	objectId:"12345678",
	scene:"CREG"
}
