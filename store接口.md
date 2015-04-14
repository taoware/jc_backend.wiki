新建门店(post请求)  
http://vps1.taoware.com:8080/jc/store   
	例子:  
	{  
	"storeName":"上海教育超市",  
	"summary":"这里是副标题这里是副标题",  
	"address":"上海市",   
	"province":"上海市",    
	"phone":"021-300666",  
	"introduction":"上海教育超市成立于1999年7月29日，系根据上海市委市府及市教委关于推进高校后勤社会化改革的指示精神由  上海高校后勤服务股份有限公司出资控股，复旦、交大同济、财大等高校后勤实体参股共同出资组建。上海教育超市是全国第一家立足教育市  场、面向医疗机构、机关团体等企事业单位的商业连锁企业，始终以办出规模、办出特色、办出效益为目标，以低成本运作为经营指导思想是  上海高校后勤社会化改革的一项标志性工程。",    
	"type":"slideshow"  
}   
查询所有门店(Get请求)   
http://vps1.taoware.com:8080/jc/store    
查询type为listshow(列表显示)的门店(Get请求)   
http://vps1.taoware.com:8080/jc/store?type=listshow   
查询type为slideshow (轮播显示)的门店(Get请求)   
http://vps1.taoware.com:8080/jc/store?type=slideshow   
根据id查找门店(Get请求)   
http://vps1.taoware.com:8080/jc/store/id/84   
根据province查找对应门店信息(Get请求)(本地通过,服务器未通过)   
http://vps1.taoware.com:8080/jc/store/province? province=江苏省    




