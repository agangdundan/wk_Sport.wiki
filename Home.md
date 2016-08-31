Welcome to the wk_Sport wiki!


地址:http://223.202.124.47:8003/health


0.首页信息 homePage
	http://223.202.124.47:8003/health/homePage
	返回值:{
		s:1,
		sps:步数积分比例
		mspd:每日最大积分
		sjlmd:手机灵敏度
		pics:[]轮播图片
		active:众筹活动,
		apic:众筹图片,
		aid:众筹id,
		cid:运动绘/为爱奔跑/积分抢购活动id,
		cpic:运动绘/为爱奔跑/积分抢购活动图片
		ctype:0运动绘/1为爱奔跑/2积分抢购
		cstatus:0:筹备中/1:进行中/2:已结束
		notice:公告
	}


1.用户信息 userBasic 
	op:0:获取注册验证码  ucode:用户名    
	http://223.202.124.47:8003/health/userBasic?op=0&ucode=1
	返回值:{s:1,vcode:验证码}
	s:2,已注册
	1:注册  ucode:用户名,upasswd:密码
	http://223.202.124.47:8003/health/userBasic?op=1&ucode=1&upasswd=1&pgender=1&bday=2001-01-01&phone=1&pic=1 
	pgender:性别(0:男;1:女)
	返回值:{s:1}
	s:2已注册
	2:修改资料 ucode,uname昵称,pname姓名,pgender性别,bday出生日期(yyyy-MM-dd),addr地址,idcard身份证,phone电话,pic头像
	http://223.202.124.47:8003/health/userBasic?op=2&ucode=1&uname=zs&pname=z&pgender=男&bday=1990-06-21&addr=威海&idcard=320&phone=1&pic=...
	返回值:{s:1,uid:用户id,ucode:用户名,uname:昵称,pname:姓名,pic:头像,uscore:当前积分}
	
	3:绑定市民卡 ucode,citizenCard市民卡号,bn银行卡号
	userBasic?op=3&ucode=1&citizenCard=1111&bn=11111
	返回值:{s:1,uid:用户id,ucode:用户名,uname:昵称,pname:姓名,pic:头像,uscore:当前积分}
	
	s:70市民卡已被绑定,72:调用市民卡接口失败,73:市民卡与银行卡不对应/接口返回消息表明错误
	
	4:查询是否已绑定市民卡
	userBasic?op=4&ucode=1
	返回值:{s:1,ut:0未绑定/1以绑定,pname:姓名,idcard:身份证,citizencard:市民卡号,bn:银行卡号}
	5:登录 ucode,upasswd密码
	http://223.202.124.47:8003/health/userBasic?op=5&ucode=1&upasswd=123
	返回值:{s:1,uid:用户id,ucode:用户名,uname:昵称,pname:姓名,pic:头像,uscore:当前积分}
	
	s:4密码错误
	
	6:修改密码 ucode,upasswd,newupasswd新密码
	http://223.202.124.47:8003/health/userBasic?op=6&ucode=1&upasswd=123&newpasswd=222
	
	s:4密码错误
	
	7:
	




	9:获取用户基本信息 ucode
	http://223.202.124.47:8003/health/userBasic?op=9&ucode=1
	返回值:uname:昵称
		pname:姓名
		pgender:性别
		bday:出生日期
		addr:地址
		idCard:身份证
		phone:电话
		citizenCard:市民卡号
		upic:头像

	10:收货地址列表 ucode
	http://223.202.124.47:8003/health/userBasic?op=10&ucode=1
	返回值:recs:{ 收件地址列表
		rid:id
		rname:收件人姓名
		rphone:收件人手机号
		rcity:收件人城市
		raddr:收件人地址
		isDefault:是否默认地址
	}

	11:保存收件地址 ucode,rid(有为修改,没有为新增),rname,rphone,rcity,raddr
	http://223.202.124.47:8003/health/userBasic?op=11&ucode=1&rid=1&rname=张&rphone=134&rcity=山东威海环翠区raddr=文化西路

	12:设为默认地址 rid
	http://223.202.124.47:8003/health/userBasic?op=12&rid=1

	13:删除地址: rid
	http://223.202.124.47:8003/health/userBasic?op=13&rid=1

	14:获取验证码:ucode手机号
	http://223.202.124.47:8003/health/userBasic?op=14&ucode=158987565874

	15:修改密码:ucode,newpasswd
	http://223.202.124.47:8003/health/userBasic?op=15&ucode=1&newpasswd=123




