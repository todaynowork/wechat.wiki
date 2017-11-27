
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

