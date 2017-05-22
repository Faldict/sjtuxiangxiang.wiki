用户登录信息表
名称	类型	约束条件	说明
user_ID	string	不允许为空；无重复	主键；用户名
user_PSD	string	不允许为空	用户密码
user_INFO	boolean	初始化为0	用户是否经过身份验证（个人信息补充完整）


用户信息表
名称	类型	约束条件	说明
user_ID	string	不允许为空	主键；用户名
INFO	Table*		个人信息表；必填项决定user_state
score	int	非负数	用户积分

*INFO_table:
名称	类型	约束条件	说明
user_ID	string	不允许为空	主键；用户名
photo	jpg/jpeg	360*200；小于500k	用户头像
description	string		个人说明
Age	int	非负数	年龄
RelationshipStatus	{single,inlove}		情感状况
Jaccount	string	必填；不允许为空；无重复；	校园身份验证

物品信息表
名称	类型	约束条件	说明
OBJ_name	string	不允许为空	物品名称；主键
Uploader	string	不允许为空	上传者
UploadTime	string		上传时间（用来判断物品状态）
OBJ_state	{inTrade,notinTrade,timeOut}	不允许为空	物品状态
OBJ_price	String		物品价格
OBJ_INFO	string		物品信息
OBJ_UseTime	date		物品可用时间
注：
搜索时可以检索物品名称、价格、可用时间、信息；
User有权限删除自己ID标识的OBJ。

聊天信息表
名称	类型	约束条件	说明
COM_ID	int	系统自动生成	主键；标识当前聊天
COM_state	boolean	初始化为1	聊天状态，进行中为1，结束为0
COM_initiator	string		聊天发起者
COM_responder	string		聊天响应者
注：
COM_ID和(COM_initiator && COM_responder && COM_state)唯一匹配（即发起者、响应者相同，且状态为1，算作同一个聊天）
User有权限关闭自己ID作为COM_initiator||COM_responder的聊天。
交易信息表
名称	类型	约束条件	说明
UID_request	string		交易发起者
UID_response	string		交易响应者
Use_time	string		使用时间
handle	bool	初始化为0	交易是否被响应
Trade_OBJ	OBJ		交易物品
success	{NOT_SUCCESS,SUCCESS}	初始化为不成功	交易结果
			

消息信息表
名称	类型	约束条件	说明
Content	string		消息内容
From	string		消息发送者
To	string		消息接受者
Upload_time	string		时间
Read_state	bool	初始化为0	消息是否已读