2.好友 userFriend
	op:0:查找好友 ucode,tcode对方账号或手机号
	http://223.202.124.47:8003/health/userFriend?op=0&ucode=1&tcode=2
	返回值:uid:对方id,
		ucode:对方帐号,
		uname:对方昵称,
		isfriend:是否已是好友,
		upic:头像
		ustps:昨日步数
		uscore:当前积分
	1:申请添加好友 ucode,tcode对方用户名,notes
	http://223.202.124.47:8003/health/userFriend?op=1&ucode=1&tcode=2&notes=2124
	
	s:5目标用户已是好友
	
	2:查看好友申请列表 ucode
	http://223.202.124.47:8003/health/userFriend?op=2&ucode=1
	返回值:ays:申请列表{
		uid:申请人id,
		ucode:申请人账号,
		uname:申请人昵称,
		status:状态(0未读1接受2拒绝),
		notes:备注
		upic:头像
	}
		
	3:申请回复 ucode,tcode,notes,reply(0拒绝/1同意)
	http://223.202.124.47:8003/health/userFriend?op=3&ucode=1&tcode=2&notes=sss&reply=0
	
	4:发表说说 ucode,says内容,ic图片数量,img1,img2,...图片,wv:对哪些人可见(id1,id2;为空则对所有好友可见)
	http://223.202.124.47:8003/health/userFriend?op=4&ucode=1&says=hdjkfhd&ic=2&img1=fasf&img2=hfjksd
	5.查看好友说说 ucode,page页数,size每页条数(0表示不分页)
	http://223.202.124.47:8003/health/userFriend?op=5&ucode=1&page=0&size=10
	返回值:{
		s:1,
		count:总条数
		says:[{
			sid:id,
			uname:昵称
			upic:头像
			say:内容
			stime:发布时间
			agree:点赞数
			pics:["",""]图片
			cris:[{
				critic:评论者昵称
				criContent:评论内容
			}]评论
			comment:评论数
			
		}]
	}
	
	6.发表评论 ucode,sid:说说id,cri:评论内容
	http://223.202.124.47:8003/health/userFriend?op=6&ucode=1&sid=1&cri=gjdgd
	
	7.对好友说说点赞ucode,sid
	http://223.202.124.47:8003/health/userFriend?op=7&ucode=1&sid=1
	
	8.查看好友列表ucode
	http://223.202.124.47:8003/health/userFriend?op=8&ucode=1
	返回值:{
		s:1
		fs:[{
			uid:id,
			ucode:用户名
			uname:昵称
			pname:姓名
			pic:头像
		}]
	}
	
	
3.运动 userExercise
	op:0 提交运动量 ucode,ukm距离,usts步数,ucr消耗卡路里,uscore:获得的积分,udate日期
	http://223.202.124.47:8003/health/userExercise?op=0&ucode=1&ukm=2&usts=2&ucr=2&uscore=1&udate=2016-04-25	
	返回值{
		s:1
		uscore:当前积分
	}
	1:签到 ucode,uscore积分
	http://223.202.124.47:8003/health/userExercise?op=1&ucode=1&uscore=1
	返回值{
		s:1,
		cs:用户当前积分
	}
	2:查看运动信息 ucode,rg(0一周/1一月/2一年)
	http://223.202.124.47:8003/health/userExercise?op=2&ucode=1&rg=1
	返回值:skm:总距离
		scr:总消耗卡路里
		ssts:总步数
		asts:日/月平均步数
		ums:详细信息{
			udate:日期(月份)
			ukm:距离
			usts:步数
			ucr:消耗卡路里
		}



	3:查看好友运动信息 ucode,rg(0一周/1一月/2昨日),ot(0按步数/1按公里/2按消耗卡路里),page页数,size每页条数
	http://223.202.124.47:8003/health/userExercise?op=3&ucode=1&rg=1&ot=1
	返回值:wdydl:我得(步数/公里/卡路里),
		wdpm:我的排名
		wdydl:我得运动量
		wdScore:我得积分
		count:总数量
		hy:好友运动量列表{
			ucode:账号
			uname:昵称
			ydl:好友(步数/公里/卡路里),
			uscore:运动积分
			pm:好友排名,
			upic:头像

		}
	4:查看总积分及昨日是否领取 ucode
	http://223.202.124.47:8003/health/userExercise?op=4&ucode=1
	返回值:uscore:总积分
		zrlq:昨日是否领取
		zrscore:昨日积分
	
	


	6:查看积分明细 ucode,page页数,size每页条数
	http://223.202.124.47:8003/health/userExercise?op=6&ucode=1
	返回值:
	s:1,
	count:记录条数
	uss:{
		d:日期
		t:时间
		uscore:积分
		tp:(0:获取/1支付)
		gw:(0:签到/1:购买商品/2:竞猜/3:竞猜奖励/4:捐献/5:积分抽奖/6:抽奖奖励/7:运动获取/8:参与众筹/9:众筹失败返还)
		name:商品名称/gw对应的值
		pic:商品图片
	}

	7.积分变化提交ucode,rs:积分增加量(减少时为负),rr:(0:签到/1:购买商品/2:竞猜/3:竞猜奖励/4:捐献/5:积分抽奖/6:抽奖奖励/7:运动获取/8:参与众筹/9:众筹失败返还)
	http://223.202.124.47:8003/health/userExercise?op=7&ucode=1&rs=1&rr=0&size
	返回值{
		s:1,
		cs:当前积分
	}
	8.签到记录(当月)ucode
	http://223.202.124.47:8003/health/userExercise?op=8&ucode=1
	返回值:{
		s:1,
		lxqd:连续签到天数
		qds:[1,2,3,4]签到日期
	}




