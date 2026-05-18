<template>
	<view>
		<view class="box" @click="showKeyboard">
			<tui-toast ref="toast"></tui-toast>
		</view>
		<tui-keyboard :show="show" @close="closeKeyboard" @click="keyboardClick">
		 <view class="tui-digital-box">
		 	<view class="tui-keyboard-tips">请输入密码</view>
		 	<tui-keyboard-input :inputvalue="pwdArr"></tui-keyboard-input>
		 </view>
		</tui-keyboard>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				show: false,
				numberArr: [],
				//数组长度表示显示输入框的个数
				pwdArr: ["", "", "", "", "", ""],
				radius: false
			};
		},
		methods: {
			
		 	//调用此方法打开数字键盘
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
		 			uni.showLoading({
		 				title: '模拟提交...',
		 				mask: true
		 			})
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
				
		 	}
		 }
	}
</script>

<style lang="scss">
.box{
	width: 300rpx;
	height: 300rpx;
	background-color: deeppink;
}
/* 样式 */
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

</style>
