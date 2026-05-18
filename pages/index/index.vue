<template>
	<view class="wrap">
		<view class="dev-area">

						<view class="dev-cart">
				<view class="">
					<view class="dev-name">人脸数量</view>
					<image class="dev-logoface" src='../../static/face.png' mode=""></image>
				</view>
				<view class="dev-data">{{face_num}} 个</view>
				<!-- <switch :checked="door" @change="ondoorSwitch" color="#6d6d6d"/> -->			
			</view>
			
			<view class="dev-cart">
				<view class="">
					<view class="dev-name">卡数量</view>
					<image class="dev-logoface" src='../../static/ICcard.png' mode=""></image>
				</view>
				<view class="dev-data">{{ic_num}} 个</view>
			</view>
			
			<view class="dev-cart">
				<view class="">
					<view class="dev-name">指纹数量</view>
					<image class="dev-logoface" src='../../static/finger.png' mode=""></image>
				</view>
				<view class="dev-data">{{finger_num}} 个</view>
			</view>
			
			<view class="dev-cart" @click="clicktemp">
					<image class="dev-logoface" src='../../static/temp_key.png' mode=""></image>
					<view class="dev-name1">临时密码</view>
			</view>
			
			<picker :range="option" name="school" :value="SelectValue" @change="checkKey">
				<view class="dev-cart">		
						<image class="dev-logoface" src='../../static/eye.png' mode=""></image>
						<view class="dev-name1">查看密码</view>
				</view>	
			</picker>
			
			
			
			<picker :range="option" name="school" :value="SelectValue" @change="pickerChange">
				<view class="dev-cart">		
						<image class="dev-logoface" src='../../static/change_key.png' mode=""></image>
						<view class="dev-name1">修改密码</view>
				</view>	
			</picker>
			
			<view class="dev-cart" @click="clickopen">
						<image class="dev-logo" src='../../static/door.png' mode=""></image>
						<view class="dev-name1">一键开门</view>	
			</view>
			
			<view class="dev-cart" @click="clickopen">
						<image class="dev-logo" :src="imgUrl" mode=""></image>
						<view class="dev-name1">在线状态</view>	
			</view>
			
			
		</view>
		
		<tui-keyboard :show="show" @close="closeKeyboard" @click="keyboardClick">
			 <view class="tui-digital-box">
				<view class="tui-keyboard-tips">请输入密码</view>
				<tui-keyboard-input :inputvalue="pwdArr"></tui-keyboard-input>
			 </view>
		</tui-keyboard>
		
		<view class="new-area">
			
		</view>
		
	</view>

</template>