4.商城 userShopping
	op:0:查看商城商品 ucode,gname(商品名,非必须),page页数,size每页条数
	http://223.202.124.47:8003/health/userShopping?op=0&ucode=1&gname=1&page=0&size=2
	返回值:gs:商品列表{
		gid:商品id
		gname:商品名
		gbrand:品牌
		gpic:商品图片地址
		gscore:商品所需积分
		gprice:商品价格
	}
	1:查看商品详细信息 ucode,gid商品id
	http://223.202.124.47:8003/health/userShopping?op=1&ucode=1&gid=1
	返回值:gid:商品id
		gname:商品名称
		gbrand:品牌
		gdesc:商品描述
		gpic:商品图片
		gscore:兑换所需积分
		gprice:价格
		gqty:库存
		gauxpics:其他图片[图1,图2,...]
		buys:近一月以卖出数量
	2:兑换商品 ucode,gid,pqty购买数量,dt取货方式(0自取/1快递),dpaddr收货人地址,dpname收货人姓名,dptel收货人电话,notes备注
	http://223.202.124.47:8003/health/userShopping?op=2&ucode=1&gid=1&pqty=1&dt=1&dpaddr=wh&dpname=zs&dptel=134&notes=dfsfgds
	返回值{
		s:1
		us:当前积分
	}
	
	s:8不是正式用户,未绑定市民卡,64抢购商品只能抢购一件(抢购活动才会出现,当前没有),61,不是上架商品,62:库存不足,63:用户积分不足
	
	3:接受奖品 ucode,upid赠送记录id,dt取货方式(0自取/1快递),dpaddr收货人地址,dpname收货人姓名,dptel收货人电话,notes备注
	http://223.202.124.47:8003/health/userShopping?op=3&ucode=1&upid=1&dt=1&dpaddr=wh&dpname=zs&dptel=134&notes=dfsfgds
	4:查看兑换列表 ucode,status状态(0待发货/1已发货/2已接收 非必须),page页数,size每页条数
	http://223.202.124.47:8003/health/userShopping?op=4&ucode=1&status=0&page=0&size=5
	返回值:ugs:兑换列表{
		upid:订单id
		gname:商品名
		gbrand:品牌
		gscore:商品积分
		gpic:商品图片
		bdate:兑换日期
		status:状态
		rname:收件人
		rphone:收件电话
		raddr:收件地址
		gid:订单编号
		gcompany:快递公司
		genum:运单号
		gtotal:购买积分
		qty:购买数量

	}
	5:查看领奖列表 ucode,status奖品状态(0新奖品/1用户接受/2已发货/3已接收 非必须),page页数,size每页条数
	http://223.202.124.47:8003/health/userShopping?op=5&ucode=1&status=0&page=0&size=5
	返回值:ugs:奖品列表{
		upid:订单id
		gname:商品名
		gscore:商品积分
		gpic:商品图片
		bdate:兑换日期
		status:状态
		rname:收件人
		rphone:收件电话
		raddr:收件地址
		gid:订单编号
		gcompany:快递公司
		genum:运单号

	}
	
	6:商城首页 ucode
	http://223.202.124.47:8003/health/userShopping?op=6&ucode=1
	返回值{
		s:1,
		pics:[]轮播图片
		score:当前积分
		order:兑换商品数
		special:[{
			gid:商品id,
			gname:商品名,
			gbrand:品牌
			gscore:积分,
			gpic:图片,
			gprice:价格
			
		}]推荐商品,
		goods:[{
			gid:商品id,
			gname:商品名,
			gbrand:品牌
			gscore:积分,
			gpic:图片,
			gprice:价格
		}]其它商品
	}

