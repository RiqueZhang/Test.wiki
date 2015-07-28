# 云设备与云端通信SDK接口设计 #

**[张运奎](mailto:zhangyunkui@tp-link.net)**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[下载sdk](tar/deviceAPI.tar.gz)

TP-LINK TECHNOLOGIES CO., LTD<br>[http://www.tp-link.com.cn](http://www.tp-link.com.cn)<br>SouthBuilding, No.5 Keyuan Road, Central Zone Science & TechnologyPark, NanShan ShenZhen, P. R. China

----------

## 版本历史 ##

版本/状态|作者|起止日期|描述
----|----|----|----
V1.5|张运奎|2015-7-27|1. 增加动态链接库<br>2. 删除不必要提供的接口
V1.4|张运奎|2015-6-23|1. 修改云设备接口命名及调用方法
V1.3|张运奎|2015-5-25|1. 修改第三方json库为json-c-0.9
V1.2|张运奎|2015-5-22|1. 修改SDK接口排版
V1.1|张运奎|2015-5-21|1. 修改接口deviceConnect，去除回调方法<br>2. 增加虚接口responseXXX，需调用者实现<br>3. 修改SDK使用范例
V1.0|张运奎|2015-5-18|初创

## <span id="jump0.1">摘要</span> ##

本文档将作为《云设备与云端通信接口设计》设计文档的补充内容，将详细介绍和定义云设备在与云端交互的过程中的一些动态特性及相应的处理策略。同时为简化云设备处理业务，特将这些动态特性和相应的处理策略进行c语言版本的封装，提供Linux平台的SDK。

**关键字**：**云设备** **云端通信接口** **动态特性** **处理策略** **SDK**

## <span id="jump0.2">目录</span> ##

* [1 简介](#jump1)
* [2 链路管理部分](#jump2)
	* [2.1 建立链接](#jump2.1)
	* [2.2 重新建立链接](#jump2.2)
		* [2.2.1 重新建立链接时机](#jump2.2.1)
		* [2.2.2 重新建立链接流程](#jump2.2.2)
		* [2.2.3 重连时间间隔](#jump2.2.3)
		* [2.2.4 stopConnect重连策略](#jump2.2.4)
		* [2.2.5 用户请求触发的重连](#jump2.2.5)
	* [2.3 断开链接](#jump2.3)
	* [2.4 心跳包策略](#jump2.4)
* [3 业务逻辑部分](#jump3)
	* [3.1 收发数据的异常判断及处理](#jump3.1)
		* [3.1.1 发送数据](#jump3.1.1)
		* [3.1.2 收取数据](#jump3.1.2)
		* [3.1.3 对TCP FIN包的处理策略](#jump3.1.3)
	* [3.2 云设备超时相关机制](#jump3.2)
		* [3.2.1 超时判断策略](#jump3.2.1)
		* [3.2.2 超时处理策略](#jump3.2.2)
			* [3.2.2.1 默认超时处理策略](#jump3.2.2.1)
			* [3.2.2.2 heartBeat接口超时处理策略](#jump3.2.2.2)
			* [3.2.2.3 其他接口超时处理策略](#jump3.2.2.3)
		* [3.2.3 三步握手过程超时判断策略](#jump3.2.3)
* [4 SDK接口说明](#jump4)
* [5 SDK接口定义](#jump5)
	* [5.1 云设备接口](#jump5.1)
		* [5.1.1 结构体](#jump5.1.1)
			* [5.1.1.1 device_t](#jump5.1.1.1)
			* [5.1.1.2 device_func](#jump5.1.1.2)
				* [5.1.1.2.1 cloud_response](#jump5.1.1.2.1)
				* <a href="#jump5.1.1.2.2">5.1.1.2.2 cloud_notify_event</a>
				* <a href="#jump5.1.1.2.3">5.1.1.2.3 cloud_request_get_device_info</a>
				* <a href="#jump5.1.1.2.4">5.1.1.2.4 cloud_request_get_fw_current_ver</a>
				* <a href="#jump5.1.1.2.5">5.1.1.2.5 cloud_request_unbind_device</a>
				* <a href="#jump5.1.1.2.6">5.1.1.2.6 cloud_request_set_alias</a>
				* <a href="#jump5.1.1.2.7">5.1.1.2.7 cloud_request_get_fw_download_progress</a>
				* <a href="#jump5.1.1.2.8">5.1.1.2.8 cloud_request_update_fw</a>
				* <a href="#jump5.1.1.2.9">5.1.1.2.9 cloud_request_get_wan_info</a>
				* <a href="#jump5.1.1.2.10">5.1.1.2.10 cloud_request_get_lan_info</a>
				* <a href="#jump5.1.1.2.11">5.1.1.2.11 cloud_request_get_wifi_basic</a>
				* <a href="#jump5.1.1.2.12">5.1.1.2.12 cloud_request_passthrough</a>
		* [5.1.2 云设备基础接口](#jump5.1.2)
			* [5.1.2.1 device_new](#jump5.1.2.1)
			* [5.1.2.2 device_destroy](#jump5.1.2.2)
			* [5.1.2.3 device_connect](#jump5.1.2.3)
			* [5.1.2.4 device_disconnect](#jump5.1.2.4)
			* <a href="#jump5.1.2.5">5.1.2.5 device_set_heartbeat_interval</a>
			* <a href="#jump5.1.2.6">5.1.2.6 device_set_request_response_timeout</a>
		* [5.1.3 云设备请求接口](#jump5.1.3)
			* <a href="#jump5.1.3.1">5.1.3.1 device_request_register</a>
			* <a href="#jump5.1.3.2">5.1.3.2 device_request_reset_cloud_password</a>
			* <a href="#jump5.1.3.3">5.1.3.3 device_request_get_cloud_account_status</a>
			* <a href="#jump5.1.3.4">5.1.3.4 device_request_bind_device</a>
			* <a href="#jump5.1.3.5">5.1.3.5 device_request_unbind_device</a>
			* <a href="#jump5.1.3.6">5.1.3.6 device_request_get_fw_list</a>
			* <a href="#jump5.1.3.7">5.1.3.7 device_request_push_fw_download_progress</a>
			* <a href="#jump5.1.3.8">5.1.3.8 device_request_get_reg_veri_code</a>
			* <a href="#jump5.1.3.9">5.1.3.9 device_request_get_reset_password_veri_code</a>
			* <a href="#jump5.1.3.10">5.1.3.10 device_request_check_reg_veri_code</a>
			* <a href="#jump5.1.3.11">5.1.3.11 device_request_check_reset_password_veri_code</a>
			* <a href="#jump5.1.3.12">5.1.3.12 device_request_modify_cloud_password</a>
			* <a href="#jump5.1.3.13">5.1.3.13 device_request_notify_event</a>
			* <a href="#jump5.1.3.14">5.1.3.14 device_request_push_plugin_list</a>
			* <a href="#jump5.1.3.15">5.1.3.15 device_request_get_can_update_plugins</a>
			* <a href="#jump5.1.3.16">5.1.3.16 device_request_get_not_installed_plugins</a>
			* <a href="#jump5.1.3.17">5.1.3.17 device_request_check_plugin_update</a>
			* <a href="#jump5.1.3.18">5.1.3.18 device_request_get_plugin_info</a>
			* <a href="#jump5.1.3.19">5.1.3.19 device_request_get_plugins</a>
	* [5.2 通用操作接口](#jump5.2)
		* [5.2.1 错误码接口](#jump5.2.1)
			* <a href="#jump5.2.1.1">5.2.1.1 error_code_t</a>
			* <a href="#jump5.2.1.2">5.2.1.2 error_code_get_msg</a>
		* [5.2.2 应答包接口](#jump5.2.2)
			* [5.2.2.1 response_t](#jump5.2.2.1)
			* [5.2.2.2 response_get](#jump5.2.2.2)
			* [5.2.2.3 response_put](#jump5.2.2.3)
			* [5.2.2.4 response_new](#jump5.2.2.4)
			* <a href="#jump5.2.2.5">5.2.2.5 response_new_with_error_code</a>
			* <a href="#jump5.2.2.6">5.2.2.6 response_new_with_result</a>
			* <a href="#jump5.2.2.7">5.2.2.7 response_set_err_code</a>
			* <a href="#jump5.2.2.8">5.2.2.8 response_get_err_code</a>
			* <a href="#jump5.2.2.9">5.2.2.9 response_set_err_msg</a>
			* <a href="#jump5.2.2.10">5.2.2.10 response_get_err_msg</a>
			* <a href="#jump5.2.2.11">5.2.2.11 response_set_result</a>
			* <a href="#jump5.2.2.12">5.2.2.12 response_get_result</a>
			* <a href="#jump5.2.2.13">5.2.2.13 response_get_from_json_object</a>
			* <a href="#jump5.2.2.14">5.2.2.14 response_to_json_object</a>
	* [5.3 第三方库](#jump5.3)
		* [5.3.1 库json-c](#jump5.3.1)
* [6 SDK使用方法](#jump6)
	* [6.1 目录结构](#jump6.1)
	* [6.2 编译与链接](#jump6.2)
		* [6.2.1 静态链接库](#jump6.2.1)
		* [6.2.2 动态链接库](#jump6.2.2)
	* [6.3 使用范例](#jump6.3)

## <span id="jump1">1 简介</span> ##

本文档将作为《云设备与云端通信接口设计》设计文档的补充内容，将详细介绍和定义云设备在与云端交互的过程中的一些动态特性及相应的处理策略。同时为简化云设备处理业务，特将这些动态特性和相应的处理策略进行c语言版本的封装，提供Linux平台的SDK。

本文将从链路管理和业务逻辑两个大方面进行介绍，最后介绍SDK接口定义与使用方法。

链路管理部分包含：

1.	与云端链接的相关策略，包括建立链接、重新建立链接和断开链接等。

业务逻辑部分包含：

1.	与收发数据相关的策略，包括收发数据的过程中对异常情况的判断及处理；
2.	云设备超时处理机制介绍。

[回到目录](#jump0.2)

## <span id="jump2">2 链路管理部分</span> ##

本节将从云设备与云端建立链接、重新建立链接以及断开链接三个方面介绍云设备的处理策略。

[回到目录](#jump0.2)

### <span id="jump2.1">2.1 建立链接</span> ###

云设备在一开机即主动与云端建立链接，主要分三个阶段：建立TCP链接、建立SSL链接以及在SSL链接基础上的与云端三步握手，如图2-1所示：

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![2-1](images/2-1.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;图2-1 云设备与云端建立链接过程

其中：

1.	TCP链接使用标准的TCP链接建立流程。如果TCP建立过程中失败，将触发重连（详见下述[2.2](#jump2.2)节重新建立连接部分）。
2.	SSL链接使用标准的SSL链接建立流程，需注意在建立SSL链接时要开启对云端证书的验证及对云端域名的验证过程。如果SSL建立过程中失败，将触发重连。
3.	三步握手过程详见《云设备与云端通信接口设计》中对云设备与云端链路上的初始工作的描述。如果在三步握手过程中出现超时（超时判断策略详见下述[3.2.3](#jump3.2.3)节的三步握手过程超时判断策略），将触发重连。

[回到目录](#jump0.2)

### <span id="jump2.2">2.2 重新建立链接</span> ###

#### <span id="jump2.2.1">2.2.1 重新建立链接时机</span> ####

云设备重新建立链接的时机有以下几点：

1.	开机建立TCP链接或SSL链接失败。
2.	SSL链接建立完成后，如果在与云端交互的三次握手过程中发生超时（详见下述[3.2.3](#jump3.2.3)节的三步握手过程超时判断策略），则进入重连流程。
3.	在与云端链接正式建立后，默认的重连策略是：**用户**触发操作连续超时<strong>两次</strong>或<strong>非用户</strong>触发操作连续超时**三次**则触发重连机制。（详见下述[3.2](#jump3.2)节的超时机制）。且这里的计数是针对单个操作进行计数，不对所有操作进行计数。
4.	每个设备到云端方向的请求，在特定的调用环境中可以选择私有超时处理策略，私有策略优先于默认策略执行，在该策略执行后可选择继续执行默认处理策略或者是跳过；这个机制是为了方便后续业务逻辑定制，目前仅有握手阶段的心跳包采取了私有策略，其他情况下的请求都使用默认策略。
5.	发送数据失败（判断策略详见下述[3.1.1](#jump3.1.1)节的发送数据部分）。
6.	在收到云端的stopConnect事件后，将会按照stopConnect的重连策略进行重连（详见下述[2.2.4](#jump2.2.4)节）。

[回到目录](#jump0.2)

#### <span id="jump2.2.2">2.2.2 重新建立链接流程</span> ####

重新建立链接流程如图2-2所示：

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![2-2](images/2-2.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;图2-2 云设备重新建立链接流程

在重新建立链接时，首先释放当前的链接，然后不断的尝试建立连接，如果失败则等待一定时间(详见下述[2.2.3](#jump2.2.3)重连时间间隔部分)，然后再次重复重连动作，直到成功。

[回到目录](#jump0.2)

#### <span id="jump2.2.3">2.2.3 重连时间间隔</span> ####

重连的时间间隔从**1s**开始，以指数回退的方式逐渐递增等待的时间，**每次时间延长一倍** ；回退时长超过一定限度后，以固定时间间隔进行重试。这个时间间隔应该大于心跳包间隔（15min，即900s）；但不宜过长，应该保证在网络恢复以后，在不给云端带来过大压力的前提下尽快重新建立云连接。由于回退是以2为底数的，为了处理方便我们约定为2的10次方即**1024s**，即超过900s的最小间隔。

如果用户手动发起请求，则立刻进行单次链接请求；如果本次请求失败，则提醒用户，不进行重连，等待下次自动重连。

[回到目录](#jump0.2)

#### <span id="jump2.2.4">2.2.4 stopConnect重连策略</span> ####

在云设备收到云端的stopConnect事件后，等待reconnectTime时间后，进入重连流程。

[回到目录](#jump0.2)

#### <span id="jump2.2.5">2.2.5 用户请求触发的重连</span> ####

当与云端连接处于断开状态、且自动重连机制处于两次重试请求中间的等待期间，如果用户通过页面发起云服务请求，应该**立即发起连接**，使得用户的请求得到及时响应。该请求仅发送一次，失败后不会像自动重连循环一样进行指数回退、反复重试，而是直接提醒用户连接失败。如果用户请求发起时，自动重连正在进行中，则以当前这次连接结果通知用户。

这个机制的处理原则是：**用户的主动请求优先级高于后台服务**。

[回到目录](#jump0.2)

### <span id="jump2.3">2.3 断开链接</span> ###

云设备主动断开链接有以下两种情况：

1.	在每次重新建立链接前，会主动断开当前链接。
2.	在收到云端的illegalDevice报文后，会主动断开链接，且在本次上电运行过程中不再重连。同时向用户提示信息：“路由器设备信息异常，请联系TP-LINK技术支持4008863400处理。”并显示illegalType所表示的错误码。
3.	在客户端升级固件前，会断开链接，并在断开链接前使用closeConnection事件通知云端。

[回到目录](#jump0.2)

### <span id="jump2.4">2.4 心跳包策略</span> ###

1.	短链接模式下不启动；
2.	每次发包前会检查链路状态，当和云端没有成功建立链接的时候，不允许发送；
3.	正常的心跳包间隔是**15min**；
4.	正常的心跳包的超时不予以处理，请参照超时处理策略关于心跳包处理的章节[3.2.2.2](#jump3.2.2.2)；
5.	SSL链路建立成功、开始握手时主动发送一个心跳包，不处理其回包结果（即不影响请求超时计数，而由整个握手过程的定时监控来进行异常处理）。

[回到目录](#jump0.2)

## <span id="jump3">3 业务逻辑部分</span> ##

### <span id="jump3.1">3.1 收发数据的异常判断及处理</span> ###

#### <span id="jump3.1.1">3.1.1 发送数据</span> ####

发送数据异常有以下两种情况：

1.	发送数据接口返回错误（可能由SSL链路异常或底层链路异常等造成），此时将直接触发重连。
2.	如果TCP链接被云端单向断开（模仿Linux平台下的SIGPIPE信号机制）或者数据没有发送完毕，**重试两次**以上后重连，任意一次成功后退出并重新计数。

[回到目录](#jump0.2)

#### <span id="jump3.1.2">3.1.2 收取数据</span> ####

云设备收取数据发生异常时，也会进行重试收取，但不会导致发送数据或重连等操作，不会对云端造成影响，所以在这里不再详述。

[回到目录](#jump0.2)

#### <span id="jump3.1.3">3.1.3 对TCP FIN包的处理策略</span> ####

云设备对FIN包不进行特殊处理，也就是说收到FIN包不会直接触发云设备的重连操作；而是收到FIN包的时候数据无法正常发送后，等到再下次发送操作时，上层发包模块发现链路异常才会触发重连操作。

[回到目录](#jump0.2)

### <span id="jump3.2">3.2 云设备超时相关机制</span> ###

#### <span id="jump3.2.1">3.2.1 超时判断策略</span> ####

针对单个云操作，在每个云操作报文发出后，如果**5s**之内（协议要求）没有收到回复报文则认为该操作超时。

[回到目录](#jump0.2)

#### <span id="jump3.2.2">3.2.2 超时处理策略</span> ####

##### <span id="jump3.2.2.1">3.2.2.1 默认超时处理策略</span> #####

1.	请求源自用户，云设备在首个请求超时后，在web页面上提示用户请求超时；再次超时后提示用户网络有问题，请检查网络连接，同时进行链路重连。
2.	请求源自云设备自身的后台自动请求，则在单个请求连续三次请求超时后进行链路重连。

[回到目录](#jump0.2)

##### <span id="jump3.2.2.2">3.2.2.2 heartBeat接口超时处理策略</span> #####

1.	三步握手过程中的心跳包，超时后，尝试重新发送心跳请求，若第三次还超时，则进入重连机制，重建链路。
2.	周期性的心跳包，对云端的响应超时不进行处理，保持链路的连接状态将由其发送失败的情况触发。

[回到目录](#jump0.2)

##### <span id="jump3.2.2.3">3.2.2.3 其他接口超时处理策略</span> #####

其他接口（除heartBeat外的所有从设备端到云端端的接口）均使用默认超时处理策略。

[回到目录](#jump0.2)

#### <span id="jump3.2.3">3.2.3 三步握手过程超时判断策略</span> ####

heartBeat操作超时后会尝试三次重新发送，如果仍旧超时则进入重连机制；而收到正常回复或者错误回复都认为云端已经OK。

在收到heartbeat回复起，客户端期望在**5s**内收到getDeviceInfo请求；若getDeviceInfo操作等待超时，则进入重连机制。

在发送getDeviceInfo回复时，如果发送成功，客户端期望在**10s**内收到norifyEvent请求（包括了回复报文发送的5s和云端发送请求的5s），如果等待超时则进入重连机制；如果发送回复失败则会直接进入重连机制。

[回到目录](#jump0.2)

## <span id="jump4">4 SDK接口说明</span> ##

在《云设备与云端通信接口设计》设计文档中定义了云设备与云端之间通信使用的API，这些API按方向分为两类：

1.	云设备到云端的请求与应答；
2.	云端到云设备的请求与应答。

在本SDK接口中：

1.	云设备与云端之间的链路管理与策略配置，详见[5.1.2](#jump5.1.2)节；
2.	云设备到云端的请求与应答，通过以下方式完成：
	1. 调用者实现[5.1.1.2.1](#jump5.1.1.2.1)节云设备回调方法cloud_response；
	2. 调用者调用[5.1.3](#jump5.1.3)节云设备请求接口，获得相应消息ID；
	3. 在回调方法cloud_response中若消息ID匹配，则response_t* 即为相应应答数据结构。
3.	云端到云设备的请求与应答，通过以下方式完成：
	1. 调用者实现[5.1.1.2](#jump5.1.1.2)节云设备回调方法cloud_request_XXX系列方法；
	2. SDK在接收到云端的请求时，触发调用这些接口；
	3. 调用者在相应接口实现中完成对云端请求的应答；
	4. SDK获得该方法的返回值，经过处理后应答云端。
4.	通用操作接口，定义了错误码、请求与应答数据结构与操作，以及其他操作；
5.	第三方库，本SDK所使用的JSON库为json-c-0.9。

![SDK接口架构图](images/gif_1.gif)

[回到目录](#jump0.2)

## <span id="jump5">5 SDK接口定义</span> ##

### <span id="jump5.1">5.1 云设备接口</span> ###

#### <span id="jump5.1.1">5.1.1 结构体</span> ####

##### <span id="jump5.1.1.1">5.1.1.1 device_t</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">云设备数据结构</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">typedef struct</span> device_t device_t;</pre></td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">创建：通过接口<a href="#jump5.1.2.1">device_new</a>创建<br>销毁：通过接口<a href="#jump5.1.2.2">device_destroy</a>销毁<br>使用：其他云设备接口的必要参数</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.1.2">5.1.1.2 device_func</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">云设备回调方法</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3">
<pre>
<span id="blue">typedef struct</span> device_func {
	<span id="blue">void</span> (*<a href="#jump5.1.1.2.1">cloud_response</a>)(<a href="#jump5.1.1.1">device_t</a>* device, <span id="blue">int</span> msg_id, <a href="#jump5.2.3.1">response_t</a>* response);
	<span id="blue">void</span> (*<a href="#jump5.1.1.2.2">cloud_notify_event</a>)(<a href="#jump5.1.1.1">device_t</a>* device, <span id="blue">const char</span>* event, json_object* attribute);
	<a href="#jump5.2.3.1">response_t</a>* (*<a href="#jump5.1.1.2.3">cloud_request_get_device_info</a>)(<a href="#jump5.1.1.1">device_t</a>* device);
	<a href="#jump5.2.3.1">response_t</a>* (*<a href="#jump5.1.1.2.4">cloud_request_get_fw_current_ver</a>)(<a href="#jump5.1.1.1">device_t</a>* device);
	<a href="#jump5.2.3.1">response_t</a>* (*<a href="#jump5.1.1.2.5">cloud_request_unbind_device</a>)(<a href="#jump5.1.1.1">device_t</a>* device, <span id="blue">const char</span>* device_id,
							<span id="blue">const char</span>* cloud_user_name);
	<a href="#jump5.2.3.1">response_t</a>* (*<a href="#jump5.1.1.2.6">cloud_request_set_alias</a>)(<a href="#jump5.1.1.1">device_t</a>* device, <span id="blue">const char</span>* alias);
	<a href="#jump5.2.3.1">response_t</a>* (*<a href="#jump5.1.1.2.7">cloud_request_get_fw_download_progress</a>)(<a href="#jump5.1.1.1">device_t</a>* device);
	<a href="#jump5.2.3.1">response_t</a>* (*<a href="#jump5.1.1.2.8">cloud_request_update_fw</a>)(<a href="#jump5.1.1.1">device_t</a>* device, constchar* fw_url);
	<a href="#jump5.2.3.1">response_t</a>* (*<a href="#jump5.1.1.2.9">cloud_request_get_wan_info</a>)(<a href="#jump5.1.1.1">device_t</a>* device);
	<a href="#jump5.2.3.1">response_t</a>* (*<a href="#jump5.1.1.2.10">cloud_request_get_lan_info</a>)(<a href="#jump5.1.1.1">device_t</a>* device);
	<a href="#jump5.2.3.1">response_t</a>* (*<a href="#jump5.1.1.2.11">cloud_request_get_wifi_basic</a>)(<a href="#jump5.1.1.1">device_t</a>* device, <span id="blue">int</span> wifi_band);
	<a href="#jump5.2.3.1">response_t</a>* (*<a href="#jump5.1.1.2.12">cloud_request_passthrough</a>)(<a href="#jump5.1.1.1">device_t</a>* device, <span id="blue">const char</span>* data);
} device_func;
</pre>
			</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">无</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

###### <span id="jump5.1.1.2.1">5.1.1.2.1 cloud_response</span> ######

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">云端应答回调</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">void</span> (*cloud_response)(device_t* device, <span id="blue">int</span> msg_id, response_t* response);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>msg_id</td>
			<td><span id="blue">int</span></td>
			<td>消息ID</td>
		</tr>
		<tr>
			<td>response</td>
			<td><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>云端应答数据结构</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">云端推送相应消息ID的应答结构，必须实现</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

###### <span id="jump5.1.1.2.2">5.1.1.2.2 cloud_notify_event</span> ######

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">事件通知回调</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">void</span> (*cloud_notify_event)(device_t* device, <span id="blue">const char</span>* event, json_object* attribute);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>event</td>
			<td><span id="blue">const char</span>*</td>
			<td>需要通知的事件</td>
		</tr>
		<tr>
			<td>attribute</td>
			<td>json_object*</td>
			<td>对应事件的属性，可为NULL</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">云端端推送消息的通用接口，event参数中可做更多扩展</td>
		</tr>
	</tbody>
</table>

event|attribute
----|----
newFirmware：<br>云端推送用新的可用软件|{“fwUpdateType”:0}<br>fwUpdateType默认为1<br>fwUpdateType为0的时候，表示该固件强制升级，不需要用户介入，具体策略由设备端决定
legalDevice：<br>设备合法性验证成功|无
illegalDevice：<br>设备接收到此信息，表示云端禁止该设备接入云；<br>云端确认设备设备收到该事件后，会主动断开与设备之间的连接。<br>调用该事件时机包含但不限于如下：设备验证失败、后台主动禁用此设备|{“illegalType”:1}<br>illegalType：用于描述设备验证不通过的原因：<br>1：生产数据中无此设备ID，设备验证不通过，设备是非法设备；<br>2：deviceId、Mac、hwId不匹配，设备验证不通过，设备是非法设备；<br>3：云端获取设备基本信息失败，包括获取不到信息，信息少；<br>4：同相同ID的设备同时在线，可能设备存在仿冒；<br>>=5：待定
stopConnect：<br>设备接收到此信息，表示云端暂时禁止该设备接入云|{“reconnectTime”:0,“reason”:1}<br>reconnTime：<br>路由器重新新发起连接的最少时间间隔，以秒为单位<br>设备需要在reconnTime后的任意时间才可发起连接reconnTime==0则由设备端决定重连时间间隔<br>reason：<br>用于描述设备被断开连接的原因：<br>1：默认，云端异常，暂时拒绝服务；<br>2：设备连续多次发送的数据包的magicNum或者length错误；<br>>=3：待定

[回到目录](#jump0.2)

###### <span id="jump5.1.1.2.3">5.1.1.2.3 cloud_request_get_device_info</span> ######

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">获取云设备基本信息</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* (*cloud_request_get_device_info)(device_t* device);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>云设备应答数据结构</td>
		</tr>
		<tr>
			<td rowspan="10">result</td>
			<td>deviceId</td>
			<td><span id="blue">char</span>*</td>
			<td>与机型无关、所有设备值唯一</td>
		</tr>
		<tr>
			<td>cloudUserName</td>
			<td><span id="blue">char</span>*</td>
			<td>绑定的云账号，未绑定置为空</td>
		</tr>
		<tr>
			<td>deviceName</td>
			<td><span id="blue">char</span>*</td>
			<td>设备名称</td>
		</tr>
		<tr>
			<td>alias</td>
			<td><span id="blue">char</span>*</td>
			<td>由用户自定义的设备名称；初始值取设备名称（deviceModel+ 空格 + deviceHwVer），如TL-WDR7500 3.0</td>
		</tr>
		<tr>
			<td>deviceMac</td>
			<td><span id="blue">char</span>*</td>
			<td>设备MAC地址（设备标贴显示的MAC，如：路由器是LAN MAC）</td>
		</tr>
		<tr>
			<td>hwId</td>
			<td><span id="blue">char</span>*</td>
			<td>机型硬件ID</td>
		</tr>
		<tr>
			<td>deviceModel</td>
			<td><span id="blue">char</span>*</td>
			<td>机型名称</td>
		</tr>
		<tr>
			<td>deviceHwVer</td>
			<td><span id="blue">char</span>*</td>
			<td>硬件版本</td>
		</tr>
		<tr>
			<td>fwId</td>
			<td><span id="blue">char</span>*</td>
			<td>设备当前的固件版本ID</td>
		</tr>
		<tr>
			<td>fwVer</td>
			<td><span id="blue">char</span>*</td>
			<td>设备当前的固件版本</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">该回调方法为云设备与云端三步握手的第二步，必须实现</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

###### <span id="jump5.1.1.2.4">5.1.1.2.4 cloud_request_get_fw_current_ver</span> ######

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">获取云设备当前firmware版本</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* (*cloud_request_get_fw_current_ver)(device_t* device);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>云设备应答数据结构</td>
		</tr>
		<tr>
			<td rowspan="2">result</td>
			<td>fwId</td>
			<td><span id="blue">char</span>*</td>
			<td>设备当前的固件版本ID</td>
		</tr>
		<tr>
			<td>fwVer</td>
			<td><span id="blue">char</span>*</td>
			<td>设备当前的固件版本</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">无</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

###### <span id="jump5.1.1.2.5">5.1.1.2.5 cloud_request_unbind_device</span> ######

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">在云设备上解除绑定云账号</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* (*cloud_request_unbind_device)(device_t* device, <span id="blue">const char</span>* device_id, <span id="blue">const char</span>* cloud_user_name);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>device_id</td>
			<td><span id="blue">const char</span>*</td>
			<td>设备唯一ID</td>
		</tr>
		<tr>
			<td>cloud_user_name</td>
			<td><span id="blue">const char</span>*</td>
			<td>云账号</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>云设备应答数据结构</td>
		</tr>
		<tr>
			<td rowspan="1">result</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通知设备被解除绑定<br>该接口无论设备返回何种error code，云端都不处理<br>下次设备接入云端，调用<a href="#jump5.1.3.4">device_request_bind_device</a>（不带密码）时，云端会返回-20507</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

###### <span id="jump5.1.1.2.6">5.1.1.2.6 cloud_request_set_alias</span> ######

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">设置云设备别名</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* (*cloud_request_set_alias)(device_t* device, <span id="blue">const char</span>* alias);</pre></td>
		</tr>
		<tr>
			<td rowspan="2">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>alias</td>
			<td><span id="blue">const char</span>*</td>
			<td>用户自定义的设备名称</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>云设备应答数据结构</td>
		</tr>
		<tr>
			<td rowspan="1">result</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过App设置用户自定义设备名称</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

###### <span id="jump5.1.1.2.7">5.1.1.2.7 cloud_request_get_fw_download_progress</span> ######

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">获取下载进度</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* (*cloud_request_get_fw_download_progress)(device_t* device);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>云设备应答数据结构</td>
		</tr>
		<tr>
			<td rowspan="2">result</td>
			<td>status</td>
			<td><span id="blue">int</span></td>
			<td>0-失败，1-正在下载，<br>2-下载完成，3-未开始下载</td>
		</tr>
		<tr>
			<td>progress</td>
			<td><span id="blue">int</span></td>
			<td>下载进度的百分比（0-100之间）</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">仅当用户下载升级固件时使用<br>远程升级时，刷新下载进度时获取云设备的下载进度</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

###### <span id="jump5.1.1.2.8">5.1.1.2.8 cloud_request_update_fw</span> ######

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">远程软件升级</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* (*cloud_request_update_fw)(device_t* device, <span id="blue">const char</span>* fw_url);</pre></td>
		</tr>
		<tr>
			<td rowspan="2">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>fw_url</td>
			<td><span id="blue">const char</span>*</td>
			<td>待升级软件存放的URL<br>云设备会从此URL下载固件</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>云设备应答数据结构</td>
		</tr>
		<tr>
			<td rowspan="1">result</td>
			<td>updateTime</td>
			<td><span id="blue">int</span></td>
			<td>预估软件升级的时间，不包括下载过程<br>以秒为单位</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">仅当用户登录后使用<br>服务端下发软件升级指令</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

###### <span id="jump5.1.1.2.9">5.1.1.2.9 cloud_request_get_wan_info</span> ######

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">获取云设备WAN口信息</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* (*cloud_request_get_wan_info)(device_t* device);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>云设备应答数据结构</td>
		</tr>
		<tr>
			<td rowspan="6">result</td>
			<td>wanType</td>
			<td><span id="blue">int</span></td>
			<td>0-dynamic<br>1-static<br>2-pppoe<br>3-pppoe+dynamic<br>4-pppoe+static<br>5-pptp+dynamic<br>6-pptp+static<br>7-l2tp+dynamic<br>8-l2tp+static</td>
		</tr>
		<tr>
			<td>wanIp</td>
			<td><span id="blue">const char</span>*</td>
			<td>云设备WAN口IP</td>
		</tr>
		<tr>
			<td>wanMask</td>
			<td><span id="blue">const char</span>*</td>
			<td>掩码</td>
		</tr>
		<tr>
			<td>wanGateway</td>
			<td><span id="blue">const char</span>*</td>
			<td>网关</td>
		</tr>
		<tr>
			<td>dns1</td>
			<td><span id="blue">const char</span>*</td>
			<td>主DNS</td>
		</tr>
		<tr>
			<td>dns2</td>
			<td><span id="blue">const char</span>*</td>
			<td>备用DNS</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">无</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

###### <span id="jump5.1.1.2.10">5.1.1.2.10 cloud_request_get_lan_info</span> ######

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">获取云设备LAN口信息</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* (*cloud_request_get_lan_info)(device_t* device);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>云设备应答数据结构</td>
		</tr>
		<tr>
			<td rowspan="2">result</td>
			<td>lanIp</td>
			<td><span id="blue">const char</span>*</td>
			<td>云设备LAN口IP</td>
		</tr>
		<tr>
			<td>lanMac</td>
			<td><span id="blue">const char</span>*</td>
			<td>云设备LAN口MAC</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">无</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

###### <span id="jump5.1.1.2.11">5.1.1.2.11 cloud_request_get_wifi_basic</span> ######

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">获取云设备WiFi基本信息</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* (*cloud_request_get_wifi_basic)(device_t* device, <span id="blue">int</span> wifi_band);</pre></td>
		</tr>
		<tr>
			<td rowspan="2">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>wifi_band</td>
			<td><span id="blue">int</span></td>
			<td>WiFi频段参数：0-2.4G，1-5G</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>云设备应答数据结构</td>
		</tr>
		<tr>
			<td rowspan="4">result</td>
			<td>wifiState</td>
			<td><span id="blue">int</span></td>
			<td>0-关闭<br>1-开启</td>
		</tr>
		<tr>
			<td>wifiSsid</td>
			<td><span id="blue">const char</span>*</td>
			<td>SSID</td>
		</tr>
		<tr>
			<td>wifiSecType</td>
			<td><span id="blue">int</span></td>
			<td>0-无加密<br>1- WPA/WPA2-PSK<br>2- WPA/WPA2<br>3- WEP</td>
		</tr>
		<tr>
			<td>wifiKey</td>
			<td><span id="blue">const char</span>*</td>
			<td>WiFi密码（optional）</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">暂不关心WEP及WPA加密</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

###### <span id="jump5.1.1.2.12">5.1.1.2.12 cloud_request_passthrough</span> ######

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">透传类型接口</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* (*cloud_request_passthrough)(device_t* device, <span id="blue">const char</span>* data);</pre></td>
		</tr>
		<tr>
			<td rowspan="2">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>data</td>
			<td><span id="blue">const char</span>*</td>
			<td>透传的数据，可为JSON字符串</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>云设备应答数据结构</td>
		</tr>
		<tr>
			<td rowspan="1">result</td>
			<td>responseData</td>
			<td><span id="blue">const char</span>*</td>
			<td>设备响应透传数据的回复，可为JSON字符串</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">云端不需要关注requestData的内容，只做数据转发，目前主要实现针对App端实现的远程管理<br>注：requestData及responseData的数据内容请查看《设备配置接口设计》及《SLP平台交互接口设计》</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

#### <span id="jump5.1.2">5.1.2 云设备基础接口</span> ####

##### <span id="jump5.1.2.1">5.1.2.1 device_new</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">创建云设备数据结构</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>device_t* device_new(device_func* func);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>func</td>
			<td><a href="#jump5.1.1.2">device_func</a>*</td>
			<td>云设备回调方法</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>非NULL为成功，NULL为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">必须在本接口返回成功后，以下接口才可用</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.2.2">5.1.2.2 device_destroy</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">销毁云设备数据结构</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_destroy(device_t* device);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>0为成功，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">调用本接口后，以下接口均不可用</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.2.3">5.1.2.3 device_connect</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">建立SSL链接，并完成三步握手过程</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_connect(device_t* device, <span id="blue">const char</span>* host, <span id="blue">int</span> port);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>host</td>
			<td><span id="blue">const char</span>*</td>
			<td>云端主机地址</td>
		</tr>
		<tr>
			<td>port</td>
			<td><span id="blue">int</span></td>
			<td>云端主机端口</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>0为成功，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">无</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.2.4">5.1.2.4 device_disconnect</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">断开SSL链接</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_disconnect(device_t* device);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>0为成功，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">无</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.2.5">5.1.2.5 device_set_heartbeat_interval</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">设置云设备向云端发送心跳的时间间隔</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_set_heartbeat_interval(device_t* device, <span id="blue">int</span> second);</pre></td>
		</tr>
		<tr>
			<td rowspan="2">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>second</td>
			<td><span id="blue">int</span></td>
			<td>时间间隔，以秒为单位</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>0为成功，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">若不进行设置，则默认时间间隔为15分钟<br>SDK内自行向云端发送心跳</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.2.6">5.1.2.6 device_set_request_response_timeout</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">设置云设备向云端发送请求的超时时间</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_set_request_response_timeout(device_t* device, <span id="blue">int</span> millisecond);</pre></td>
		</tr>
		<tr>
			<td rowspan="2">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>millisecond</td>
			<td><span id="blue">int</span></td>
			<td>超时时间，以毫秒为单位</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>0为成功，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">若不进行设置，则默认超时时间为5秒</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

#### <span id="jump5.1.3">5.1.3 云设备请求接口</span> ####

##### <span id="jump5.1.3.1">5.1.3.1 device_request_register</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">云账号注册</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_register(device_t* device, <span id="blue">const char</span>* cloud_user_name, <span id="blue">const char</span>* cloud_password, 
				<span id="blue">const char</span>* veri_code, <span id="blue">int</span> account_type);</pre></td>
		</tr>
		<tr>
			<td rowspan="5">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>cloud_user_name</td>
			<td><span id="blue">const char</span>*</td>
			<td>云账号</td>
		</tr>
		<tr>
			<td>cloud_password</td>
			<td><span id="blue">const char</span>*</td>
			<td>密码</td>
		</tr>
		<tr>
			<td>veri_code</td>
			<td><span id="blue">const char</span>*</td>
			<td>验证码</td>
		</tr>
		<tr>
			<td>account_type</td>
			<td><span id="blue">int</span></td>
			<td>0-邮箱，1-手机号码</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="1">result</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td rowspan="9">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20200</td>
			<td colspan="2">邮箱地址格式错误</td>
		</tr>
		<tr>
			<td>-20201</td>
			<td colspan="2">电话号码格式错误</td>
		</tr>
		<tr>
			<td>-20610</td>
			<td colspan="2">账户类型错误</td>
		</tr>
		<tr>
			<td>-20604</td>
			<td colspan="2">账号既不是邮箱也不是手机</td>
		</tr>
		<tr>
			<td>-20603</td>
			<td colspan="2">账户已存在</td>
		</tr>
		<tr>
			<td>-20607</td>
			<td colspan="2">验证码错误</td>
		</tr>
		<tr>
			<td>-20506</td>
			<td colspan="2">该设备已经被绑定给其他账户</td>
		</tr>
		<tr>
			<td>-20676</td>
			<td colspan="2">验证码失效，需要重新获取（同一账号连续触发了3次错误的验证码验证，则该账号的验证码失效）</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.2">5.1.3.2 device_request_reset_cloud_password</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">重置云账号密码</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_reset_cloud_password(device_t* device, <span id="blue">const char</span>* cloud_user_name, <span id="blue">const char</span>* cloud_password,
					<span id="blue">const char</span>* veri_code, <span id="blue">int</span> account_type);</pre></td>
		</tr>
		<tr>
			<td rowspan="5">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>cloud_user_name</td>
			<td><span id="blue">const char</span>*</td>
			<td>云账号</td>
		</tr>
		<tr>
			<td>cloud_password</td>
			<td><span id="blue">const char</span>*</td>
			<td>密码</td>
		</tr>
		<tr>
			<td>veri_code</td>
			<td><span id="blue">const char</span>*</td>
			<td>验证码</td>
		</tr>
		<tr>
			<td>account_type</td>
			<td><span id="blue">int</span></td>
			<td>0-邮箱，1-手机号码</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="1">result</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td rowspan="9">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20200</td>
			<td colspan="2">邮箱地址格式错误</td>
		</tr>
		<tr>
			<td>-20201</td>
			<td colspan="2">电话号码格式错误</td>
		</tr>
		<tr>
			<td>-20610</td>
			<td colspan="2">账户类型错误</td>
		</tr>
		<tr>
			<td>-20604</td>
			<td colspan="2">账号既不是邮箱也不是手机</td>
		</tr>
		<tr>
			<td>-20600</td>
			<td colspan="2">账户不存在</td>
		</tr>
		<tr>
			<td>-20607</td>
			<td colspan="2">验证码错误</td>
		</tr>
		<tr>
			<td>-20506</td>
			<td colspan="2">该设备已经被绑定给其他账户</td>
		</tr>
		<tr>
			<td>-20676</td>
			<td colspan="2">验证码失效，需要重新获取（同一账号连续触发了3次错误的验证码验证，则该账号的验证码失效）</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.3">5.1.3.3 device_request_get_cloud_account_status</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">获取云账号状态</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_get_cloud_account_status(device_t* device, <span id="blue">const char</span>* cloud_user_name);</pre></td>
		</tr>
		<tr>
			<td rowspan="2">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>cloud_user_name</td>
			<td><span id="blue">const char</span>*</td>
			<td>云账号</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="1">result</td>
			<td>status</td>
			<td><span id="blue">int</span></td>
			<td>当前账户的状态<br>0-未注册账户，1-正常用户，2-被锁定用户</td>
		</tr>
		<tr>
			<td rowspan="3">code</td>
			<td>-20200</td>
			<td colspan="2">邮箱地址格式错误</td>
		</tr>
		<tr>
			<td>-20201</td>
			<td colspan="2">电话号码格式错误</td>
		</tr>
		<tr>
			<td>-20604</td>
			<td colspan="2">账号既不是邮箱又不是手机</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.4">5.1.3.4 device_request_bind_device</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">绑定云账号和设备（含登录）</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_bind_device(device_t* device, <span id="blue">const char</span>* device_id, <span id="blue">const char</span>* cloud_user_name, 
				<span id="blue">const char</span> * cloud_password);</pre></td>
		</tr>
		<tr>
			<td rowspan="4">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>device_id</td>
			<td><span id="blue">const char</span>*</td>
			<td>设备唯一ID</td>
		</tr>
		<tr>
			<td>cloud_user_name</td>
			<td><span id="blue">const char</span>*</td>
			<td>云账号</td>
		</tr>
		<tr>
			<td>cloud_password</td>
			<td><span id="blue">const char</span>*</td>
			<td>密码</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="1">result</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td rowspan="11">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20501</td>
			<td colspan="2">Device ID不存在，无该设备</td>
		</tr>
		<tr>
			<td>-20200</td>
			<td colspan="2">邮箱地址格式错误</td>
		</tr>
		<tr>
			<td>-20201</td>
			<td colspan="2">电话号码格式错误</td>
		</tr>
		<tr>
			<td>-20604</td>
			<td colspan="2">账号既不是邮箱又不是手机</td>
		</tr>
		<tr>
			<td>-20601</td>
			<td colspan="2">密码格式错误</td>
		</tr>
		<tr>
			<td>-20600</td>
			<td colspan="2">账户不存在</td>
		</tr>
		<tr>
			<td>-20601</td>
			<td colspan="2">账户名与密码不匹配</td>
		</tr>
		<tr>
			<td>-20506</td>
			<td colspan="2">该设备已经被绑定给其他账户</td>
		</tr>
		<tr>
			<td>-20507</td>
			<td colspan="2">该设备已经被APP端或者云端解除绑定（用于设备启动后的登录过程）</td>
		</tr>
		<tr>
			<td>-20661</td>
			<td colspan="2">账号被锁定，密码输入错误次数过多，账号被锁定2小时</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.5">5.1.3.5 device_request_unbind_device</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">在云设备上解除绑定云账号</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_unbind_device(device_t* device, <span id="blue">const char</span>* device_id, <span id="blue">const char</span>* cloud_user_name);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>device_id</td>
			<td><span id="blue">const char</span>*</td>
			<td>设备唯一ID</td>
		</tr>
		<tr>
			<td>cloud_user_name</td>
			<td><span id="blue">const char</span>*</td>
			<td>云账号</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="1">result</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td rowspan="6">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20501</td>
			<td colspan="2">Device ID不存在，无该设备</td>
		</tr>
		<tr>
			<td>-20200</td>
			<td colspan="2">邮箱地址格式错误</td>
		</tr>
		<tr>
			<td>-20201</td>
			<td colspan="2">电话号码格式错误</td>
		</tr>
		<tr>
			<td>-20604</td>
			<td colspan="2">账号既不是邮箱又不是手机</td>
		</tr>
		<tr>
			<td>-20600</td>
			<td colspan="2">账户不存在</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.6">5.1.3.6 device_request_get_fw_list</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">查询可用新firmware列表</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_get_fw_list(device_t* device, <span id="blue">const char</span>* fw_id, <span id="blue">const char</span>* hw_id);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>fw_id</td>
			<td><span id="blue">const char</span>*</td>
			<td>当前设备的fwId</td>
		</tr>
		<tr>
			<td>hw_id</td>
			<td><span id="blue">const char</span>*</td>
			<td>当前设备的hwId</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="1">result</td>
			<td>fwList</td>
			<td>json_object*</td>
			<td>Array</td>
		</tr>
		<tr>
			<td rowspan="7">fwList</td>
			<td>fwType</td>
			<td><span id="blue">int</span></td>
			<td>enum类型，定义待拓展<br>例如此版软件重要程度等，目前默认为0</td>
		</tr>
		<tr>
			<td>fwVer</td>
			<td><span id="blue">char</span>*</td>
			<td>软件版本</td>
		</tr>
		<tr>
			<td>fwReleaseDate</td>
			<td><span id="blue">char</span>*</td>
			<td>软件发布日期</td>
		</tr>
		<tr>
			<td>fwUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>可用软件下载地址</td>
		</tr>
		<tr>
			<td>fwReleaseLog</td>
			<td><span id="blue">char</span>*</td>
			<td>软件发布日志</td>
		</tr>
		<tr>
			<td>fwReleaseLogUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>完整日志连接地址（optional）</td>
		</tr>
		<tr>
			<td>fwLocation</td>
			<td><span id="blue">int</span></td>
			<td>适用范围（optional）<br>0-通用版（默认），1-henna河南的特制版（待定）</td>
		</tr>
		<tr>
			<td rowspan="4">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20504</td>
			<td colspan="2">硬件ID不存在</td>
		</tr>
		<tr>
			<td>-20505</td>
			<td colspan="2">固件ID不存在</td>
		</tr>
		<tr>
			<td>-20703</td>
			<td colspan="2">硬件ID及固件ID不匹配</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">响应结果为上述结构的一个数组，所以支持用户在多个release版本中选择<br>如果此列表为空，则认为设备当前已是最新版本<br>当云端收到此API请求时，需要获取当前云设备的版本，仅返回此版本之后的版本信息<br>fwReleaseLogUrl，当fwReleaseLog过长超出字数范围后，提供完整的ReleaseLog显示页面的链接<br>Array最大条目8条</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.7">5.1.3.7 device_request_push_fw_download_progress</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">云设备主动推送下载进度</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_push_fw_download_progress(device_t* device, <span id="blue">int</span> status, <span id="blue">int</span> progress);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>status</td>
			<td><span id="blue">int</span></td>
			<td>当前状态<br>0-失败，1-正在下载，2-下载完成</td>
		</tr>
		<tr>
			<td>progress</td>
			<td><span id="blue">int</span></td>
			<td>下载进度的百分比（0-100之间）</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*<br>云设备主动向服务端推送下载固件进度<br>正在下载时可不主动通知，下载失败或下载完成时需向server推送上报</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="1">result</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td rowspan="3">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20701</td>
			<td colspan="2">推送的下载状态错误</td>
		</tr>
		<tr>
			<td>-20702</td>
			<td colspan="2">推送的下载进度错误</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.8">5.1.3.8 device_request_get_reg_veri_code</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">获取注册验证码</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_get_reg_veri_code(device_t* device, <span id="blue">const char</span>* cloud_user_name, <span id="blue">int</span> account_type);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>cloud_user_name</td>
			<td><span id="blue">const char</span>*</td>
			<td>云账号</td>
		</tr>
		<tr>
			<td>account_type</td>
			<td><span id="blue">int</span></td>
			<td>0-邮箱，1-手机号码</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*<br>用户注册时，通过邮箱或者手机发送验证码给用户，以完成注册<br>验证码有效时间为1小时</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="1">result</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td rowspan="7">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20200</td>
			<td colspan="2">邮箱地址格式错误</td>
		</tr>
		<tr>
			<td>-20201</td>
			<td colspan="2">电话号码格式错误</td>
		</tr>
		<tr>
			<td>-20604</td>
			<td colspan="2">账号既不是邮箱又不是手机</td>
		</tr>
		<tr>
			<td>-20603</td>
			<td colspan="2">账户已存在</td>
		</tr>
		<tr>
			<td>-20610</td>
			<td colspan="2">账户类型错误</td>
		</tr>
		<tr>
			<td>-20662</td>
			<td colspan="2">设备被锁定，24小时内不能再发送验证码</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.9">5.1.3.9 device_request_get_reset_password_veri_code</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">获取重设密码的验证码</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_get_reset_password_veri_code(device_t* device, <span id="blue">const char</span>* cloud_user_name,
						<span id="blue">int</span> account_type);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>cloud_user_name</td>
			<td><span id="blue">const char</span>*</td>
			<td>云账号</td>
		</tr>
		<tr>
			<td>account_type</td>
			<td><span id="blue">int</span></td>
			<td>0-邮箱，1-手机号码</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*<br>用户忘记密码时，通过邮箱或者手机发送验证码给用户，以完成重新设置密码<br>验证码有效时间为1小时</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="1">result</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td rowspan="7">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20200</td>
			<td colspan="2">邮箱地址格式错误</td>
		</tr>
		<tr>
			<td>-20201</td>
			<td colspan="2">电话号码格式错误</td>
		</tr>
		<tr>
			<td>-20604</td>
			<td colspan="2">账号既不是邮箱又不是手机</td>
		</tr>
		<tr>
			<td>-20600</td>
			<td colspan="2">账户不存在</td>
		</tr>
		<tr>
			<td>-20610</td>
			<td colspan="2">账户类型错误</td>
		</tr>
		<tr>
			<td>-20662</td>
			<td colspan="2">设备被锁定，24小时内不能再发送验证码</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.10">5.1.3.10 device_request_check_reg_veri_code</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">检查注册验证码是否正确</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_check_reg_veri_code(device_t* device, <span id="blue">const char</span>* cloud_user_name, <span id="blue">const char</span>* veri_code);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>cloud_user_name</td>
			<td><span id="blue">const char</span>*</td>
			<td>云账号</td>
		</tr>
		<tr>
			<td>veri_code</td>
			<td><span id="blue">const char</span>*</td>
			<td>验证码</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*<br>在用户提交注册前，可先告诉用户验证码是否正确</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="1">result</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td rowspan="6">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20676</td>
			<td colspan="2">验证码失效，需要重新获取（同一账号连续触发了3次错误的验证码验证，则该账号的验证码失效）</td>
		</tr>
		<tr>
			<td>-20200</td>
			<td colspan="2">邮箱地址格式错误</td>
		</tr>
		<tr>
			<td>-20604</td>
			<td colspan="2">账号格式错误，既不是邮箱也不是手机号码</td>
		</tr>
		<tr>
			<td>-20201</td>
			<td colspan="2">电话号码格式错误</td>
		</tr>
		<tr>
			<td>-20607</td>
			<td colspan="2">验证码错误</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.11">5.1.3.11 device_request_check_reset_password_veri_code</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">检查重设密码的验证码是否正确</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_check_reset_password_veri_code(device_t* device, <span id="blue">const char</span>* cloud_user_name,
							<span id="blue">const char</span>* veri_code);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>cloud_user_name</td>
			<td><span id="blue">const char</span>*</td>
			<td>云账号</td>
		</tr>
		<tr>
			<td>veri_code</td>
			<td><span id="blue">const char</span>*</td>
			<td>验证码</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*<br>在用户提交重设密码前，可先告诉用户验证码是否正确</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="1">result</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td rowspan="6">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20200</td>
			<td colspan="2">邮箱地址格式错误</td>
		</tr>
		<tr>
			<td>-20201</td>
			<td colspan="2">电话号码格式错误</td>
		</tr>
		<tr>
			<td>-20604</td>
			<td colspan="2">账号既不是邮箱又不是手机</td>
		</tr>
		<tr>
			<td>-20676</td>
			<td colspan="2">验证码失效，需要重新获取（同一账号连续触发了3次错误的验证码验证，则该账号的验证码失效）</td>
		</tr>
		<tr>
			<td>-20607</td>
			<td colspan="2">验证码错误</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.12">5.1.3.12 device_request_modify_cloud_password</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">修改云账号密码</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_modify_cloud_password(device_t* device, <span id="blue">const char</span>* cloud_user_name,
						<span id="blue">const char</span>* old_cloud_password,
						<span id="blue">const char</span>* new_cloud_password);</pre></td>
		</tr>
		<tr>
			<td rowspan="4">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>cloud_user_name</td>
			<td><span id="blue">const char</span>*</td>
			<td>云账号</td>
		</tr>
		<tr>
			<td>old_cloud_password</td>
			<td><span id="blue">const char</span>*</td>
			<td>原云账号密码</td>
		</tr>
		<tr>
			<td>new_cloud_password</td>
			<td><span id="blue">const char</span>*</td>
			<td>新云账号密码</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="1">result</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td rowspan="9">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20200</td>
			<td colspan="2">邮箱地址格式错误</td>
		</tr>
		<tr>
			<td>-20201</td>
			<td colspan="2">电话号码格式错误</td>
		</tr>
		<tr>
			<td>-20604</td>
			<td colspan="2">账号既不是邮箱又不是手机</td>
		</tr>
		<tr>
			<td>-20615</td>
			<td colspan="2">原密码格式错误</td>
		</tr>
		<tr>
			<td>-20600</td>
			<td colspan="2">账户不存在</td>
		</tr>
		<tr>
			<td>-20601</td>
			<td colspan="2">账户名与密码不匹配</td>
		</tr>
		<tr>
			<td>-20616</td>
			<td colspan="2">新密码格式错误，包括长度不符合要求</td>
		</tr>
		<tr>
			<td>-20661</td>
			<td colspan="2">账户已锁定，密码输入错误次数过多，账号被锁定2小时</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.13">5.1.3.13 device_request_notify_event</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">事件通知</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_notify_event(device_t* device, <span id="blue">const char</span>* event, json_object* attribute);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>event</td>
			<td><span id="blue">const char</span>*</td>
			<td>需要通知的事件</td>
		</tr>
		<tr>
			<td>attribute</td>
			<td>json_object*</td>
			<td>对应事件的属性</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*<br>设备端推送消息的通用接口，event参数中可做更多扩展</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>event</th>
			<th>attribute</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>closeConnection：<br>云端推送用新的可用软件</td>
			<td>{“reason”:0}<br>reason(<span id="blue">int</span>)，设备断开连接的原因<br>0-默认，1-准备更新固件，2-更换拨号方式或重新拨号</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.14">5.1.3.14 device_request_push_plugin_list</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">云设备报告插件列表</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_push_plugin_list(device_t* device, <span id="blue">const char</span>* fw_id, json_object* pre_installed_list,
					json_object* manual_installed_list);</pre></td>
		</tr>
		<tr>
			<td rowspan="4">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>fw_id</td>
			<td><span id="blue">const char</span>*</td>
			<td>当前DUT上运行的Firmware ID</td>
		</tr>
		<tr>
			<td>pre_installed_list</td>
			<td>json_object*</td>
			<td>Array，预安装插件列表</td>
		</tr>
		<tr>
			<td>manual_installed_list</td>
			<td>json_object*</td>
			<td>Array，用户手动安装插件列表</td>
		</tr>
		<tr>
			<td rowspan="2">Item of<br>Array</td>
			<td>pluginId</td>
			<td><span id="blue">const char</span>*</td>
			<td>一个功能插件的唯一标识</td>
		</tr>
		<tr>
			<td>version</td>
			<td><span id="blue">const char</span>*</td>
			<td>版本号</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*<br>由云设备向云端提交已安装的功能插件列表的详细信息</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="4">result</td>
			<td>notInstalled</td>
			<td><span id="blue">int</span></td>
			<td>未安装的插件数量</td>
		</tr>
		<tr>
			<td>canUpdate</td>
			<td><span id="blue">int</span></td>
			<td>可升级的插件数量</td>
		</tr>
		<tr>
			<td>good</td>
			<td><span id="blue">int</span></td>
			<td>优秀插件数量</td>
		</tr>
		<tr>
			<td>excellent</td>
			<td><span id="blue">int</span></td>
			<td>精选插件数量</td>
		</tr>
		<tr>
			<td rowspan="7">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20902</td>
			<td colspan="2">plugin id not exist</td>
		</tr>
		<tr>
			<td>-20903</td>
			<td colspan="2">plugin version not exist</td>
		</tr>
		<tr>
			<td>-20904</td>
			<td colspan="2">preinstalled list size not right</td>
		</tr>
		<tr>
			<td>-20905</td>
			<td colspan="2">manual install list size not right</td>
		</tr>
		<tr>
			<td>-20906</td>
			<td colspan="2">list items are duplicate（pre_installed_list与manual_installed_list之间或者单个List内容有重复）</td>
		</tr>
		<tr>
			<td>-20907</td>
			<td colspan="2">上报的Plugin信息中有与设备FW及HW不匹配的情况</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">云端端根据该列表返回未安装和需要更新的插件列表<br>注意事项：<br>1.	已下架插件不会计入各相关数量中<br>2.	优秀插件和精选插件数量，指的是该设备所适配的插件数量，包括已安装与未安装的</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.15">5.1.3.15 device_request_get_can_update_plugins</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">云设备请求可更新插件信息</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_get_can_update_plugins(device_t* device, <span id="blue">int</span> index_start, <span id="blue">int</span> index_end);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>index_start</td>
			<td><span id="blue">int</span></td>
			<td>请求一批可更新插件的起始序号</td>
		</tr>
		<tr>
			<td>index_end</td>
			<td><span id="blue">int</span></td>
			<td>结束序号</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*<br>用于检查某一个Plugin的更新情况，返回当前可更新插件最新版本信息</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="2">result</td>
			<td>num</td>
			<td><span id="blue">int</span></td>
			<td>响应的可更新Plugin列表数量</td>
		</tr>
		<tr>
			<td>list</td>
			<td>json_object*</td>
			<td>Array，列表key值</td>
		</tr>
		<tr>
			<td rowspan="15">Item of<br>Array</td>
			<td>pluginId</td>
			<td><span id="blue">char</span>*</td>
			<td>一个功能插件的唯一标识</td>
		</tr>
		<tr>
			<td>name</td>
			<td><span id="blue">char</span>*</td>
			<td>名称</td>
		</tr>
		<tr>
			<td>version</td>
			<td><span id="blue">char</span>*</td>
			<td>版本号</td>
		</tr>
		<tr>
			<td>size</td>
			<td><span id="blue">char</span>*</td>
			<td>安装后占用flash体积（值为int）</td>
		</tr>
		<tr>
			<td>author</td>
			<td><span id="blue">char</span>*</td>
			<td>功能插件发布者</td>
		</tr>
		<tr>
			<td>tag</td>
			<td><span id="blue">char</span>*</td>
			<td>Plugin的标签</td>
		</tr>
		<tr>
			<td>updateLog</td>
			<td><span id="blue">char</span>*</td>
			<td>更新说明</td>
		</tr>
		<tr>
			<td>dataUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>安装包下载的URL</td>
		</tr>
		<tr>
			<td>webZipForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>手机端安装包URL</td>
		</tr>
		<tr>
			<td>descForWebUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>功能描述URL(用于web端)</td>
		</tr>
		<tr>
			<td>descForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>功能描述URL(用于app端)</td>
		</tr>
		<tr>
			<td>icoForWebUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>图标URL(用于web端)</td>
		</tr>
		<tr>
			<td>icoForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>图标URL(用于app端)</td>
		</tr>
		<tr>
			<td>releaseTime</td>
			<td><span id="blue">char</span>*</td>
			<td>发布时间</td>
		</tr>
		<tr>
			<td>components</td>
			<td><span id="blue">char</span>*</td>
			<td>该功能插件的组件</td>
		</tr>
		<tr>
			<td rowspan="2">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20901</td>
			<td colspan="2">参数逻辑错误index_start大于index_end</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.16">5.1.3.16 device_request_get_not_installed_plugins</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">云设备请求未安装插件信息</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_get_not_installed_plugins(device_t* device, <span id="blue">int</span> index_start, <span id="blue">int</span> index_end);</pre></td>
		</tr>
		<tr>
			<td rowspan="3">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>index_start</td>
			<td><span id="blue">int</span></td>
			<td>请求一批未安装插件的起始序号</td>
		</tr>
		<tr>
			<td>index_end</td>
			<td><span id="blue">int</span></td>
			<td>结束序号</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="2">result</td>
			<td>num</td>
			<td><span id="blue">int</span></td>
			<td>响应的可更新Plugin列表数量</td>
		</tr>
		<tr>
			<td>list</td>
			<td>json_object*</td>
			<td>Array，列表key值</td>
		</tr>
		<tr>
			<td rowspan="15">Item of<br>Array</td>
			<td>pluginId</td>
			<td><span id="blue">char</span>*</td>
			<td>一个功能插件的唯一标识</td>
		</tr>
		<tr>
			<td>name</td>
			<td><span id="blue">char</span>*</td>
			<td>名称</td>
		</tr>
		<tr>
			<td>version</td>
			<td><span id="blue">char</span>*</td>
			<td>版本号</td>
		</tr>
		<tr>
			<td>size</td>
			<td><span id="blue">char</span>*</td>
			<td>安装后占用flash体积（值为int）</td>
		</tr>
		<tr>
			<td>author</td>
			<td><span id="blue">char</span>*</td>
			<td>功能插件发布者</td>
		</tr>
		<tr>
			<td>tag</td>
			<td><span id="blue">char</span>*</td>
			<td>Plugin的标签</td>
		</tr>
		<tr>
			<td>updateLog</td>
			<td><span id="blue">char</span>*</td>
			<td>更新说明</td>
		</tr>
		<tr>
			<td>dataUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>安装包下载的URL</td>
		</tr>
		<tr>
			<td>webZipForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>手机端安装包URL</td>
		</tr>
		<tr>
			<td>descForWebUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>功能描述URL(用于web端)</td>
		</tr>
		<tr>
			<td>descForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>功能描述URL(用于app端)</td>
		</tr>
		<tr>
			<td>icoForWebUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>图标URL(用于web端)</td>
		</tr>
		<tr>
			<td>icoForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>图标URL(用于app端)</td>
		</tr>
		<tr>
			<td>releaseTime</td>
			<td><span id="blue">char</span>*</td>
			<td>发布时间</td>
		</tr>
		<tr>
			<td>components</td>
			<td><span id="blue">char</span>*</td>
			<td>该功能插件的组件</td>
		</tr>
		<tr>
			<td rowspan="2">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20901</td>
			<td colspan="2">参数逻辑错误index_start大于index_end</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.17">5.1.3.17 device_request_check_plugin_update</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">云设备请求某一个功能插件更新情况</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_check_plugin_update(device_t* device, <span id="blue">const char</span>* plugin_id, <span id="blue">const char</span>* version,
					<span id="blue">int</span> property);</pre></td>
		</tr>
		<tr>
			<td rowspan="4">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>plugin_id</td>
			<td><span id="blue">const char</span>*</td>
			<td>一个功能插件的唯一标识</td>
		</tr>
		<tr>
			<td>version</td>
			<td><span id="blue">const char</span>*</td>
			<td>版本号</td>
		</tr>
		<tr>
			<td>property</td>
			<td><span id="blue">int</span></td>
			<td>预装插件还是用户手动插件</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*<br>用于检查某一个Plugin的更新情况</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="17">result</td>
			<td>pluginId</td>
			<td><span id="blue">char</span>*</td>
			<td>一个功能插件的唯一标识</td>
		</tr>
		<tr>
			<td>status</td>
			<td><span id="blue">int</span></td>
			<td>该插件在云设备端应该显示的状态<br>1-已安装且可更新，2-已是最新</td>
		</tr>
		<tr>
			<td>name</td>
			<td><span id="blue">char</span>*</td>
			<td>名称</td>
		</tr>
		<tr>
			<td>version</td>
			<td><span id="blue">char</span>*</td>
			<td>版本号</td>
		</tr>
		<tr>
			<td>size</td>
			<td><span id="blue">char</span>*</td>
			<td>安装后占用flash体积（值为int）</td>
		</tr>
		<tr>
			<td>author</td>
			<td><span id="blue">char</span>*</td>
			<td>功能插件发布者</td>
		</tr>
		<tr>
			<td>tag</td>
			<td><span id="blue">char</span>*</td>
			<td>Plugin的标签</td>
		</tr>
		<tr>
			<td>updateLog</td>
			<td><span id="blue">char</span>*</td>
			<td>更新说明</td>
		</tr>
		<tr>
			<td>dataUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>安装包下载的URL</td>
		</tr>
		<tr>
			<td>webZipForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>手机端安装包URL</td>
		</tr>
		<tr>
			<td>descForWebUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>功能描述URL(用于web端)</td>
		</tr>
		<tr>
			<td>descForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>功能描述URL(用于app端)</td>
		</tr>
		<tr>
			<td>icoForWebUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>图标URL(用于web端)</td>
		</tr>
		<tr>
			<td>icoForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>图标URL(用于app端)</td>
		</tr>
		<tr>
			<td>releaseTime</td>
			<td><span id="blue">char</span>*</td>
			<td>发布时间</td>
		</tr>
		<tr>
			<td>components</td>
			<td><span id="blue">char</span>*</td>
			<td>该功能插件的组件</td>
		</tr>
		<tr>
			<td>onShelf</td>
			<td><span id="blue">int</span></td>
			<td>插件是否上架<br>0-已下架，1-已上架</td>
		</tr>
		<tr>
			<td rowspan="4">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20902</td>
			<td colspan="2">plugin id不存在</td>
		</tr>
		<tr>
			<td>-20903</td>
			<td colspan="2">plugin version不存在</td>
		</tr>
		<tr>
			<td>-20907</td>
			<td colspan="2">上报的Plugin信息中有与设备FW及HW不匹配的情况</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">当该系列插件已下架时，返回输入参数指定的插件版本信息，并status = 2，即告知设备，其所安装插件版本已为最新，不能再升级</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.18">5.1.3.18 device_request_get_plugin_info</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">云设备请求某一个功能插件更新情况</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_get_plugin_info(device_t* device, <span id="blue">const char</span>* plugin_id, <span id="blue">const char</span>* version, <span id="blue">int</span> property);</pre></td>
		</tr>
		<tr>
			<td rowspan="4">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>plugin_id</td>
			<td><span id="blue">const char</span>*</td>
			<td>一个功能插件的唯一标识</td>
		</tr>
		<tr>
			<td>version</td>
			<td><span id="blue">const char</span>*</td>
			<td>版本号</td>
		</tr>
		<tr>
			<td>property</td>
			<td><span id="blue">int</span></td>
			<td>预装插件还是用户手动插件</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*<br>用于获取某一个Plugin的完整信息</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="16">result</td>
			<td>pluginId</td>
			<td><span id="blue">char</span>*</td>
			<td>一个功能插件的唯一标识</td>
		</tr>
		<tr>
			<td>name</td>
			<td><span id="blue">char</span>*</td>
			<td>名称</td>
		</tr>
		<tr>
			<td>version</td>
			<td><span id="blue">char</span>*</td>
			<td>版本号</td>
		</tr>
		<tr>
			<td>size</td>
			<td><span id="blue">char</span>*</td>
			<td>安装后占用flash体积（值为int）</td>
		</tr>
		<tr>
			<td>author</td>
			<td><span id="blue">char</span>*</td>
			<td>功能插件发布者</td>
		</tr>
		<tr>
			<td>tag</td>
			<td><span id="blue">char</span>*</td>
			<td>Plugin的标签</td>
		</tr>
		<tr>
			<td>updateLog</td>
			<td><span id="blue">char</span>*</td>
			<td>更新说明</td>
		</tr>
		<tr>
			<td>dataUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>安装包下载的URL</td>
		</tr>
		<tr>
			<td>webZipForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>手机端安装包URL</td>
		</tr>
		<tr>
			<td>descForWebUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>功能描述URL(用于web端)</td>
		</tr>
		<tr>
			<td>descForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>功能描述URL(用于app端)</td>
		</tr>
		<tr>
			<td>icoForWebUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>图标URL(用于web端)</td>
		</tr>
		<tr>
			<td>icoForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>图标URL(用于app端)</td>
		</tr>
		<tr>
			<td>releaseTime</td>
			<td><span id="blue">char</span>*</td>
			<td>发布时间</td>
		</tr>
		<tr>
			<td>components</td>
			<td><span id="blue">char</span>*</td>
			<td>该功能插件的组件</td>
		</tr>
		<tr>
			<td>onShelf</td>
			<td><span id="blue">int</span></td>
			<td>插件是否上架<br>0-已下架，1-已上架</td>
		</tr>
		<tr>
			<td rowspan="4">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20902</td>
			<td colspan="2">plugin id不存在</td>
		</tr>
		<tr>
			<td>-20903</td>
			<td colspan="2">plugin version不存在</td>
		</tr>
		<tr>
			<td>-20907</td>
			<td colspan="2">上报的Plugin信息中有与设备FW及HW不匹配的情况</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.1.3.19">5.1.3.19 device_request_get_plugins</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">云设备按插件类型获取插件信息</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> device_request_get_plugins(device_t* device, <span id="blue">int</span> index_start, <span id="blue">int</span> index_end, <span id="blue">const char</span>* category);</pre></td>
		</tr>
		<tr>
			<td rowspan="4">参数</td>
			<td>device</td>
			<td><a href="#jump5.1.1.1">device_t</a>*</td>
			<td>云设备数据结构</td>
		</tr>
		<tr>
			<td>index_start</td>
			<td><span id="blue">int</span></td>
			<td>起始序号</td>
		</tr>
		<tr>
			<td>index_end</td>
			<td><span id="blue">int</span></td>
			<td>结束序号</td>
		</tr>
		<tr>
			<td>category</td>
			<td><span id="blue">const char</span>*</td>
			<td>插件类型（normal、good、excellent）</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>消息ID，负数为失败</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">通过回调方法<a href="#jump5.1.1.2.1">cloud_response</a>返回云端应答数据结构<a href="#jump5.2.3.1">response_t</a>*</td>
		</tr>
	</tbody>
</table>

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="2">result</td>
			<td>num</td>
			<td><span id="blue">int</span></td>
			<td>响应的可更新Plugin列表数量</td>
		</tr>
		<tr>
			<td>list</td>
			<td>json_object*</td>
			<td>Array，列表key值</td>
		</tr>
		<tr>
			<td rowspan="17">Item of<br>Array</td>
			<td>pluginId</td>
			<td><span id="blue">char</span>*</td>
			<td>一个功能插件的唯一标识</td>
		</tr>
		<tr>
			<td>name</td>
			<td><span id="blue">char</span>*</td>
			<td>名称</td>
		</tr>
		<tr>
			<td>version</td>
			<td><span id="blue">char</span>*</td>
			<td>版本号</td>
		</tr>
		<tr>
			<td>size</td>
			<td><span id="blue">char</span>*</td>
			<td>安装后占用flash体积（值为int）</td>
		</tr>
		<tr>
			<td>author</td>
			<td><span id="blue">char</span>*</td>
			<td>功能插件发布者</td>
		</tr>
		<tr>
			<td>tag</td>
			<td><span id="blue">char</span>*</td>
			<td>Plugin的标签</td>
		</tr>
		<tr>
			<td>updateLog</td>
			<td><span id="blue">char</span>*</td>
			<td>更新说明</td>
		</tr>
		<tr>
			<td>dataUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>安装包下载的URL</td>
		</tr>
		<tr>
			<td>webZipForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>手机端安装包URL</td>
		</tr>
		<tr>
			<td>descForWebUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>功能描述URL(用于web端)</td>
		</tr>
		<tr>
			<td>descForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>功能描述URL(用于app端)</td>
		</tr>
		<tr>
			<td>icoForWebUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>图标URL(用于web端)</td>
		</tr>
		<tr>
			<td>icoForAppUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>图标URL(用于app端)</td>
		</tr>
		<tr>
			<td>releaseTime</td>
			<td><span id="blue">char</span>*</td>
			<td>发布时间</td>
		</tr>
		<tr>
			<td>components</td>
			<td><span id="blue">char</span>*</td>
			<td>该功能插件的组件</td>
		</tr>
		<tr>
			<td>goodIcoUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>优秀插件的图标URL（optional）<br>（优秀插件才有此项）</td>
		</tr>
		<tr>
			<td>excellentImgUrl</td>
			<td><span id="blue">char</span>*</td>
			<td>精选插件的图标URL（optional）<br>（精选插件才有此项）</td>
		</tr>
		<tr>
			<td rowspan="2">code</td>
			<td>-20002</td>
			<td colspan="2">请求超时</td>
		</tr>
		<tr>
			<td>-20901</td>
			<td colspan="2">参数逻辑错误index_start大于index_end</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">不返回已下架插件的相关信息<br>若输入参数category为不存在的类型，则返回空列表</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

### <span id="jump5.2">5.2 通用操作接口</span> ###

#### <span id="jump5.2.1">5.2.1 错误码接口</span> ####

##### <span id="jump5.2.1.1">5.2.1.1 error_code_t</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">云设备数据结构</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3">
<pre>
<span id="blue">typedef enum</span> error_code_t{
	…
} error_code_t;
</pre>
</td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">云端返回的错误码信息，参见《云设备与云端通信接口设计》</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.1.2">5.2.1.2 error_code_get_msg</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">获取指定错误码的错误信息</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">char</span>* error_code_get_msg(error_code_t err_code);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>code</td>
			<td><a href="#jump5.2.1.1">error_code_t</a></td>
			<td>错误码</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">char</span>*</td>
			<td>不需要使用free释放内存</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

#### <span id="jump5.2.2">5.2.2 应答包接口</span> ####

##### <span id="jump5.2.2.1">5.2.2.1 response_t</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">应答包数据结构</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">typedef struct</span> response_t response_t;</pre></td>
		</tr>
		<tr>
			<td>备注</td>
			<td colspan="3">创建：通过接口<a href="#jump5.2.3.4">response_new</a>/response_new_with_XXX创建<br>销毁：通过接口<a href="#jump5.2.3.3">response_put</a>销毁</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.2.2">5.2.2.2 response_get</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">增加指定response_t的引用计数</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* response_get(response_t* response);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>response</td>
			<td><a href="#jump5.2.3.1">response_t</a>*</td>
			<td><a href="#jump5.2.3.1">response_t</a>实例</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>使用完成后，必须调用<a href="#jump5.2.3.3">response_put</a></td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.2.3">5.2.2.3 response_put</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">减少指定response_t的引用计数，当其为0时并释放相应内存</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">void</span> response_put(response_t* response);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>response</td>
			<td><a href="#jump5.2.3.1">response_t</a>*</td>
			<td><a href="#jump5.2.3.1">response_t</a>实例</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="3">无</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.2.4">5.2.2.4 response_new</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">创建response_t实例</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* response_new();</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td colspan="3">无</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>使用完成后，必须调用<a href="#jump5.2.3.3">response_put</a></td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.2.5">5.2.2.5 response_new_with_error_code</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">创建包含指定应答错误码的response_t实例</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* response_new_with_error_code(error_code_t err_code);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>err_code</td>
			<td>error_code_t</td>
			<td>应答错误码</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>使用完成后，必须调用<a href="#jump5.2.3.3">response_put</a></td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.2.6">5.2.2.6 response_new_with_result</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">创建包含指定应答结果的response_t实例</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* response_new_with_result(json_object* result);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>result</td>
			<td>json_object*</td>
			<td>应答结果</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>使用完成后，必须调用<a href="#jump5.2.3.3">response_put</a></td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.2.7">5.2.2.7 response_set_err_code</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">设置指定response_t实例的应答错误码</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> response_set_err_code(response_t* response, error_code_t err_code);</pre></td>
		</tr>
		<tr>
			<td rowspan="2">参数</td>
			<td>response</td>
			<td><a href="#jump5.2.3.1">response_t</a>*</td>
			<td><a href="#jump5.2.3.1">response_t</a>实例</td>
		</tr>
		<tr>
			<td>err_code</td>
			<td>error_code_t</td>
			<td>应答错误码</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>0为成功，负数为失败</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.2.8">5.2.2.8 response_get_err_code</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">获取指定response_t实例的应答错误码</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>error_code_t response_get_err_code(response_t* response);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>response</td>
			<td><a href="#jump5.2.3.1">response_t</a>*</td>
			<td><a href="#jump5.2.3.1">response_t</a>实例</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="3">error_code_t</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.2.9">5.2.2.9 response_set_err_msg</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">设置指定response_t实例的应答错误信息</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> response_set_err_msg(response_t* response, <span id="blue">const char</span>char</span>* msg);</pre></td>
		</tr>
		<tr>
			<td rowspan="2">参数</td>
			<td>response</td>
			<td><a href="#jump5.2.3.1">response_t</a>*</td>
			<td><a href="#jump5.2.3.1">response_t</a>实例</td>
		</tr>
		<tr>
			<td>msg</td>
			<td><span id="blue">const char</span>*</td>
			<td>应答错误信息</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>0为成功，负数为失败</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.2.10">5.2.2.10 response_get_err_msg</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">获取指定response_t实例的应答错误信息</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">char</span>* response_get_err_msg(response_t* response);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>response</td>
			<td><a href="#jump5.2.3.1">response_t</a>*</td>
			<td><a href="#jump5.2.3.1">response_t</a>实例</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">char</span>*</td>
			<td>不需要使用free释放内存</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.2.11">5.2.2.11 response_set_result</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">设置指定response_t实例的应答结果</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre><span id="blue">int</span> response_set_result(response_t* response, json_object* result);</pre></td>
		</tr>
		<tr>
			<td rowspan="2">参数</td>
			<td>response</td>
			<td><a href="#jump5.2.3.1">response_t</a>*</td>
			<td><a href="#jump5.2.3.1">response_t</a>实例</td>
		</tr>
		<tr>
			<td>result</td>
			<td>json_object*</td>
			<td>应答结果</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><span id="blue">int</span></td>
			<td>0为成功，负数为失败</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.2.12">5.2.2.12 response_get_result</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">获取指定response_t实例的应答结果</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>json_object* response_get_result(response_t* response);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>response</td>
			<td><a href="#jump5.2.3.1">response_t</a>*</td>
			<td><a href="#jump5.2.3.1">response_t</a>实例</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2">json_object*</td>
			<td>不需要调用json_object_put</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.2.13">5.2.2.13 response_get_from_json_object</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">通过指定的json_object实例，创建response_t实例</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>response_t* response_get_from_json_object(json_object* json);</pre></td>
		</tr>
		<tr>
			<td rowspan="1">参数</td>
			<td>json</td>
			<td>json_object*</td>
			<td>json_object实例</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2"><a href="#jump5.2.3.1">response_t</a>*</td>
			<td>使用完成后，必须调用<a href="#jump5.2.3.3">response_put</a></td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

##### <span id="jump5.2.2.14">5.2.2.14 response_to_json_object</span> #####

<table>
	<thead>
		<tr>
			<th>名称</th>
			<th colspan="3">内容</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>功能</td>
			<td colspan="3">将指定消息ID和response_t实例，转换成json_object实例</td>
		</tr>
		<tr>
			<td>声明</td>
			<td colspan="3"><pre>json_object* response_to_json_object(<span id="blue">int</span> msg_id, response_t* response);</pre></td>
		</tr>
		<tr>
			<td rowspan="2">参数</td>
			<td>msg_id</td>
			<td><span id="blue">int</span></td>
			<td>消息ID</td>
		</tr>
		<tr>
			<td>response</td>
			<td><a href="#jump5.2.3.1">response_t</a>*</td>
			<td><a href="#jump5.2.3.1">response_t</a>实例</td>
		</tr>
		<tr>
			<td>返回</td>
			<td colspan="2">json_object*</td>
			<td>使用完成后，必须调用json_object_put</td>
		</tr>
	</tbody>
</table>

[回到目录](#jump0.2)

### <span id="jump5.3">5.3 第三方库</span> ###

#### <span id="jump5.3.1">5.3.1 库json-c</span> ####

json-c的使用方法，可参考[https://github.com/json-c/json-c](https://github.com/json-c/json-c)。

[回到目录](#jump0.2)

## <span id="jump6">6 SDK使用方法</span> ##

### <span id="jump6.1">6.1 目录结构</span> ###

本SDK的目录，主要分为头文件目录inc和库文件目录lib。

头文件目录inc，提供了本SDK所提供的接口文件，包括：

1.	json相关宏定义，base.h；
2.	云设备操作接口，device.h；
3.	错误码定义，error_code.h；
4.	应答包接口，response.h。

库文件目录lib，提供了本SDK所提供的库文件，包括：

1.	静态链接库，libdeviceAPI.a；
2.	动态链接库，libdeviceAPI.so。

[回到目录](#jump0.2)

### <span id="jump6.2">6.2 编译与链接</span> ###

#### <span id="jump6.2.1">6.2.1 静态链接库</span> ####

在源码文件中引用device.h，再执行编译命令：

	gcc -g -lssl -lrt –lm -L/usr/local/lib/ –ljson -L../lib -ldeviceAPI *.c

其中，../lib为当前目录到库文件目录的相对目录，deviceAPI为静态链接库的库名。

[回到目录](#jump0.2)

#### <span id="jump6.2.2">6.2.2 动态链接库</span> ####

在源码文件中引用device.h，将libdeviceAPI.so移动到/usr/local/lib/，再执行编译命令：

	gcc -g -lssl -lrt –lm -L/usr/local/lib/ –ljson -ldeviceAPI *.c

其中，deviceAPI为静态链接库的库名。

[回到目录](#jump0.2)

### <span id="jump6.3">6.3 使用范例</span> ###

<pre>
#include &lt;stdlib.h&gt;
#include &lt;string.h&gt;
#include "../inc/device.h"

<span id="blue">static void</span> response(device_t* device, <span id="blue">int</span> msg_id, response_t* response);
<span id="blue">static void</span> notify_event(device_t* device, <span id="blue">const char</span>* event, json_object* attribute);
<span id="blue">static</span> response_t* get_device_info(device_t* device);
<span id="blue">static</span> response_t* get_fw_current_ver(device_t* device);
<span id="blue">static</span> response_t* unbind_device(device_t* device, <span id="blue">const char</span>* device_id, <span id="blue">const char</span>* cloud_user_name);
<span id="blue">static</span> response_t* set_alias(device_t* device, <span id="blue">const char</span>* alias);
<span id="blue">static</span> response_t* get_fw_download_progress(device_t* device);
<span id="blue">static</span> response_t* update_fw(device_t* device, <span id="blue">const char</span>* fw_url);
<span id="blue">static</span> response_t* get_wan_info(device_t* device);
<span id="blue">static</span> response_t* get_lan_info(device_t* device);
<span id="blue">static</span> response_t* get_wifi_basic(device_t* device, <span id="blue">int</span> wifi_band);
<span id="blue">static</span> response_t* passthrough(device_t* device, <span id="blue">const char</span>* data);

<span id="blue">int</span> main(<span id="blue">int</span> argc, <span id="blue">char</span>** argv)
{
	device_func func;
	func.cloud_response = response;
	func.cloud_notify_event = notify_event;
	func.cloud_request_get_device_info = get_device_info;
	func.cloud_request_get_fw_current_ver = get_fw_current_ver;
	func.cloud_request_unbind_device = unbind_device;
	func.cloud_request_set_alias = set_alias;
	func.cloud_request_get_fw_download_progress = get_fw_download_progress;
	func.cloud_request_update_fw = update_fw;
	func.cloud_request_get_wan_info = get_wan_info;
	func.cloud_request_get_lan_info = get_lan_info;
	func.cloud_request_get_wifi_basic = get_wifi_basic;
	func.cloud_request_passthrough = passthrough;

	device_t* device = device_new(&func);
	device_connect(device, "127.0.0.1", 50443);
	…
	device_disconnect(device);
	device_destroy(device);

	return 0;
}
</pre>

[回到目录](#jump0.2)