<script>
	import tuiIcon from "@/tui-button.vue"
	const {
		createCommonToken
	} = require('@/key.js')
	const {
		onenetConfig
	} = require('@/config.js')
	
	export default {
		data() {
			return {
				temp: '', //初始值
				humi: '',//应设为空
				door: true,
				token: '',
				face_num:0,
				ic_num:0,
				finger_num:0,
				temp_key:[],
				master_key:[],
				door_key:[],
				option:["管理员密码","门禁密码"],//定义数组
				SelectValue:2,
				show: false,
				numberArr: [],
				//数组长度表示显示输入框的个数
				pwdArr: ["", "", "", "", "", ""],
				radius: false,
				imgUrl:'../../static/no_online.png'
				
			}
		},
		onLoad() {
			const params = {
				author_key: onenetConfig.authorKey,
				version: onenetConfig.version,
				user_id: onenetConfig.userId,

			}

			this.token = createCommonToken(params);
		},
		onShow() {
			this.interval1 = setInterval(() => {
			      this.fetchDevData();
			    }, 2000);
			// this.interval2 = setInterval(() => {
			//       this.fetchAnotherData();
			//     }, 5000);
	
		},
		methods: {
			fetchDevData() {//查询数据
				uni.request({
					url: 'https://iot-api.heclouds.com/thingmodel/query-device-property', //Onenet文档里面API的接口
					method: 'GET', //仅为示例，并非真实接口地址。
					data: {
						product_id: onenetConfig.productId,
						device_name: onenetConfig.deviceName
					},
					
					
					header: {
						'authorization': this.token //OneNET API的鉴权参数作为header的authorization参数存在
					},
					success: (res) => {
						
						//console.log(res);
						this.fetchstatus();
						this.door_key = JSON.parse(res.data.data[0].value);//把解析的值赋值给humi
						this.door = res.data.data[1].value;//把解析的值赋值给humi
						this.face_num = res.data.data[2].value;//把解析的值赋值给humi
						this.finger_num = res.data.data[3].value;
						this.humi = res.data.data[4].value;//把解析的值赋值给humi
						this.ic_num = res.data.data[5].value;//把解析的值赋值给humi
						this.master_key = JSON.parse(res.data.data[6].value);//把解析的值赋值给humi
						this.temp = res.data.data[7].value;//把解析的值赋值给humi
						this.temp_key = JSON.parse(res.data.data[8].value)
						//console.log(res.data.data[1].value)
						//console.log(typeof(res.data.data[1].value))
						}
				});
				
			},											
			fetchstatus() {//查询状态
				uni.request({
					url: 'https://iot-api.heclouds.com/device/detail', //Onenet文档里面API的接口
					method: 'GET', //仅为示例，并非真实接口地址。
					data: {
						product_id: onenetConfig.productId,
						device_name: onenetConfig.deviceName
					},
					
					
					header: {
						'authorization': this.token //OneNET API的鉴权参数作为header的authorization参数存在
					},
					success: (res) => {
						
						// console.log(res);
						if(res.data.data.status == 1)
						{
							this.imgUrl = '../../static/online.png'
							
						}else{
							this.imgUrl = '../../static/no_online.png'
						}
					}
				});
			
			},
			temp_key_change(){//下发指令
				uni.showLoading({
					title: '正在下发',
					mask: true
				})
				
				uni.request({
					url: 'https://iot-api.heclouds.com/thingmodel/set-device-property', //Onenet文档里面API的接口
					method: 'POST', //仅为示例，并非真实接口地址。
					data: {
						product_id: onenetConfig.productId,
						device_name: onenetConfig.deviceName,
						params: {	
							"temp_key": this.temp_key
							}
							
					},
					header: {
						'authorization': this.token //OneNET API的鉴权参数作为header的authorization参数存在
					},
					success: () => {
						uni.hideLoading()
						uni.showToast({
							title:"下发成功",
							icon:"success"
						})
						
					}
				});

			},
			master_key_change(){//下发指令
				uni.showLoading({
					title: '正在提交',
					mask: true
				})
				
				uni.request({
					url: 'https://iot-api.heclouds.com/thingmodel/set-device-property', //Onenet文档里面API的接口
					method: 'POST', //仅为示例，并非真实接口地址。
					data: {
						product_id: onenetConfig.productId,
						device_name: onenetConfig.deviceName,
						params: {	
							"master_key":this.master_key
							}
							
					},
					header: {
						'authorization': this.token //OneNET API的鉴权参数作为header的authorization参数存在
					},
					success: () => {
						uni.hideLoading()
						uni.showToast({
							title:"修改成功",
							icon:"success"
						})
					}
				});
			
			},
			door_key_change(){//下发指令
				uni.showLoading({
					title: '正在修改',
					mask: true
				})
				
				uni.request({
					url: 'https://iot-api.heclouds.com/thingmodel/set-device-property', //Onenet文档里面API的接口
					method: 'POST', //仅为示例，并非真实接口地址。
					data: {
						product_id: onenetConfig.productId,
						device_name: onenetConfig.deviceName,
						params: {	
							"door_key":this.door_key
							}
							
					},
					header: {
						'authorization': this.token //OneNET API的鉴权参数作为header的authorization参数存在
					},
					success: () => {
						uni.hideLoading()
						uni.showToast({
							title:"修改成功",
							icon:"success"
						})
					}
				});
			
			},
			ondoorSwitch(event) {//下发指令
				uni.showLoading({
					title: '正在开门',
					mask: true
				})
				uni.request({
					url: 'https://iot-api.heclouds.com/thingmodel/set-device-property', //Onenet文档里面API的接口
					method: 'POST', //仅为示例，并非真实接口地址。
					data: {
						product_id: onenetConfig.productId,
						device_name: onenetConfig.deviceName,
						params: {
							"door_state": true
							}	
					},
					header: {
						'authorization': this.token //OneNET API的鉴权参数作为header的authorization参数存在
					},
					success: () => {
						uni.hideLoading()
						uni.showToast({
							title:"门已开启",
							icon:"success"
						})
						
					}
				});

			},
			clicktemp(){
				uni.showModal({
					title:"确认生成临时密码",
					success:(res)=>{
						if(res.confirm == true)
						{
							console.log("yes")
							this.randomkey()
							this.temp_key_change()
							
						}else{
							console.log("no")
						}
					}
					
				})
				

			},
			randomkey(){
				let temp = ["","","","","",""]
				let display = ""
				for (var i = 0; i < 6; i++) {
					temp[i]=Math.round(Math.random()* 9 )
					display += temp[i]
				}
				this.temp_key = temp
				uni.showModal({
					title:"临时密码",
					content:display,
					showCancel:false
				})
			},
			checkKey(e){
				console.log(e)
				this.SelectValue=e.detail.value
				let display = ""
				if(this.SelectValue == 1)//门禁密码
				{
					for (var i = 0; i < 6; i++) {
					display += this.door_key[i]
					}
					uni.showModal({
						title:"门禁密码",
						showCancel:false,
						content:display
						
					})
				}else{
					for (var i = 0; i < 6; i++) {
					display += this.master_key[i]
					}
					uni.showModal({
						title:"管理员密码",
						showCancel:false,
						content:display
					})
				}
			},
			pickerChange(e){
				console.log(e)
				this.SelectValue=e.detail.value
				this.showKeyboard();
			},
			showKeyboard(index) {
				this.show = true
				console.log(this.show)
				
				
			},
			closeKeyboard: function() {
				this.show = false;
				this.numberArr = [];
				this.pwdArr = ["", "", "", "", "", ""];
				
			},
			getPwd: function() {
				//判断并取出密码
				if (this.numberArr.length === this.pwdArr.length) {
					
					
					if(this.SelectValue == 0)//门禁密码
					{
						
						this.master_key=this.numberArr
						this.master_key_change()	
					}else{
						this.door_key=this.numberArr
						this.door_key_change()
					}
					
					setTimeout(() => {
						let pwd = this.numberArr.join('')
						this.closeKeyboard();
						// this.tui.toast("您输入的密码为：" + pwd);
						uni.showToast({
							title:"您输入的密码为：" + pwd,
							icon:"none"
						})
						setTimeout(()=>{
							uni.hideLoading()
						},200)
						
					}, 800);
				}
			},
			keyboardClick: function(e) {
				let numberArr = this.numberArr;
				let pwdArr = this.pwdArr;
				let index = e.index;
				if (numberArr.length === pwdArr.length || index == undefined) {
					return;
				}
				if (index == 9) { //取消键
					this.closeKeyboard();
					return;
				} else if (index == 11) {
					//退格键
					let len = numberArr.length;
					if (len) {
						pwdArr.splice(len - 1, 1, "");
					} else {
						 pwdArr = ["", "", "", "", "", ""];
					}
					numberArr.pop()
				} else if (index == 10) {
					numberArr.push(0);
					pwdArr.splice(numberArr.length - 1, 1, "●");
				} else {
					numberArr.push(index + 1);
					console.log(numberArr.length)
					pwdArr.splice(numberArr.length - 1, 1, "●");
			
				}
				this.numberArr = numberArr;
				this.pwdArr = pwdArr;
				this.getPwd();
				
			},
			clickopen(){
				uni.showModal({
					title:"确认开门",
					success:(res)=>{
						if(res.confirm == true)
						{
							console.log("yes")
							this.ondoorSwitch()
							
						}else{
							console.log("no")
						}
					}
				})
			}
		}
	}