5.反馈 userSubject
	op:0:提交用户反馈 ucode,fdb反馈意见
	http://223.202.124.47:8003/health/userSubject?op=0&ucode=1&fdb=hdusirf
	1:查看反馈 ucode,page页数,size每页条数
	http://223.202.124.47:8003/health/userSubject?op=2&ucode=1&page=0&size=5
	
	返回值:
	count:数量
	result:反馈列表{
		fdb:用户反馈
		rfdb:管理员回复
	}
6.各种活动 userCampaign
	op:1 查看运动绘 cid运动绘id,ucode
	http://223.202.124.47:8003/health/userCampaign?op=1&cid=1&ucode=1
	返回一个html页面
	
	op:4 查看积分抽奖记录 ucode,page页数,size每页条数
	http://223.202.124.47:8003/health/userCampaign?op=4&ucode=1&page=0&size=5
	返回值{
		s:1,
		count:数量
		h:[{
			lt:时间,
			score:积分,
			io:0:收入;1:支出
		}]抽奖记录
		get:获取积分
		use:消耗积分
	}
	
	6:查看为爱奔跑活动 ucode,cid活动id
	http://223.202.124.47:8003/health/userCampaign?op=6&cid=1&ucode=1
	返回值:{
		s:1,
		dqjf:以捐献积分
		lbtp:[],轮播图片
		cid:id,
		title:捐献目的..
		st:开始日期
		et:结束日期
		ts:目标积分
		jl:新闻链接
	}
	
	7:我的捐献记录 cid,ucode
	http://223.202.124.47:8003/health/userCampaign?op=7&cid=1&ucode=1
	返回值{
		s:1,
		jxjl:[{
			rt:时间,
			score:积分
		}],捐献记录
		jxl:总捐献积分
	}
	8:查看10条捐献记录cid,stamp(时间戳)
	http://223.202.124.47:8003/health/userCampaign?op=8&cid=1&stamp=22222222
	返回值{
		s:1,
		dl:[{
			un:昵称,
			ds:积分,
			rt:时间
		}]
	}
	
	9:捐赠积分 ucode,cid,score
	http://223.202.124.47:8003/health/userCampaign?op=9&cid=1&ucode=1&score=1
	返回值{
		s:1,
		uscore:用户剩余积分
	}
	
	
	11.我的积分众筹记录 ucode,tp(0:参与的;1:获奖的),page页数,size每页条数
	http://223.202.124.47:8003/health/userCampaign?op=11&ucode=1&tp=0&page=0&size=5
	返回值{
		s:1
		cid:id,
		title:名称,
		funddate:开始日期,
		enddate:结束日期,
		mainPic:图片,
		status:状态,1进行中/2成功/3失败
		score:参与积分,
		win:是否中奖
	}
	
	12:查看众筹 aid:众筹活动id
	http://223.202.124.47:8003/health/userCampaign?op=12&aid=1
	返回值{
		s:1,
		title:众筹名称,
		score:参与所需积分,
		fundTarget:目标积分,
		guize:参与规则,
		status:0未开始/1进行中/2已结束
		mainPic:图片
		currentScore:当前已筹集积分
		endDate:结束日期
		prigress:当前进度
		syrs:剩余人数
	}
	
	
	13:参与众筹 ucode,aid
	http://223.202.124.47:8003/health/userCampaign?op=13&aid=1&ucode=1
	返回值{
		s:1,
		uscore:当前积分
	}
	
	http://223.202.124.47:8003/health/gis/xhpage/betting.html 积分竞猜游戏
	
	s:60未开始,61已结束,62已经参与,63积分不足


返回值使用json格式
	s:结果,0未知错误/1成功/其它见各接口说明

