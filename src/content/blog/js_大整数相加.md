---
title: "js 大整数相加"
description: "JavaScript大整数相加算法实现，解决数字精度限制问题，模拟手动加法运算过程"
pubDate: "Aug 17 2021"
heroImage: "/post_img.webp"
tags: ["javascript", "算法", "大整数"]
---

```javascript
<!DOCTYPE html>
<html>
<head>
	<title>SubBigNumber</title>
	<script type="text/javascript">
		//js大整数相加 使用字符串实现
		function subBigNumber(a,b){
			a = a.split('');
			b = b.split('');
			let res = '';
			let carry = 0;
			while(a.length || b.length || carry){
				carry += ~~a.pop() + ~~b.pop();
				res = (carry % 10) + res;
				carry = carry > 9
			}
			return res;
		}
		subBigNumber('989079879879798797898379023695826394267394345345','978236491123786451927649187235497125497112312431234')
	</script>
</head>
<body>

</body>
</html>
```