</script>

<style lang="scss">
	.wrap {
		//设置内边距
		padding: 30rpx;
		.dev-area {
			display: flex;
			justify-content: space-between;
			flex-wrap: wrap; //自动换行 
			.dev-cart {
				height: 150rpx;
				width: 320rpx; //设置间距
				border-radius: 30rpx; //设置圆弧
				margin-top: 30rpx; //
				display: flex;
				justify-content: space-around;
				align-items: center;
				box-shadow: 0 0 30rpx #ccc; //设置阴影
				.dev-name {
					font-size: 20rpx;
					color: #6d6d6d;
					text-align: center;
				}
				.dev-logo {
					width: 70rpx;
					height: 70rpx;
					margin-top: 12rpx;
				}
				.dev-logoface {
					width: 80rpx;
					height: 80rpx;
					margin-top: 5rpx;
					margin-left: 12rpx;
				}
				
				.dev-data {
					font-size: 50rpx;
					color: #6d6d6d;
				}
			}
			.dev-cart1 {
				height: 150rpx;
				width: 320rpx; //设置间距
				border-radius: 30rpx; //设置圆弧
				margin-top: 30rpx; //
				display: flex;
				justify-content: space-around;
				align-items: center;
				box-shadow: 0 0 30rpx #ccc; //设置阴影
				.dev-name1 {
					font-size: 30rpx;
					color: #6d6d6d;
					text-align: center;
				}
				.dev-logo1 {
					width: 70rpx;
					height: 70rpx;
					margin-top: 12rpx;
				}
				
				.dev-data1 {
					font-size: 50rpx;
					color: #6d6d6d;
				}
			}
		}
		.tui-keyboard-tips {
			width: 100%;
			height: 120rpx;
			line-height: 1;
			display: flex;
			align-items: center;
			justify-content: center;
			font-size: 30rpx;
			background: #fff;
			position: relative;
			color: #333;
			border: 0;
		}
		
		.tui-digital-box {
			background: #fff;
			padding-bottom: 50rpx;
			border: 0;
		}
		.new-area {
			display: flex;
			justify-content: center;
			flex-wrap: wrap; //自动换行 
			.temp_button{
				height: 150rpx;
				width: 400rpx; //设置间距
				border-radius: 30rpx; //设置圆弧
				margin-top: 30rpx; //
				display: flex;
				justify-content: center;
				align-items: center;
				box-shadow: 0 0 30rpx #ccc; //设置阴影
				.dev-name {
					font-size: 35rpx;
					color: #6d6d6d;
					text-align: center;
				}
				.dev-logo {
					width: 90rpx;
					height: 90rpx;
					margin-top: 12rpx;
					margin-right: 20rpx;
				}
				
			}
		}
	}
		

	

	



</style>
