<!DOCTYPE html>
<html>

	<head>
		<meta charset="utf-8">
		<title></title>
		<meta name="viewport" content="width=device-width, initial-scale=1,maximum-scale=1,user-scalable=no">
		<meta name="apple-mobile-web-app-capable" content="yes">
		<meta name="apple-mobile-web-app-status-bar-style" content="black">

		<link rel="stylesheet" href="../css/mui.min.css">
		<link rel="stylesheet" type="text/css" href="../css/mui.picker.min.css" />
		<!--	<link rel="stylesheet" type="text/css" href="../css/app.css"/>-->
		<link href="../css/mui.poppicker.css" rel="stylesheet" />
		<link href="../css/iconfont.css" rel="stylesheet" />
		<script src="../js/mui.min.js"></script>
		<script src="../js/mui.picker.min.js"></script>
		<script src="../js/mui.poppicker_a.js"></script>
		<script src="../js/task.data.js" type="text/javascript" charset="utf-8"></script>

		<style>
			span {
				float: left;
				/*padding-top: 10px;*/
				/*padding-left: 5px;*/
			}
			
			.app-span {
				float: left;
				/*padding-top: 12px;*/
				padding-left: 5px;
				color: #000000;
			}
			
			.app-table-cell {
				/*display:block;*/
				/*padding-top: 11px;*/
				color: #000000;
			}
			
			.app-table-cell{
				margin-left: 19px;
				color: #007AFF;
				word-break:keep-all;
				white-space: nowrap;
				overflow: hidden;
				text-overflow: ellipsis;
				display:inline;
			}
			
			body {
				margin-left: 5px;
				margin-right: 5px;
			}
			
			input {
				color: #007AFF;
				/*vertical-align: bottom;*/
				vertical-align: -webkit-calc(5px);
			}
			
			.app-li {
				padding-top: 0px;
				padding-left: 12px;
				height: 40px;
			}
			
			.mui-input-row {
				padding-top: 8px;
			}
			
			.mui-input-inline {
				display: inline-block;
			}
		</style>
	</head>

	<body>
		<header class="mui-bar mui-bar-nav">
			<a id="back" class="mui-action-back mui-icon mui-icon-left-nav mui-pull-left"></a>
			<h1 id="title" class="mui-title">发布订单</h1>
		</header>

		<div class="mui-content">
			<div class="mui-table-view">
				<li class="mui-table-view-cell app-table-cell app-input">
				<a class="mui-navigate-right" id="addr" href="#address">
					<div class="app-table-cell">
						<span class="iconfont icon-dingwei" style="color: #4CD964;"></span>
						<span class="mui-pull-left app-span">服务地址</span>
					</div>
					
					<div class="app-table-cell">
							选择服务地址1111111111111111113333333332222sssssssss2...
					</div>
					</a>
				</li>
			</div>
			<div class="mui-table-view">
				<li class="mui-table-view-cell app-table-cell">
				<a class="mui-navigate-right " data-options='{}' id="time" href="#">
					<div class="app-table-cell">
						<span class="iconfont icon-time" style="color: #F0AD4E;"></span>
						<span class="mui-pull-left app-span">服务时间</span>
					</div>
					<div class="app-table-cell">
						选择日期时间 ...
					</div>
					</a>
				</li>
			</div>
			<div class="mui-table-view">
				<li class="mui-table-view-cell app-table-cell">
				<a class="mui-navigate-right " id="type" href="#">
					<div class="app-table-cell">
						<span class="iconfont icon-renwu" style="color: #DD524D;"></span>
						<span class="mui-pull-left app-span">任务类别</span>

					</div>
					<div class="app-table-cell">
						选择任务类别 ...
					</div>
					</a>
				</li>

			</div>

			<div class="mui-content-padded" style="margin: 0px;padding-top: 10px;">

				<div class="mui-input-group mui-table-view" style="padding-top: 5px;padding-bottom: 5px;">
					<!--<div style="display: inline-block;padding-top: 5px;">-->
					<li class="app-li">
						<div class="app-input" style="display: inline;">
							<div class="app-table-cell" style="display: inline-block;">
								<span class="iconfont icon-contacts"></span>
								<span class="mui-pull-left app-span">联系姓名</span>
							</div>

							<div class="mui-input-row app-table-cell mui-input-inline">
								<input type="text" id="contact" class="mui-input-clear" placeholder="联系人姓名">
							</div>
						</div>
					</li>

					<li class="app-li">
						<div style="display: inline;">
							<div class="app-table-cell" style="display: inline-block;">
								<span class="iconfont icon-jiagedangqian" style="color: #0062CC;"></span>
								<span class="mui-pull-left app-span">任务价格</span>
							</div>

							<div class="mui-input-row app-table-cell mui-input-inline">
								<input type="number" id="price" class="mui-input-clear" placeholder="任务价格">
							</div>
						</div>
					</li>

					<li class="app-li">
						<div style="display: inline;">
							<div class="app-table-cell" style="display: inline-block;">
								<span class="iconfont icon-mobile" style="color: #8A6DE9;"></span>
								<span class="mui-pull-left app-span">联系手机</span>
							</div>

							<div class="mui-input-row app-table-cell mui-input-inline">
								<input type="number" id="mobile" class="mui-input-clear" placeholder="输入手机">
							</div>
						</div>
					</li>

					<li class="app-li">
						<div style="display: inline;">
							<div class="app-table-cell" style="display: inline-block;">
								<span class="iconfont icon-tag" style="color: #FF5053;"></span>
								<span class="mui-pull-left app-span">任务标签</span>
							</div>

							<div class="mui-input-row app-table-cell mui-input-inline">
								<input type="text" id="tag" class="mui-input-clear" placeholder="输入不多于10字的标签">
							</div>
						</div>
					</li>

				</div>

				<div id="content" class="mui-input-row" style="margin-top:10px ;color:#DD524D;">
					<textarea id="textarea" rows="5" placeholder="内容说明"></textarea>
				</div>

				<div class="mui-content-padded">
					<button id='confirm' class="mui-btn mui-btn-block mui-btn-primary">确定</button>
				</div>
			</div>
		</div>
		<div id="address" class="mui-popover mui-popover-action mui-popover-bottom">
			<ul class="mui-table-view">
				<li class="mui-table-view-cell">
					<a href="#">拍照或录像</a>
				</li>
				<li class="mui-table-view-cell">
					<a href="#">选取现有的</a>
				</li>
			</ul>
			<ul class="mui-table-view">
				<li class="mui-table-view-cell">
					<a id="add_addr" href="#">增加地址</a>
				</li>

				<li class="mui-table-view-cell">
					<a href="#">取消</a>
				</li>
			</ul>
		</div>
		</div>
	</body>

	<script type="text/javascript">
		var glb = {};
		(function($, doc) {
			$.init({});
			$.plusReady(function() {
				var self = plus.webview.currentWebview();
				var parent = self.parent();
				mui('body').on('shown', '.mui-popover', function(e) {
					//console.log('shown', e.detail.id);//detail为当前popover元素
				});
				mui('body').on('hidden', '.mui-popover', function(e) {
					//console.log('hidden', e.detail.id);//detail为当前popover元素
				});
				//var info = document.getElementById("info");
				mui('body').on('tap', '.mui-popover-action li>a', function() {
					var a = this,
						parent;
					//根据点击按钮，反推当前是哪个actionsheet
					for (parent = a.parentNode; parent != document.body; parent = parent.parentNode) {
						//console.log(parent.innerHTML);
						if (parent.classList.contains('mui-popover-action')) {
							break;
						}
					}
					//关闭actionsheet
					mui('#' + parent.id).popover('toggle');
					var obj = doc.getElementById('addr');
					if (a.innerText != "取消" && a.innerText != "增加地址") {
						obj.innerText = a.innerHTML;
					}
					//add_addr = doc.getElementById('add_addr');
					if (a.innerText == "增加地址") {
						var addr_plus = $.openWindow({
							url: "add-address.html",
							id: "add-address",
							show: {
								aniShow: 'slide-in-right',
								duration: 200
							},
							waiting: {
								autoShow: false, //自动显示等待框
								title: '正在加载...', //等待对话框上显示的提示内容
							}
						});
					};
					//info.innerHTML = "你刚点击了\"" + a.innerHTML + "\"按钮";
				});
				var time = doc.getElementById('time');
				time.addEventListener('tap', function() {
					var optionsJson = this.getAttribute('data-options') || '{}';
					var options = JSON.parse(optionsJson);
					//var id = this.getAttribute('id');
					/*
					 * 首次显示时实例化组件
					 * 示例为了简洁，将 options 放在了按钮的 dom 上
					 * 也可以直接通过代码声明 optinos 用于实例化 DtPicker
					 */
					var picker = new $.DtPicker(options);
					picker.show(function(rs) {
						/*
						 * rs.value 拼合后的 value
						 * rs.text 拼合后的 text
						 * rs.y 年，可以通过 rs.y.vaue 和 rs.y.text 获取值和文本
						 * rs.m 月，用法同年
						 * rs.d 日，用法同年
						 * rs.h 时，用法同年
						 * rs.i 分（minutes 的第二个字母），用法同年
						 */
						time.innerText = rs.text;
						/* 
						 * 返回 false 可以阻止选择框的关闭
						 * return false;
						 */
						/*
						 * 释放组件资源，释放后将将不能再操作组件
						 * 通常情况下，不需要示放组件，new DtPicker(options) 后，可以一直使用。
						 * 当前示例，因为内容较多，如不进行资原释放，在某些设备上会较慢。
						 * 所以每次用完便立即调用 dispose 进行释放，下次用时再创建新实例。
						 */
						picker.dispose();
					});
				}, false);
				var type = doc.getElementById('type');
				var typePicker = new $.PopPicker({
					layer: 2
				});
				typePicker.setData(typeData);
				type.addEventListener("tap", function(event) {
					typePicker.show(function(items) {
						type.innerText = items[0].text + "-" + items[1].text;
						//返回 false 可以阻止选择框的关闭
						//return false;
					});
				}, false);
				window.addEventListener('setActive', function(e) {
					var id = self.id;
					var lng = e.detail.lng;
					var lat = e.detail.lat;
					var point = new plus.maps.Point(lng, lat);
					var obj = doc.getElementById("addr");
					plus.maps.Map.reverseGeocode(point, {}, function(event) {
						obj.innerText = event.address; // 转换后的地理位置
						alert("Address:" + address);
					}, function(e) {
						alert("Failed:" + JSON.stringify(e));
					});
					if (self.isVisible()) {
						parent.evalJS("setActive('" + id + "')");
					}
				});
			}); //plusready
		}(mui, document));
	</script>

</html>