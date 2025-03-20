# 云书应用数据设计 v250303

基于OOA应用数据架构设计（不含图）

*SHIFT+TAB*



## ------文档版本变更记录------

- v250303

  - 现金结算时，需记录收取现金金额与找零金额
    - 修改 PayInfo ：新增cash_collect_amount、cash_change_amount
  - 供应商信息，增加最小起送金额
    - 修改 ProviderInfo  ：新增min_ship_amount
  - 门店库存，加入可扣至负数的支持
    - 修改 StoreStorage ：新增stock_quantity_limit

- v250212

  - 增加商品调价时，当允许自定义时，可选是否同步到所有门店
    - 修改 ProductListPriceAdjust ：新增is_store_sync
  - 钱包账户任务，增加冲正平账的金额变更类型
    - 修改 WalletAccountTask ：新增correct_type

- v1205

  - 新增供应商分类：供货商与商家
    - 修改 ProviderAudit ：新增商家分类，商家发货地址，支持发货类型等
    - 修改 ProviderInfo ：新增商家分类，商家发货地址，支持发货类型等
    - 修改 ProviderProduct  ：新增商家分类
    - 修改 ProviderProductList  ：新增商家分类
    - 修改 ProductListPrice 与 ProductListPriceAdjust   ：新增商家分类
  - 增加供货商代发业务 与 增加商品发货业务
    - 修改 ProviderProductList ：SKU增加是否支持供货商代发

    - 修改 PayInfo ：删除store_id，因同一支付订单可能不再需要与门店关联
    - 新增 ProviderOrderTask ，增加对应业务表
    - 修改 PackageInfo ，增加供应商分类、增加包裹类型与发货时效
    - 修改 OrderInfo，增加供应商分类
    - 修改 OrderProfit，增加供应商分类
  - 时间段价格，增加多种计算方式
    - 修改 StoreProductPeriodPrice 

  

  

  

[TOC]



## POS设备&客户端设备&账户管理

### PosDeviceInfo POS机设备信息	

| 字段           | 描述                              | 备注                                                         |
| -------------- | --------------------------------- | ------------------------------------------------------------ |
| id             |                                   |                                                              |
| device_type    | 设备类型                          | POS<br />ANDROID<br />IOS                                    |
| device_id      | 设备唯一标识                      | （POS机仅有）：android_id<br />（20位长度）                  |
| device_name    |                                   |                                                              |
| app_version    | app版本号                         |                                                              |
| is_auto_update | 是否强制自动更新                  | 1：TRUE（默认） 0：FALSE                                     |
| update_way     | 更新方式                          | HOT：热更新<br />COLD：冷更新（重装）<br />（IOS因需至appstore无需判断该字段） |
| enable_mark    | 启用禁用标识<br />ENABLE；DISABLE | （预留）                                                     |
| app_url        | app下载URL                        |                                                              |
|                |                                   |                                                              |
| create_userid  |                                   |                                                              |
| create_time    |                                   |                                                              |
| update_userid  |                                   |                                                              |
| update_time    |                                   |                                                              |



### PosAccountInfo POS机登陆账户信息

| 字段           | 描述         | 备注     |
| -------------- | ------------ | -------- |
| id             |              |          |
| login_accout   | 登陆账户     |          |
| login_password | 登陆密码     |          |
| store_id       |              |          |
| enable_mark    | 启用禁用标识 | （预留） |
|                |              |          |
| create_userid  |              |          |
| create_time    |              |          |
| update_userid  |              |          |
| update_time    |              |          |





## 终端用户

### CompanyInfo 终端企业信息表	

| 字段                  | 描述                                 | 备注 |
| --------------------- | ------------------------------------ | ---- |
| id                    |                                      |      |
| company_name          | 公司名称                             |      |
| company_abbr          | 公司简称                             |      |
| company_level         | 公司等级                             |      |
| contact_name          | 公司联系人                           |      |
| contact_phone         | 公司联系人手机                       |      |
|                       |                                      |      |
| enable_mark           | 是否启用标志<br />0:启用<br />1:禁用 |      |
| discount_rate_online  | 线上折扣率（如0.95）                 |      |
| discount_rate_offline | 线下折扣率（如0.95）                 |      |
|                       |                                      |      |
| currnet_headcount     | 当前人数                             |      |
| max_headcount         | 最大人数                             |      |
| invite_code_company   | 邀请码                               |      |



### CompanyRedeemCode 终端企业兑换（预留）

通过兑换码加入企业，不受到最大人数限制，但仍需累计当前人数

已加入企业无法再次兑换	

| 字段            | 描述         | 备注                                                         |
| --------------- | ------------ | ------------------------------------------------------------ |
| id              |              |                                                              |
| company_id      |              | CompanyInfo.Id                                               |
| redeem_code     | 兑换码       | 16位大写唯一兑换码                                           |
| redeem_status   | 兑换状态     | AVAILABLE：可兑换（默认）<br />REDEEMED：已兑换<br />EXPIRED：已失效 |
| consumer_id     | 兑换人       | ConsumerInfo.Id                                              |
|                 |              |                                                              |
| expiration_time | 兑换失效时间 | 为空则永不失效                                               |
|                 |              |                                                              |
|                 |              |                                                              |
| create_userid   |              |                                                              |
| create_time     |              |                                                              |
| update_userid   |              |                                                              |
| update_time     |              |                                                              |
|                 |              |                                                              |



### ConsumerInfo 终端用户信息表	

| 字段               | 描述                                      | 备注                           |
| ------------------ | ----------------------------------------- | ------------------------------ |
| consumer_id        |                                           |                                |
| system_user_id     |                                           |                                |
| user_name          |                                           |                                |
| password           |                                           |                                |
| last_password      | 上一次密码                                |                                |
| enable_mark        | 是否启用标志<br />0:启用<br />1:禁用      |                                |
| is_vip             | 是否高级会员                              |                                |
| vip_id             |                                           | ConsumerVipInfo.id             |
| vip_name           |                                           | ConsumerVipInfo.name           |
| vip_end_time       | 会员截止时间<br />（YYYY-MM-DD:HH:MM:SS） | ConsumerVipRecord.vip_end_time |
| vip_qrcode_url     | 会员二维码                                |                                |
|                    |                                           |                                |
| points             | 当前用户总积分                            |                                |
| gain_limit_perday  | 每日获取积分上限                          | 默认500                        |
| invite_code_own    | 邀请码                                    |                                |
| invite_code_source | 邀请人的邀请码                            |                                |
|                    |                                           |                                |
| company_id         |                                           | CompanyInfo.Id                 |



### ConsumerVipInfo 高级会员级别信息表	

| 字段                  | 描述                            | 备注 |
| --------------------- | ------------------------------- | ---- |
| id                    |                                 |      |
| vip_name              | 级别名称<br />如SVIP1或白金会员 |      |
|                       |                                 |      |
| discount_rate_online  | 线上折扣率（如0.95）            |      |
| discount_rate_offline | 线下折扣率（如0.95）            |      |
|                       |                                 |      |
| create_userid         |                                 |      |
| create_time           |                                 |      |
| update_userid         |                                 |      |
| update_time           |                                 |      |



### ConsumerVipRecord 高级会员变更记录	

| 字段                  | 描述                                      | 备注                                  |
| --------------------- | ----------------------------------------- | ------------------------------------- |
| id                    |                                           |                                       |
| consumer_id           |                                           |                                       |
| vip_id                |                                           | ConsumerVipInfo.id                    |
| vip_name              |                                           | ConsumerVipInfo.vip_name              |
| is_free               | 是否免费                                  |                                       |
| pay_status            | 支付状态                                  |                                       |
| pay_fee               | 支付费用                                  |                                       |
| pay_way               | 支付方式                                  |                                       |
| pay_time              | 支付时间                                  |                                       |
|                       |                                           |                                       |
| discount_rate_online  |                                           | ConsumerVipInfo.discount_rate_online  |
| discount_rate_offline |                                           | ConsumerVipInfo.discount_rate_offline |
| vip_start_time        | 会员开始时间<br />（YYYY-MM-DD:HH:MM:SS） |                                       |
| vip_end_time          | 会员截止时间<br />（YYYY-MM-DD:HH:MM:SS） | 若为无限期则为空                      |
|                       |                                           |                                       |
| create_userid         |                                           |                                       |
| create_time           |                                           |                                       |
| update_userid         |                                           |                                       |
| update_time           |                                           |                                       |



### ConsumerAddress 终端用户地址表	

| 字段           | 描述         | 备注 |
| -------------- | ------------ | ---- |
| id             |              |      |
| consumer_id    |              |      |
| province       | 省           | 编码 |
| city           | 市           | 编码 |
| district       | 区/县        | 编码 |
| address        | 详细地址     |      |
| longitude      | 地址经度     |      |
| latitude       | 地址纬度     |      |
| receiver_name  | 接收人姓名   |      |
| receiver_phone | 接收人电话   |      |
| is_recent      | 是否最近使用 |      |
| is_common      | 是否常用     |      |
| create_userid  |              |      |
| create_time    |              |      |
| update_userid  |              |      |
| update_time    |              |      |



### ConsumerPointsRecord 用户积分明细

| 字段                 | 描述                                                         | 备注                       |
| -------------------- | ------------------------------------------------------------ | -------------------------- |
| id                   |                                                              |                            |
| consumer_id          |                                                              |                            |
| points_type          | 积分变更类型——<br />GAIN：获得<br />USE：使用<br />EXCHANGE：兑换<br />CORRECT：修正 |                            |
| get_type             | 积分获取类型                                                 | ConsumerPointsGet.get_type |
|                      |                                                              |                            |
| current_points       | 本次发生积分                                                 | 正负值                     |
| current_reason       | 本次发生积分原因                                             |                            |
| last_total_points    | 上一次总积分                                                 |                            |
| current_total_points | 本次当前总积分                                               |                            |
|                      |                                                              |                            |
| order_id             |                                                              | OrderInfo.Id               |
| points_order_id      |                                                              | PointsOrderInfo.Id         |
| signin_record_id     |                                                              | ConsumerSigninRecord.Id    |
|                      |                                                              |                            |
| create_userid        |                                                              |                            |
| create_time          |                                                              |                            |
| update_userid        |                                                              |                            |
| update_time          |                                                              |                            |
|                      |                                                              |                            |



### ConsumerCollection 用户商品收藏

存储用户收藏的商品，每个终端用户限制50种商品。用户进入收藏调用接口，若门店不再供应则显示失效，提供用户一键删除所有失效的收藏。

| 字段            | 描述 | 备注 |
| --------------- | ---- | ---- |
| id              |      |      |
| consumer_id     |      |      |
| store_id        |      |      |
| product_list_id |      |      |
|                 |      |      |
| create_userid   |      |      |
| create_time     |      |      |
| update_userid   |      |      |
| update_time     |      |      |
|                 |      |      |



### ConsumerSigninRecord 用户签到明细

| 字段          | 描述                     | 备注                    |
| ------------- | ------------------------ | ----------------------- |
| id            |                          |                         |
| consumer_id   |                          |                         |
| signin_date   | 签到日期<br />YYYY-MM-DD |                         |
|               |                          |                         |
| record_id     |                          | ConsumerPointsRecord.Id |
|               |                          |                         |
| create_userid |                          |                         |
| create_time   |                          |                         |
| update_userid |                          |                         |
| update_time   |                          |                         |





### ConsumerPointsGet 用户积分获取设置

配置积分获取分值

| 字段          | 描述                                                         | 备注 |
| ------------- | ------------------------------------------------------------ | ---- |
| id            |                                                              |      |
| get_type      | 积分获取类型——<br />SIGN_IN：注册<br />CHECK_IN：签到<br />ORDER_CONFIRM：订单确定收货<br />PRODUCT_EVALUATE：商品评价 |      |
| points        | 获取分值                                                     |      |
|               |                                                              |      |
| create_userid |                                                              |      |
| create_time   |                                                              |      |
| update_userid |                                                              |      |
| update_time   |                                                              |      |
|               |                                                              |      |



### PointsGiftInfo 积分礼品信息

| 字段            | 描述                              | 备注         |
| --------------- | --------------------------------- | ------------ |
| id              |                                   |              |
| gift_name       |                                   |              |
| display_pics    | 橱窗展示图图片                    |              |
| listing_pics    | 礼品详情图片                      |              |
| description     | 礼品详情描述                      |              |
| enable_mark     | 启用禁用标识<br />ENABLE；DISABLE |              |
|                 |                                   |              |
| exchange_way    | 兑换方式<br />ONLINE<br />OFFLINE |              |
| points          | 所需积分                          |              |
| is_repeat       | 同一用户能否多次兑换              |              |
| storage         | 库存量                            |              |
|                 |                                   |              |
| exchange_qrcode | 兑换商品二维码                    | 跳转兑换页面 |
|                 |                                   |              |
| create_userid   |                                   |              |
| create_time     |                                   |              |
| update_userid   |                                   |              |
| update_time     |                                   |              |
| is_deleted      | 是否删除标识                      |              |



### PointsOrderInfo 积分订单信息

| 字段             | 描述                                                         | 备注                                      |
| ---------------- | ------------------------------------------------------------ | ----------------------------------------- |
| id               |                                                              |                                           |
| gift_info_id     |                                                              | GiftInfo.Id                               |
| order_status     | REDEEMED：已兑换（未领取）<br />RECEIVED：已领取<br />SHIPPED：已发货<br />CANCELED：已取消 | 已发货<br />（exchange_way为OFFLINE才有） |
|                  |                                                              |                                           |
| address          | 收货地址                                                     |                                           |
| receiver_name    | 接收人姓名                                                   |                                           |
| receiver_phone   | 接收人电话                                                   |                                           |
| logistic_com_no  | 快递公司编号                                                 | 对应字典编码                              |
| tracking_no      | 快递单号                                                     |                                           |
| mongo_route_id   | 快递单号轨迹                                                 |                                           |
| points_record_id |                                                              | ConsumerPointsRecord.Id                   |
|                  |                                                              |                                           |
| create_userid    |                                                              |                                           |
| create_time      |                                                              |                                           |
| update_userid    |                                                              |                                           |
| update_time      |                                                              |                                           |
|                  |                                                              |                                           |





## 代金券（原优惠卷）

哪些用户拥有哪些优惠卷，存于mongoDB

若有优惠卷过期，需通知mongoDB更新

### CouponInfo 优惠卷信息

| 字段              | 描述                                                         | 备注                                                         |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| id                |                                                              |                                                              |
| coupon_type       | 优惠卷类型                                                   | 会员优惠卷<br />门店优惠卷<br />其它优惠卷                   |
| discount_category | 优惠类目<br />PRODUCT_AMOUNT：商品价格<br />DELIVERY_FEE：配送费 | （扩展预留）<br />类目与类目可多选叠加使用<br />同类目不可多选 |
| coupon_way        | 优惠卷使用类型                                               | ALL：线上线下均可用<br />ONLINE：线上<br />OFFLINE：线下     |
| store_id          |                                                              |                                                              |
| coupon_name       | 优惠卷名称                                                   |                                                              |
| coupon_code       | 优惠卷兑换码                                                 |                                                              |
| is_visibility     | 是否显示                                                     |                                                              |
| coupon_status     | 优惠卷状态                                                   | 未激活<br />激活<br />过期（自动）<br />失效（手动）         |
|                   |                                                              |                                                              |
| discount_model    | 折扣模式                                                     | 折扣（%）<br />直减（元）                                    |
|                   |                                                              |                                                              |
| discount_amount   | 优惠卷折扣金额/比例                                          | 5.00 / 20%                                                   |
| condition_model   | 使用条件（不可变更）                                         | 商品数量<br />订单金额<br />配送费                           |
| condition_amount  | 使用条件数值                                                 | 100（即满100才可使用）                                       |
| expiry_start_date | 有效期开始时间                                               |                                                              |
| expiry_end_date   | 有效期开始时间                                               |                                                              |
| description       | 优惠卷描述                                                   |                                                              |
|                   |                                                              |                                                              |
| max_grant         | 发放数量限制MAX                                              | 如10000                                                      |
| current_grant     | 当前发放数量                                                 | 如1000                                                       |
| is_disposable     | 有效期内均允许领用一次<br />（1Td0F，default:TRUE）          |                                                              |
|                   |                                                              |                                                              |
| product_suit_type | 商品适用类型<br />ALL：全部商品<br />PART：部分商品          | 部分商品去查<br />CouponProductRelation                      |
| grant_device_limt | 领取设备类型限制                                             | 0：无限制（默认）<br />1：APPLET<br />2：ANDROID+IOS         |
|                   |                                                              |                                                              |
| create_userid     |                                                              |                                                              |
| create_time       |                                                              |                                                              |
| update_userid     |                                                              |                                                              |
| update_time       |                                                              |                                                              |



### CouponProductRelation 优惠卷商品关联信息

优惠卷与商品的关联关系为1对多，一张优惠卷可配置多个适用商品

| 字段            | 描述 | 备注 |
| --------------- | ---- | ---- |
| id              |      |      |
| coupon_id       |      |      |
| product_list_id |      |      |
|                 |      |      |
| create_userid   |      |      |
| create_time     |      |      |
| update_userid   |      |      |
| update_time     |      |      |



### CouponRecord 优惠卷使用记录

| 字段                   | 描述     | 备注                             |
| ---------------------- | -------- | -------------------------------- |
| id                     |          |                                  |
| coupon_id              |          |                                  |
| coupon_condition_model | 使用条件 | 商品数量<br />订单金额<br />邮费 |
| former_fee             | 原费用   |                                  |
| discount_fee           | 折扣费用 |                                  |
| consumer_id            |          |                                  |
| payinfo_id             |          | PayInfo.Id                       |
|                        |          |                                  |
| create_userid          |          |                                  |
| create_time            |          |                                  |
| update_userid          |          |                                  |
| update_time            |          |                                  |



## 现金抵扣券

哪些用户拥有哪些VoucherInfo，存于mongoDB

整体如优惠券类似

### VoucherInfo 现金抵扣券信息

| 字段              | 描述                   | 备注                                                     |
| ----------------- | ---------------------- | -------------------------------------------------------- |
| id                |                        |                                                          |
| voucher_type      | 现金抵扣券类型         | 1：无门槛<br />2：有门槛                                 |
|                   |                        |                                                          |
| voucher_way       | 抵扣卷使用类型         | ALL：线上线下均可用<br />ONLINE：线上<br />OFFLINE：线下 |
|                   |                        |                                                          |
| voucher_name      | 抵扣卷名称             |                                                          |
| voucher_code      | 抵扣卷兑换码           |                                                          |
| is_visibility     | 是否显示               |                                                          |
| voucher_status    | 优惠卷状态             | 未激活<br />激活<br />过期（自动）<br />失效（手动）     |
|                   |                        |                                                          |
| discount_model    | 抵扣模式               | 直减（元）                                               |
|                   |                        |                                                          |
| discount_amount   | 抵扣卷折扣金额         | 5.00                                                     |
| condition_amount  | 使用条件数值           | 可为空<br />100（即满100才可使用）                       |
| expiry_start_date | 有效期开始时间         |                                                          |
| expiry_end_date   | 有效期开始时间         |                                                          |
| description       | 抵扣券描述             |                                                          |
|                   |                        |                                                          |
| max_grant         | 发放数量限制MAX        | 如10000                                                  |
| current_grant     | 当前发放数量           | 如1000                                                   |
| is_disposable     | 有效期内均允许领用一次 | 1T0F，default:TRUE                                       |
|                   |                        |                                                          |
| grant_device_limt | 领取设备类型限制       | 0：无限制（默认）<br />1：APPLET<br />2：ANDROID+IOS     |
|                   |                        |                                                          |
| create_userid     |                        |                                                          |
| create_time       |                        |                                                          |
| update_userid     |                        |                                                          |
| update_time       |                        |                                                          |



### VoucherRecord 现金抵扣卷使用记录

| 字段          | 描述     | 备注       |
| ------------- | -------- | ---------- |
| id            |          |            |
| voucher_id    |          |            |
|               |          |            |
| former_fee    | 原费用   |            |
| discount_fee  | 折扣费用 |            |
| consumer_id   |          |            |
| payinfo_id    |          | PayInfo.Id |
|               |          |            |
| create_userid |          |            |
| create_time   |          |            |
| update_userid |          |            |
| update_time   |          |            |





## 活动管理

### EventsInfo 活动信息

| 字段                  | 描述                                                         | 备注       |
| --------------------- | ------------------------------------------------------------ | ---------- |
| id                    |                                                              |            |
| events_name           | 活动名称                                                     |            |
| events_type           | 活动类型<br />PLATFORM：平台活动<br />STORE：门店活动        |            |
| event_mode            | 活动模式<br />NORMAL：基础活动<br />FLASH：秒杀活动<br />GROUP：团购活动 |            |
| events_status         | 活动状态<br />未开始<br />进行中<br />已结束                 |            |
| start_day             | 活动开始日期                                                 | YYYY-MM-DD |
| end_day               | 活动开始日期                                                 | YYYY-MM-DD |
| start_time            | 活动开始时间                                                 | HH:MM:SS   |
| end_time              | 活动结束时间                                                 | HH:MM:SS   |
|                       |                                                              |            |
| events_describe       | 活动描述介绍                                                 |            |
| rules_describe        | 活动规则介绍                                                 |            |
|                       |                                                              |            |
| is_group              | 是否组团式活动                                               |            |
| group_limit           | 团购人数                                                     |            |
| events_product_banner | 活动商品横幅图片url                                          |            |
|                       |                                                              |            |
| create_userid         |                                                              |            |
| create_time           |                                                              |            |
| update_userid         |                                                              |            |
| update_time           |                                                              |            |
|                       |                                                              |            |



### EventsStoreRelation 活动门店关联信息

| 字段          | 描述 | 备注          |
| ------------- | ---- | ------------- |
| id            |      |               |
| events_id     |      | EventsInfo.Id |
| store_id      |      |               |
|               |      |               |
| create_userid |      |               |
| create_time   |      |               |
| update_userid |      |               |
| update_time   |      |               |
|               |      |               |



### EventsProductRelation 活动商品关联信息

对应商品仅允许参与一个活动

| 字段            | 描述                 | 备注                             |
| --------------- | -------------------- | -------------------------------- |
| id              |                      |                                  |
| events_id       |                      | EventsInfo.Id                    |
| product_list_id |                      |                                  |
| sort            | 商品活动排序         |                                  |
|                 |                      |                                  |
| events_price    | 活动销售价格（门店） |                                  |
| cost            | 商品成本             | 付款结算至供应商<br />（非必要） |
|                 |                      |                                  |
| events_storage  | 活动库存分配         | （最大销售量）                   |
| sold_storage    | 已售库存             |                                  |
| is_sold_out     | 售罄标识             |                                  |
| limit_per_user  | 每个用户限购数量     |                                  |
|                 |                      |                                  |
| create_userid   |                      |                                  |
| create_time     |                      |                                  |
| update_userid   |                      |                                  |
| update_time     |                      |                                  |
| delete_mark     | 删除标识             |                                  |



### ~~EventsUserRelation 活动参与人关联信息~~（预留）

预留用于团购或组团等形式活动的记录

| 字段               | 描述          | 备注                         |
| ------------------ | ------------- | ---------------------------- |
| id                 |               |                              |
| consumer_id        |               |                              |
| events_id          |               | EventsInfo.Id                |
|                    |               |                              |
| store_id           |               |                              |
| product_list_id    |               |                              |
| order_id           |               |                              |
|                    |               |                              |
| invite_consumer_id | 邀请人/建团人 |                              |
| group_number       | 组团号码      | 自增<br />作为组团的唯一调试 |
|                    |               |                              |
| create_userid      |               |                              |
| create_time        |               |                              |
| update_userid      |               |                              |
| update_time        |               |                              |
|                    |               |                              |





### EventsPriceTmpl 平台活动价格模板

修改此表，需记录并查看日志

| 字段            | 描述                 | 备注                             |
| --------------- | -------------------- | -------------------------------- |
| id              |                      |                                  |
| product_list_id |                      |                                  |
| events_id       | 活动ID               | EventsInfo.Id                    |
| events_price    | 活动销售价格（平台） |                                  |
|                 |                      |                                  |
| cost            | 商品成本             | 付款结算至供应商<br />（非必要） |
|                 |                      |                                  |
| sort            | 商品活动排序         |                                  |
|                 |                      |                                  |
| events_storage  | 活动库存分配         | 平台活动，非必填                 |
| sold_storage    | 已售库存             | 平台活动，非必填                 |
| is_sold_out     | 售罄标识             | 平台活动，非必填                 |
| limit_per_user  | 每个用户限购数量     |                                  |
|                 |                      |                                  |
| create_userid   |                      |                                  |
| create_time     |                      |                                  |
| update_userid   |                      |                                  |
| update_time     |                      |                                  |
|                 |                      |                                  |





## 供应商

### ProviderAudit 供应商审核信息

| 字段                       | 描述                                                         | 备注                                 |
| -------------------------- | ------------------------------------------------------------ | ------------------------------------ |
| id                         |                                                              |                                      |
| provider_name              | 供应商名称                                                   |                                      |
| provider_abbr              | 供应商简称                                                   |                                      |
| provider_model             | 供应商分类                                                   | SUPPLIER：供货商<br />MERCHANT：商家 |
| provider_type              | 供应商类型                                                   | 自营；加盟                           |
| provider_nature            | 供应商性质<br />COMPANY：企业/公司<br />INDIV_BUSSINESS：个体工商户<br />PERSONAL：个人<br />OTHER：其它 |                                      |
| audit_status               | 供应商审核状态<br />登记待审核（STEP1）：CHECK_IN_PENDING<br />登记审核成功（STEP1）：CHECK_IN_SUCCESS<br />登记审核失败（STEP1）：CHECK_IN_FAILURE<br />结算待审核（STEP2）：SETTLE_IN_PENDING<br />结算审核成功（STEP2）：SETTLE_IN_SUCCESS<br />结算审核失败（STEP2）：SETTLE_IN_FAILURE<br /> |                                      |
| audit_userid_step1         | 一级审核人                                                   |                                      |
| audit_time_step1           | 一级审核时间                                                 |                                      |
| audit_reason_step1         | 一级审核原因                                                 |                                      |
| audit_userid_step2         | 二级审核人                                                   |                                      |
| audit_time_step2           | 二级审核时间                                                 |                                      |
| audit_reason_step2         | 二级审核原因                                                 |                                      |
|                            |                                                              |                                      |
| address                    | 地址                                                         | 用于商家作为发货地址                 |
| merchant_address_lng       | 地址经度                                                     |                                      |
| merchant_address_lat       | 地址纬度                                                     |                                      |
| merchant_deliver_type      | 商家发货类型<br />0：配送（服务范围内）+快递（服务范围外）<br />1：配送<br />2：快递 |                                      |
| merchant_delivery_promise  | 配送时效承诺（N小时内发货）                                  | N                                    |
| merchant_logistic_promise  | 快递时效承诺（N小时内发货）                                  | N                                    |
| merchant_service_area      | 服务/配送范围km                                              | km                                   |
| supplier_logistic_promise  | 供货商代发时效承诺（N小时内发货）                            | N                                    |
| merchant_logo_url          | 商家LOGO                                                     | URL                                  |
|                            |                                                              |                                      |
| org_code                   | 组织机构代码                                                 |                                      |
| business_license_pic       | 营业执照图片                                                 |                                      |
| introdction                | 公司简介                                                     |                                      |
| info_source                | 信息来源                                                     |                                      |
|                            |                                                              |                                      |
| contact_name               | 联系人姓名（签约人/运营管理员）                              | 审核后同步至ProviderInfo             |
| contact_phone              | 联系人手机（签约人/运营管理员）                              | 审核后同步至ProviderInfo             |
| contact_id_card_front      | 联系人身份证正面                                             |                                      |
| contact_id_card_back       | 联系人身份证背面                                             |                                      |
| supply_category_desc       | 供应品类描述                                                 |                                      |
| supply_category_attachment | 供应品类附件（上传）                                         |                                      |
| reg_trademark_no           | 商标注册号                                                   |                                      |
| auth_paper                 | 授权关系文书                                                 | URL                                  |
| legal_id_card_front        | 法人身份证正面                                               | URL                                  |
| legal_id_card_back         | 法人身份证背面                                               | URL                                  |
| bank_account_cert          | 入账银行证明或回单                                           | URL                                  |
| bank_card_pic              | 银行卡号卡面                                                 | URL                                  |
| storefront_pic             | 门头照                                                       | URL                                  |
| storeinner_pic             | 内景照                                                       | URL                                  |
| logistic_com_no            | 快递公司编号                                                 | 对应字典编码                         |
| sample_tracking_no         | 样品寄送快递单号                                             |                                      |
| mongo_route_id             | 快递单号轨迹                                                 |                                      |
| create_userid              |                                                              |                                      |
| create_time                |                                                              |                                      |
| update_userid              |                                                              |                                      |
| update_time                |                                                              |                                      |
| delete_mark                | 删除标识                                                     |                                      |
|                            |                                                              |                                      |



### ProviderInfo 供应商信息

| 字段                      | 描述                                                         | 备注                                                         |
| ------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| id                        |                                                              |                                                              |
| provider_audit_id         |                                                              | ProviderAudit.Id                                             |
| provider_model            | 供应商分类（不可变更）                                       | SUPPLIER：供货商（自营）<br />MERCHANT：商家                 |
| provider_name             | 供应商名称                                                   |                                                              |
| provider_abbr             | 供应商简称                                                   |                                                              |
| provider_type             | 供应商类型                                                   | 自营；加盟                                                   |
| provider_status           | 供应商状态                                                   |                                                              |
| enable_mark               | 可用标记                                                     | 可用；禁用                                                   |
|                           |                                                              |                                                              |
| address                   | 地址                                                         | 也用于商家作为发货地址                                       |
| merchant_address_lng      | 地址经度                                                     |                                                              |
| merchant_address_lat      | 地址纬度                                                     |                                                              |
| merchant_deliver_type     | 商家发货类型<br />0：配送（服务范围内）+快递（服务范围外）<br />1：配送<br />2：快递 |                                                              |
| merchant_service_area     | 服务/配送范围km                                              | km                                                           |
| merchant_delivery_promise | 配送时效承诺（N小时内发货）                                  | N                                                            |
| merchant_logistic_promise | 快递时效承诺（N小时内发货）                                  | N                                                            |
| merchant_logo_url         | 商家LOGO                                                     | URL                                                          |
| supplier_logistic_promise | 供货商代发时效承诺（N小时内发货）                            | N                                                            |
| min_ship_amount           | 最小起送金额                                                 |                                                              |
|                           |                                                              |                                                              |
| contact_name              | 联系人姓名                                                   |                                                              |
| contact_phone             | 联系人手机                                                   |                                                              |
| provider_nature           | 企业性质                                                     | 集体企业<br />联营企业<br />合资企业<br />私营企业<br />企业/公司<br />~~私营个体户~~<br />个体工商户<br />个人<br />其它 |
| business_nature           | 经营性质                                                     | 生产商<br />品牌方<br />代理商<br />批发商<br />其它         |
| org_code                  | 组织机构代码                                                 |                                                              |
| business_license_pic      | 营业执照图片                                                 |                                                              |
| production_license_pic    | 食品生产许可证                                               |                                                              |
| food_license_pic          | 食品经营许可证                                               |                                                              |
| safety_license_pics       | 食品安全认证                                                 |                                                              |
| other_pics                | 其它资料                                                     |                                                              |
|                           |                                                              |                                                              |
| change_status             | 信息变更状态                                                 |                                                              |
|                           |                                                              |                                                              |
| create_userid             |                                                              |                                                              |
| create_time               |                                                              |                                                              |
| update_userid             |                                                              |                                                              |
| update_time               |                                                              |                                                              |
| delete_mark               | 删除标识                                                     |                                                              |
|                           |                                                              |                                                              |
|                           |                                                              |                                                              |



### ProductListCategoryRelation 供应商分类关联信息

| 字段                  | 描述         | 备注                                                      |
| --------------------- | ------------ | --------------------------------------------------------- |
| id                    |              |                                                           |
| product_id            |              | ProviderProduct.Id                                        |
| ~~product_list_id~~   |              | ~~ProviderProductList.Id~~ <br />与SPU关联，不再与SKU关联 |
| product_category_id   | 商品分类ID   |                                                           |
| product_category_name | 商品分类名称 |                                                           |
|                       |              |                                                           |
|                       |              |                                                           |
| create_userid         |              |                                                           |
| create_time           |              |                                                           |
| update_userid         |              |                                                           |
| update_time           |              |                                                           |
| delete_mark           | 删除标识     |                                                           |
|                       |              |                                                           |



### ProviderProduct 供应商商品(SPU)	

| 字段                       | 描述                       | 备注                                                         |
| -------------------------- | -------------------------- | ------------------------------------------------------------ |
| id                         |                            |                                                              |
| provider_id                |                            |                                                              |
| provider_model             | 供应商分类                 | SUPPLIER：供货商<br />MERCHANT：商家                         |
| provider_name              |                            |                                                              |
| title                      | 商品标题                   |                                                              |
| brand                      | 商品品牌                   |                                                              |
| brand_logo                 | 商品品牌LOGO               |                                                              |
| factory                    | 生产工厂名称               |                                                              |
| factory_logo               | 生产工厂LOGO               |                                                              |
| factory_address            | 生产工厂地址               |                                                              |
| place_of_origin            | 产地/原产地                |                                                              |
|                            |                            |                                                              |
| preserve                   | 保存条件                   |                                                              |
| ingredients                | 商品配料描述               |                                                              |
| description                | 商品详情描述（含注意事项） |                                                              |
| aftersales_service         | 售后服务描述               |                                                              |
| aftersales_hours           | 售后限期（小时）           | APP允许发起售后限时<br />0则不支持售后                       |
| labels_json                |                            |                                                              |
| level                      | 商品等级                   |                                                              |
|                            |                            |                                                              |
|                            |                            |                                                              |
| video_clips                | 橱窗短视频                 |                                                              |
| video_clips_cover          | 橱窗短视频封面             |                                                              |
| display_pics               | 橱窗展示图图片             | 第一张为商品主图，用于列表静态展示；<br />图片用于商品详情页顶部图的轮播 |
| listing_pics               | 商品富文本                 |                                                              |
| detail_pics                | 详情图                     |                                                              |
| cert_pics                  | 认证报告图片               |                                                              |
| labels_json                |                            | [{<br/>	"id": "1231231232",<br/>	"name": "xxx",<br/>	"type": 1<br/>}, {<br/>	"id": "1231231232",<br/>	"name": "xxx",<br/>	"type": 1<br/>}] |
| video_url                  | 烹饪教学视频               |                                                              |
| ~~cost~~                   | ~~商品参考成本（单价）~~   |                                                              |
|                            |                            |                                                              |
|                            |                            |                                                              |
| audit_status               | 审核状态                   | 审核成功<br />等待审核                                       |
| audit_userid               | 审核人                     |                                                              |
| audit_time                 |                            |                                                              |
| audit_reason               |                            |                                                              |
|                            |                            |                                                              |
| change_status              | 变更状态                   |                                                              |
|                            |                            |                                                              |
| search_term                | 搜索keyword                | 小龙虾,龙虾                                                  |
| sort                       | 商品排序                   | 旧名：order                                                  |
| is_top                     | 是否置顶                   |                                                              |
|                            |                            |                                                              |
| enable_mark                | 启用禁用标识               |                                                              |
|                            |                            |                                                              |
| tax_category_id            |                            | ProductTaxCategory.Id                                        |
| product_list_category_id   | 商品统计分类ID             | [product_main_category字典]                                  |
| product_list_category_name | 商品统计分类名称           | [product_main_category字典]                                  |
|                            |                            |                                                              |
| create_userid              |                            |                                                              |
| create_time                |                            |                                                              |
| update_userid              |                            |                                                              |
| update_time                |                            |                                                              |
| delete_userid              |                            |                                                              |
| delete_time                |                            |                                                              |
| delete_mark                | 删除标识                   |                                                              |
|                            |                            |                                                              |



### ProviderProductParams 商品SPU参数信息

修改参数暂不对关联SKU进行同步修改，SKU商品需重新提交方可应用新参数

| 字段          | 描述                   | 备注                                                  |
| ------------- | ---------------------- | ----------------------------------------------------- |
| id            |                        |                                                       |
| product_id    |                        | ProviderProduct.Id                                    |
|               |                        |                                                       |
| param_name    | 参数名称               |                                                       |
| is_unit       | 是否带单位参数（1T0F） |                                                       |
| unit          | 单位                   | 当is_unit为1是必录                                    |
| is_generic    | 是否通用参数（1T0F）   | 若为通用参数，SKU新增是为必录，否则选录               |
| is_param_seg  | 是否参数限制值（1T0F） |                                                       |
| param_seg     | 参数限制值             | 如："100","50","10",“lalala”<br />则sku仅能选该四个值 |
|               |                        |                                                       |
| sort          | 排序                   |                                                       |
|               |                        |                                                       |
| create_userid |                        |                                                       |
| create_time   |                        |                                                       |
| update_userid |                        |                                                       |
| update_time   |                        |                                                       |
| delete_mark   | 删除标识               |                                                       |
|               |                        |                                                       |



### ProviderProductList 供应商商品清单(SKU)

| 字段                 | 描述                                                | 备注                                                         |
| -------------------- | --------------------------------------------------- | ------------------------------------------------------------ |
| id                   |                                                     |                                                              |
| provider_id          |                                                     |                                                              |
| provider_model       | 供应商分类                                          | SUPPLIER：供货商<br />MERCHANT：商家                         |
| product_id           |                                                     |                                                              |
|                      |                                                     |                                                              |
| title                |                                                     | ProviderProduct.Title 同步更改                               |
| name                 | 商品名称                                            | 唯一性校验                                                   |
|                      |                                                     |                                                              |
| size                 | 尺寸描述（长宽高）                                  | 100x220x100mm                                                |
|                      |                                                     |                                                              |
| parameter            | 商品参数                                            | json<br />{"param_name1":"value1"<br />,"param_name2":"value2"} |
| weight               | 重量                                                |                                                              |
| net_weight           | 净重量                                              |                                                              |
| weight_range         | 重量误差值                                          |                                                              |
|                      |                                                     |                                                              |
| product_code_type    | 商品条码编码类型                                    | 标品<br />非标品                                             |
| product_code         | 商品条码编码                                        |                                                              |
| product_code2        |                                                     | （预留）                                                     |
| product_code3        |                                                     | （预留）                                                     |
|                      |                                                     |                                                              |
| display_pic          | SKU商品图片                                         |                                                              |
| mnemonic_code        | 商品助记码                                          | 例如：XLX                                                    |
|                      |                                                     |                                                              |
| audit_status         | 审核状态                                            | 审核成功<br />等待审核                                       |
| change_status        | 变更状态                                            |                                                              |
|                      |                                                     |                                                              |
| enable_mark          | 启用禁用标识                                        | （与SPU状态关联并同步，<br />便于维持原有可用性判断，<br />避免再多一级状态判断） |
| is_single            | 是否单一SKU（1T0F）                                 | 若为T，则该SKU无需配置参数；<br />但也无法创建另一个新的SKU  |
| is_dropshipping      | 是否支持供货商代发<br />0：否（DEFAULT）<br />1：是 |                                                              |
|                      |                                                     |                                                              |
| profit_sharing_mode  | 分成模式                                            | NONE：无分成模式<br />PERCENT：按金额百分比<br />AMOUNT：按每单 |
| profit_sharing_value | 分成数值                                            |                                                              |
|                      |                                                     |                                                              |
| carton_quantity      | 装箱数                                              |                                                              |
|                      |                                                     |                                                              |
| *sale_by_weight*     | *启用称重 （1T0F）*                                 |                                                              |
| *plu_code*           | *商品电子秤plu编码*                                 |                                                              |
| *sale_price_unit*    | *称重计价单位*                                      |                                                              |
|                      |                                                     |                                                              |
| create_userid        |                                                     |                                                              |
| create_time          |                                                     |                                                              |
| update_userid        |                                                     |                                                              |
| update_time          |                                                     |                                                              |
| delete_userid        |                                                     |                                                              |
| delete_time          |                                                     |                                                              |
| delete_mark          | 删除标识                                            |                                                              |
|                      |                                                     |                                                              |





## 价格管理

### ProductListPrice 商品清单终端价格

用于配置商品清单，与商品清单1对1。配置面向消费者的基础终端用户价格，以及商品独立的利润分成模式。

并且可选择门店是否可自定义价格。

若不可自定义，则根据该表价格执行。	

修改此表，需记录并查看日志

调价不可调节独立的利润分成模式，仅支持单独调

| 字段                      | 描述                   | 备注                                 |
| ------------------------- | ---------------------- | ------------------------------------ |
| id                        |                        |                                      |
| product_list_id           |                        | ProviderProductList.Id               |
| provider_id               |                        | ProviderInfo.Id                      |
| provider_model            | 供应商分类             | SUPPLIER：供货商<br />MERCHANT：商家 |
|                           |                        |                                      |
| basic_consumer_price      | 基础终端用户价格       |                                      |
| last_basic_consumer_price | 上一次基础终端用户价格 |                                      |
| is_store_custom           | 门店是否可自定义       |                                      |
|                           |                        |                                      |
| create_userid             |                        |                                      |
| create_time               |                        |                                      |
| update_userid             |                        |                                      |
| update_time               |                        |                                      |
|                           |                        |                                      |



### ProductListPriceAdjust 商品清单终端调价

用于配置商品清单，与商品清单1对1。配置面向消费者的基础终端用户价格，并且可选择门店是否可自定义价格。

若不可自定义，则根据该表价格执行。	

修改此表，需记录并查看日志

| 字段                      | 描述                         | 备注                                  |
| ------------------------- | ---------------------------- | ------------------------------------- |
| id                        |                              |                                       |
| product_list_price        |                              | ProductListPrice.Id                   |
| product_list_id           |                              | ProviderProductList.Id                |
| provider_id               |                              | ProviderInfo.Id                       |
| provider_model            | 供应商分类                   | SUPPLIER：供货商<br />MERCHANT：商家  |
| adjust_type               | 调价类型<br />实时<br />预约 |                                       |
| adjust_status             | 调价状态                     |                                       |
|                           |                              |                                       |
| basic_consumer_price      | 调价后基础终端用户价格       |                                       |
| last_basic_consumer_price | 调价前基础终端用户价格       |                                       |
| is_store_custom           | 门店是否可自定义             | 若是，需overwrite价格ProductListPrice |
| is_store_sync             | 是否同步到门店               | 当门店可自定义时可选                  |
|                           |                              |                                       |
| audit_status              | 审核状态                     |                                       |
| audit_userid              | 审核人                       |                                       |
| audit_time                |                              |                                       |
| audit_reason              |                              |                                       |
|                           |                              |                                       |
| appointment_time          | 预约时间                     |                                       |
| execution_time            | 执行时间                     |                                       |
|                           |                              |                                       |
| create_userid             |                              |                                       |
| create_time               |                              |                                       |
| update_userid             |                              |                                       |
| update_time               |                              |                                       |
|                           |                              |                                       |









## 中央仓储

### CwcInfo 中央仓储信息（CentralWhouseCo.）（区域大仓）	

| 字段              | 描述             | 备注 |
| ----------------- | ---------------- | ---- |
| id                |                  |      |
| cwc_name          | 中央仓名称       |      |
| cwc_abbr          | 中央仓简称       |      |
| cwc_type          | 中央仓类型       |      |
| cwc_status        | 中央仓状态       |      |
| address           | 地址             |      |
| province          | 省               | 编码 |
| city              | 市               | 编码 |
| district          | 区/县            | 编码 |
| longitude         | 经度             |      |
| latitude          | 纬度             |      |
|                   |                  |      |
| cwc_stock_level   | 中央仓库存水平   |      |
| cwc_stock_current | 中央仓当前库存量 |      |
| cwc_stock_max     | 中央仓最大库存量 |      |
|                   |                  |      |
| create_userid     |                  |      |
| create_time       |                  |      |
| update_userid     |                  |      |
| update_time       |                  |      |
|                   |                  |      |



### CwcStoreRelation 中央仓门店关联信息

工厂店仅允许关联一个中央仓

| 字段          | 描述          | 备注             |
| ------------- | ------------- | ---------------- |
| id            |               |                  |
| cwc_id        |               |                  |
| store_id      |               |                  |
| priority      | 优先级        | 中央仓配送优先级 |
| enable_mark   | 启用/禁用标记 |                  |
|               |               |                  |
| create_userid |               |                  |
| create_time   |               |                  |
| update_userid |               |                  |
| update_time   |               |                  |





### CwcStorage 中央仓储库存	

| 字段                   | 描述                   | 备注                   |
| ---------------------- | ---------------------- | ---------------------- |
| id                     |                        |                        |
| cwc_id                 |                        |                        |
| product_list_id        |                        | ProviderProductList.Id |
|                        |                        |                        |
| current_stock_quantity | 当前库存量             | 子库存的sumtotal       |
| recent_stock_change    | 最近一次发生库存变更量 | 子库存的sumtotal       |
| last_stock_quantity    | 上一次库存量           | 子库存的sumtotal       |
|                        |                        |                        |
| lock_stock_quantity    | 锁定库存量             | 子库存的sumtotal       |
| threshold              | 库存量警戒值           |                        |
|                        |                        |                        |
| create_userid          |                        |                        |
| create_time            |                        |                        |
| update_userid          |                        |                        |
| update_time            |                        |                        |



### CwcSubStorage 中央仓储商品子库存	

| 字段                   | 描述                   | 备注                   |
| ---------------------- | ---------------------- | ---------------------- |
| id                     |                        |                        |
| sub_storage_name       | 商品子库标识/名称      |                        |
| cwc_id                 |                        |                        |
| cwc_storage_id         |                        |                        |
| product_list_id        |                        | ProviderProductList.Id |
|                        |                        |                        |
| current_stock_quantity | 当前库存量             |                        |
| recent_stock_change    | 最近一次发生库存变更量 |                        |
| last_stock_quantity    | 上一次库存量           |                        |
|                        |                        |                        |
| create_userid          |                        |                        |
| create_time            |                        |                        |
| update_userid          |                        |                        |
| update_time            |                        |                        |





### CwcStorageRecord 中央仓储库存明细	

| 字段                   | 描述                                                         | 备注                                                         |
| ---------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| id                     |                                                              |                                                              |
| cwc_id                 |                                                              |                                                              |
| product_list_id        |                                                              | ProviderProductList.Id                                       |
| cwc_Storage _id        |                                                              | CwcStorage.Id                                                |
| cwc_sub_storage _id    |                                                              | CwcSubStorage.Id                                             |
|                        |                                                              |                                                              |
| stock_change_type      | 出入库类型<br />NORMAL：常规<br />DISPATCH：调度<br />DAMAGE：货损<br />CONVERT：库转<br />COUNT：盘点 |                                                              |
|                        |                                                              |                                                              |
| stock_change_dir       | 出入库方向                                                   | IN：入库<br />OUT：出库                                      |
| quantity               | 变更发生数量                                                 | 入库为正数，出库为负数<br />（便于后续汇总统计，与type减少耦合） |
| stock_change_time      | 出入库时间                                                   |                                                              |
|                        |                                                              |                                                              |
| current_stock_quantity | 当前库存量                                                   |                                                              |
| last_stock_quantity    | 上一次库存量                                                 |                                                              |
| stock_describe         | 出入库描述                                                   |                                                              |
|                        |                                                              |                                                              |
| provider_task_id       |                                                              | CwcProviderTask.Id                                           |
| ~~provider_task_cost~~ |                                                              | ~~CwcProviderTask.Actualcost~~                               |
| order_task_id          |                                                              | CwcOrderTask.Id                                              |
| trans_cost             |                                                              | CwcProviderTask/CwcOrderTask . trans_cost                    |
| dispatch_task_id       |                                                              | StorageDispatchTask.Id                                       |
| damage_task_id         |                                                              | StorageDamageTask.Id                                         |
| count_task_id          |                                                              | StorageCountTask.Id                                          |
|                        |                                                              |                                                              |
| trans_order_id         |                                                              | 关联运输订单ID                                               |
| order_id               |                                                              | 关联订单ID                                                   |
|                        |                                                              |                                                              |
| distributed            |                                                              | 分布式存储标识<br />如24Q2（24年第二季度）                   |
| create_userid          |                                                              |                                                              |
| create_time            |                                                              |                                                              |
| update_userid          |                                                              |                                                              |
| update_time            |                                                              |                                                              |



### CwcProviderTask 中央仓供应商采购任务

中央仓采购任务不需要走运输

| 字段               | 描述                           | 备注                     |
| ------------------ | ------------------------------ | ------------------------ |
| id                 |                                |                          |
| task_type          | 任务类型                       |                          |
| task_status        | 任务状态                       |                          |
| audit_status       | 审核状态                       |                          |
| audit_userid       | 审核人                         |                          |
| audit_time         |                                |                          |
| audit_reason       |                                |                          |
|                    |                                |                          |
| cwc_id             | 中央仓ID                       |                          |
| provider_id        | 供应商ID                       |                          |
|                    |                                |                          |
| product_list_id    |                                | ProviderProductList.Id   |
| ~~cost~~           | ~~供应商商品参考成本（单价）~~ | ProviderProductList.Cost |
| ~~actual_cost~~    | ~~供应商商品实际成本（单价）~~ | （自录入）               |
| quantity           | 商品数量                       |                          |
| weight             | 商品重量                       |                          |
| quantity_processed | 已处理数量                     |                          |
| damage_task_id     | 货损任务编号                   | ProductDamageTask.Id     |
| total_cost         | 供应商商品实际成本（总价）     |                          |
| pic_url            |                                |                          |
| task_describe      | 任务描述                       |                          |
| trans_order_id     |                                | 关联运输订单ID           |
| ~~trans_cost~~     | ~~运输每单位摊分成本~~         |                          |
|                    |                                |                          |
| create_userid      |                                |                          |
| create_time        |                                |                          |
| update_userid      |                                |                          |
| update_time        |                                |                          |





### CwcOrderTask 中央仓订单任务

| 字段               | 描述                   | 备注                                                         |
| ------------------ | ---------------------- | ------------------------------------------------------------ |
| id                 |                        |                                                              |
| task_type          | 任务类型               | 门店备货（原非生产订单）<br />门店订单（订单触发）（原生产订单）<br />直发订单（订单触发） |
| task_status        | 任务状态               | 已创建（待打盘）<br />运输中（已打盘）<br />待入库<br />已入库 |
| logistic_status    | 快递状态               | （仅直发订单存在）                                           |
| audit_status       | 审核状态               |                                                              |
| audit_userid       | 审核人                 |                                                              |
| audit_time         |                        |                                                              |
| audit_reason       |                        |                                                              |
|                    |                        |                                                              |
| store_id           | 门店ID                 |                                                              |
| cwc_id             | 中央仓ID               |                                                              |
| payinfo_id         | 支付ID                 | PayInfo.Id                                                   |
| package_id         | 包裹ID                 | PackageInfo.Id                                               |
| order_id           | 订单ID                 | 只有在生产订单才有                                           |
| product_list_id    |                        | ProviderProductList.Id                                       |
| quantity           | 商品数量               | 如备货10                                                     |
| quantity_pended    | 实际待决数量           | 如出货8                                                      |
| quantity_processed | 实际处理数量           | 如抵达入库5                                                  |
|                    |                        |                                                              |
| damage_task_id     | 货损任务编号           | ProductDamageTask.Id                                         |
| weight             | 商品重量合计           |                                                              |
| trans_order_id     |                        | 关联运输订单ID                                               |
| task_doc_id        |                        | 关联货单ID CwcOrderTaskDoc.Id                                |
| ~~trans_cost~~     | ~~运输每单位摊分成本~~ |                                                              |
| pic_url            |                        |                                                              |
| task_describe      | 任务描述               |                                                              |
| refer_ef_time      | 最早门店交付时效       | 订单任务内最早的门店交付时间<br />（StoreDeliveryTmpl的delivery和pickup ） |
| refer_lf_time      | 最晚门店交付时效       | 订单任务内最晚的门店交付时间<br />（StoreDeliveryTmpl的delivery和pickup ） |
|                    |                        |                                                              |
|                    |                        |                                                              |
| create_userid      |                        |                                                              |
| create_time        |                        |                                                              |
| update_userid      |                        |                                                              |
| update_time        |                        |                                                              |



### CwcOrderTaskDoc 中央仓任务货单

与CwcOrderTask对象呈组合关系

| 字段           | 描述                                                         | 备注                                                         |
| -------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| id             |                                                              |                                                              |
| doc_task_type  | 任务类型                                                     | 门店备货（原非生产订单）<br />门店订单（订单触发）（原生产订单）<br />~~直发订单（订单触发）~~ |
| cwc_id         | 中央仓ID                                                     |                                                              |
| store_id       | 门店ID                                                       |                                                              |
|                |                                                              |                                                              |
| doc_status     | 货单状态<br />PENDING：待处理<br />CHECKED：已清点<br />SUCCESS：处理完成<br />FAILURE：处理失败<br />CANCELED：已取消 | SUCCESS——<br />为该货单中所含全部CwcOrderTask已经打盘成功    |
| is_locked      | 是否锁定（0F1T）<br />默认0                                  | 若某台设备打开/未释放该货单，保持该状态<br />（以避免多设备同时清点同一个货单） |
| check_userid   |                                                              | 可能导致修改quantity_processed<br />若触发，应更改OrderTask的修改信息 |
| check_time     |                                                              |                                                              |
| check_reason   |                                                              |                                                              |
|                |                                                              |                                                              |
| departure_time | 发车时间                                                     |                                                              |
| pic_url        |                                                              |                                                              |
| doc_describe   | 货单描述                                                     |                                                              |
|                |                                                              |                                                              |
| create_userid  |                                                              |                                                              |
| create_time    |                                                              |                                                              |
| update_userid  |                                                              |                                                              |
| update_time    |                                                              |                                                              |





### CwcOrderTaskPallet 中央仓订单任务货盘

由订单任务，由中央仓侧集合打盘成一个货盘pallet。多个pallet，由运输侧调度成一个运输订单。

| 字段              | 描述                        | 备注                                                         |
| ----------------- | --------------------------- | ------------------------------------------------------------ |
| id                |                             |                                                              |
| pallet_type       | 货盘类型                    |                                                              |
| pallet_status     | 货盘状态                    |                                                              |
| audit_status      | 审核状态                    | （预留）                                                     |
| cwc_id            |                             |                                                              |
| is_locked         | 锁定状态                    |                                                              |
|                   |                             |                                                              |
| trans_order_id    |                             | 关联运输订单ID                                               |
| ~~trans_cost~~    | ~~运输每单位摊分成本~~      |                                                              |
| category_total    | 商品种类数量                |                                                              |
| quantity_total    | 商品件数合计                |                                                              |
| weight_total      | 商品重量合计                |                                                              |
| store_ids         | 涉及门店                    | 数组                                                         |
| store_names       | 涉及门店名称                | 数组                                                         |
| store_abbrs       | 涉及门店简称                | 数组                                                         |
|                   |                             |                                                              |
| pallet_pics       | 货盘清单图片<br />/货盘图片 |                                                              |
| refer_ef_time_min | 最早门店交付时效（最早）    | 订单任务内最早的门店交付时间<br />（参考StoreDeliveryTmpl的delivery和pickup ） |
| refer_lf_time_min | 最晚门店交付时效（最早）    | 订单任务内最晚的门店交付时间<br />（参考StoreDeliveryTmpl的delivery和pickup ） |
|                   |                             |                                                              |
| create_userid     |                             |                                                              |
| create_time       |                             |                                                              |
| update_userid     |                             |                                                              |
| update_time       |                             |                                                              |



### OrderTaskPalletRelation 订单任务货盘关联

| 字段          | 描述 | 备注            |
| ------------- | ---- | --------------- |
| id            |      |                 |
| order_task_id |      | CwcOrderTask.Id |
| pallet_id     |      | Pallet.Id       |
|               |      |                 |
| create_userid |      |                 |
| create_time   |      |                 |
| update_userid |      |                 |
| update_time   |      |                 |





## 门店

### StoreInfo 门店信息

| 字段                         | 描述                                                | 备注                                                         |
| ---------------------------- | --------------------------------------------------- | ------------------------------------------------------------ |
| store_id                     |                                                     |                                                              |
| store_name                   | 门店名称                                            |                                                              |
| store_abbr                   | 门店简称                                            |                                                              |
| store_type                   | 门店类型                                            | 0：常规<br />2：工厂店（云超）<br />5：无人店                |
| business_type                | 经营类型                                            | 自营<br />加盟                                               |
| store_status                 | 门店状态                                            | 营业中；休息中                                               |
| enable_mark                  | 可用标记                                            | 可用（online）；<br />禁用（offline）                        |
| enable_reason                | 可用标记操作说明                                    |                                                              |
| store_logo                   |                                                     | 门店LOGO                                                     |
| address                      |                                                     |                                                              |
| contact_name                 |                                                     | 联系人姓名                                                   |
| contact_phone                |                                                     | 联系人手机                                                   |
| province                     | 省                                                  | 编码                                                         |
| city                         | 市                                                  | 编码                                                         |
| district                     | 区/县                                               | 编码                                                         |
| longitude                    | 门店经度                                            |                                                              |
| latitude                     | 门店纬度                                            |                                                              |
| tmpl_group_number            | 配送时效模板编号                                    | StoreDeliveryTmpl.tmpl_group_number<br />（工厂店暂无需配置） |
| area_type                    | 配送范围类型<br />CIRCLE：圆形<br />POLYGON：多边形 | 圆形；多边形                                                 |
| service_area                 | 服务/配送范围km                                     | 与下述两者数据二选一                                         |
|                              |                                                     |                                                              |
| polygon_longitude            | 配送范围经度                                        | lng1#lng2#...#lngn                                           |
| polygon_latitude             | 配送范围纬度                                        | lat1#lat2#...#latn                                           |
| pictures                     |                                                     |                                                              |
| opening_hours                | 营业开始时间                                        |                                                              |
| closing_hours                | 营业结束时间                                        |                                                              |
| store_tags                   |                                                     | 门店标签多个，以半角逗号分割                                 |
| store_describe               |                                                     | 门店详情描述                                                 |
|                              |                                                     |                                                              |
| profit_sharing_mode_online   | 利润模式（线上）                                    | NONE：无分成模式（工厂店暂按此配置）<br />PERCENT：按金额百分比<br />AMOUNT：按每单（固定数值） |
| profit_sharing_value_online  | 利润数值（线上）                                    |                                                              |
| profit_sharing_mode_offline  | 利润模式（线下）                                    | NONE：无分成模式（工厂店暂按此配置）<br />PERCENT：按金额百分比<br />AMOUNT：按每单（固定数值） |
| profit_sharing_value_offline | 利润数值（线下）                                    |                                                              |
|                              |                                                     |                                                              |
| create_userid                |                                                     |                                                              |
| create_time                  |                                                     |                                                              |
| update_userid                |                                                     |                                                              |
| update_time                  |                                                     |                                                              |
| delete_mark                  | 删除标识                                            |                                                              |



### ~~StoreProfit 门店利润模式~~

供应商分润模式的统一设置

| 字段                 | 描述     | 备注                                                         |
| -------------------- | -------- | ------------------------------------------------------------ |
| id                   |          |                                                              |
| store_id             |          |                                                              |
| profit_sharing_mode  | 利润模式 | NONE：无分成模式<br />PERCENT：按金额百分比<br />AMOUNT：按每单（固定数值） |
| profit_sharing_value | 利润数值 |                                                              |
|                      |          |                                                              |



### StoreDeliveryTmpl 门店配送时效模板

用于配置配送时效模板，定义用户在某个时间段范围下单，能看到送达，自提，的时间。

修改此表，需记录并查看日志

| 字段                | 描述                                                         | 备注                                                        |
| ------------------- | ------------------------------------------------------------ | ----------------------------------------------------------- |
| id                  |                                                              |                                                             |
| tmpl_group_number   | 模板组编号                                                   | （建议增加索引）                                            |
| tmpl_group_name     | 模板组名称                                                   |                                                             |
| tmpl_type           | 模板类型<br />BASIC：基础模板<br />CUSTOM：自定义模板        |                                                             |
| delivery_type       | 时效类型<br />STORE：门店<br />CWC：中央仓                   |                                                             |
| day_type            | 用户选择日类型<br />TODAY：当天<br />TOMORROW：明天<br />后天 | TOMORROW                                                    |
| enable_mark         | 启用禁用状态                                                 | （只决定是否能再被其它门店选，<br />已配置的依然生效）      |
|                     |                                                              |                                                             |
| order_start_time    | 下单时间（开始）                                             | 00:00:00                                                    |
| order_end_time      | 下单时间（结束）                                             | 23:59:59                                                    |
| departure_time      |                                                              | 仅delivery_type为CWC需录入                                  |
| pickup_start_time   | 自提时间/到店时间（开始）                                    | 09:09:00                                                    |
| pickup_end_time     | 自提时间/到店时间（结束）                                    | 10:10:00                                                    |
| delivery_start_time | 送达时间（开始）                                             | 09:09:00                                                    |
| delivery_end_time   | 送达时间（结束）                                             | 10:10:00                                                    |
|                     |                                                              |                                                             |
| max_order           | 最大订单承接量                                               | 订单数统计需要在redis中<br />若redis无数据方可穿透mysql查询 |
| sort                | 排序                                                         |                                                             |
| tmpl_describe       | 描述                                                         |                                                             |
| create_userid       |                                                              |                                                             |
| create_time         |                                                              |                                                             |
| update_userid       |                                                              |                                                             |
| update_time         |                                                              |                                                             |



### StoreServiceInfo 门店服务信息（费用）

| 字段             | 描述         | 备注                                                         |
| ---------------- | ------------ | ------------------------------------------------------------ |
| id               |              |                                                              |
| store_id         |              |                                                              |
| service_category | 服务类型     | DELIVERY：配送服务<br /><br />COOK：上门烹饪服务（暂无）     |
| enable_mark      | 启用禁用状态 |                                                              |
| fee              | 费用         | 88.8888                                                      |
| condition_model  | 条件计算模型 | STABLE：固定<br />STEP：阶梯式<br />（为stable时，直接读取fee即为全局费用） |
| condition_way    | 条件计算方式 | DISTANCE：按距离<br />QUANTITY：按数量<br />AMOUNT：按金额<br />WEIGHT：按重量 |
| condition_min    |              | 最小值                                                       |
| condition_max    |              | 最大值（包含）<br />（如最大值设定超过service_area无效）     |
| service_describe | 服务描述     | 如1-3km，配送费为5元                                         |
|                  |              |                                                              |
| create_userid    |              |                                                              |
| create_time      |              |                                                              |
| update_userid    |              |                                                              |
| update_time      |              |                                                              |



### StoreData 门店数据（预留）	

| 字段        | 描述     | 备注 |
| ----------- | -------- | ---- |
| store_id    |          |      |
| store_level | 门店等级 |      |
|             |          |      |
|             |          |      |



### StoreProduct 门店商品信息

由用户创建该记录信息，选择门店，选择可被选择的商品（中央仓可供应该商品），提交同步创建StoreStorage 门店库存。

| 字段                  | 描述                       | 备注                                                         |
| --------------------- | -------------------------- | ------------------------------------------------------------ |
| id                    |                            |                                                              |
| store_id              |                            | （建议以store_id增加索引）                                   |
| store_storage_id      |                            | StoreStorage.Id                                              |
| product_list_id       |                            | ProviderProductList.Id                                       |
|                       |                            |                                                              |
| product_list_price_id | 商品清单终端价格ID         | ProductListPrice.Id                                          |
| is_store_custom       | 门店是否可自定义           | ProductListPrice.is_store_custom（同步）                     |
| store_custom_price    | 商品自定义价格             | （overwrite）                                                |
| is_period_time        | 是否存在时间段价格（1T0F） | 与StoreProductPeriodPrice联动<br />若存在开启，则为TRUE；否则为FALSE |
|                       |                            |                                                              |
| store_list_price      | 商品划线价                 | 非必填。<br />非空非零且大于销售价方可显示                   |
|                       |                            |                                                              |
| enable_mark           | 启用禁用标识               | 主控                                                         |
| online_available      | 线上可购标识               | 子控                                                         |
| offline_available     | 线下可购标识               | 子控（预留）                                                 |
|                       |                            |                                                              |
| sort                  | 排序                       | 影响APP门店商品列表                                          |
|                       |                            |                                                              |
| create_userid         |                            |                                                              |
| create_time           |                            |                                                              |
| update_userid         |                            |                                                              |
| update_time           |                            |                                                              |
| delete_userid         |                            |                                                              |
| delete_time           |                            |                                                              |
| delete_mark           | 删除标识                   |                                                              |



### StoreStorage 门店库存

| 字段                   | 描述                                                         | 备注                                            |
| ---------------------- | ------------------------------------------------------------ | ----------------------------------------------- |
| id                     |                                                              |                                                 |
| store_id               |                                                              | （建议以store_id增加索引）                      |
| product_list_id        |                                                              | ProviderProductList.Id                          |
| product_list_price_id  | 商品清单终端价格                                             | ProductListPrice.Id                             |
|                        |                                                              |                                                 |
| storage_type           | 库存类型                                                     | 线上库存<br />线下库存                          |
| enable_mark            | 启用禁用标识                                                 |                                                 |
|                        |                                                              |                                                 |
| is_auto_tr_sp          | 是否自动触发门店商品启禁用（上下架）<br />1：启用<br />0：禁用（默认） | 工厂店无法开启                                  |
|                        |                                                              |                                                 |
| current_stock_quantity | 当前库存量                                                   |                                                 |
| recent_stock_change    | 最近一次发生库存变更量                                       |                                                 |
| last_stock_quantity    | 上一次库存量                                                 |                                                 |
|                        |                                                              |                                                 |
| lock_stock_quantity    | 锁定库存量                                                   |                                                 |
| threshold              | 库存量警戒值                                                 |                                                 |
| stock_quantity_limit   | 库存量负数限制（仅线下可用）                                 | 默认为FALSE，<br />开启为TRUE（支持扣减至负数） |
|                        |                                                              |                                                 |
| sort                   | 排序                                                         | 影响APP门店商品列表                             |
|                        |                                                              |                                                 |
| create_userid          |                                                              |                                                 |
| create_time            |                                                              |                                                 |
| update_userid          |                                                              |                                                 |
| update_time            |                                                              |                                                 |



### StoreStorageRecord 门店库存明细	

| 字段                   | 描述                                                         | 备注                                                         |
| ---------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| id                     |                                                              |                                                              |
| store_id               |                                                              |                                                              |
| store_storage_id       |                                                              | StoreStorage.Id                                              |
| product_list_id        |                                                              | ProviderProductList.Id                                       |
|                        |                                                              |                                                              |
| stock_change_type      | 出入库类型<br />NORMAL：常规<br />DAMAGE：货损<br />DISPATCH：调度<br />CONVERT：库转<br />COUNT：盘点 |                                                              |
| stock_change_dir       |                                                              | IN：入库<br />OUT：出库                                      |
| quantity               | 变更发生数量                                                 | 入库为正数，出库为负数<br />（便于后续汇总统计，与type减少耦合） |
| stock_change_time      | 出入库时间                                                   |                                                              |
|                        |                                                              |                                                              |
| current_stock_quantity | 当前库存量                                                   |                                                              |
| last_stock_quantity    | 上一次库存量                                                 |                                                              |
| stock_describe         | 出入库描述                                                   |                                                              |
|                        |                                                              |                                                              |
| ~~provider_task_id~~   |                                                              | ~~CwcProviderTask.Id~~                                       |
| ~~provider_task_cost~~ |                                                              | ~~CwcProviderTask.Actualcost~~                               |
| order_task_id          |                                                              | CwcOrderTask.Id                                              |
| trans_cost             |                                                              | CwcProviderTask/CwcOrderTask . trans_cost                    |
| dispatch_task_id       |                                                              | StorageDispatchTask.Id                                       |
| damage_task_id         |                                                              | StorageDamageTask.Id                                         |
| count_task_id          |                                                              | StorageCountTask.Id                                          |
|                        |                                                              |                                                              |
| trans_order_id         |                                                              | 关联运输订单ID                                               |
| order_id               |                                                              | 关联订单ID                                                   |
|                        |                                                              |                                                              |
| distributed            |                                                              | 分布式存储标识<br />如24Q2（24年第二季度）                   |
| create_userid          |                                                              |                                                              |
| create_time            |                                                              |                                                              |
| update_userid          |                                                              |                                                              |
| update_time            |                                                              |                                                              |



### StoreProductEvaluate 门店商品评价

DSR（DetailSellerRating）卖家服务评级系统雏形

| 字段               | 描述                                               | 备注                   |
| ------------------ | -------------------------------------------------- | ---------------------- |
| id                 |                                                    |                        |
| store_product_id   |                                                    | StoreProduct.Id        |
| store_id           |                                                    |                        |
| product_list_id    |                                                    | ProviderProductList.Id |
| consumer_id        |                                                    |                        |
| consumer_user_name |                                                    | ConsumerInfo.user_name |
| is_anonymous       | 是否匿名                                           |                        |
| enable_mark        | 启用禁用标识                                       |                        |
| calculate_mark     | 是否计算标识                                       |                        |
| order_id           |                                                    | OrderInfo.Id           |
| content_level      | 评价等级<br />GOOD：好<br />AVER：中<br />WEAK：差 |                        |
| product_star       |                                                    |                        |
| delivery_star      |                                                    |                        |
|                    |                                                    |                        |
| content            | 评价内容                                           |                        |
| pics               |                                                    |                        |
|                    |                                                    |                        |
| audit_status       | 审核状态                                           |                        |
| audit_userid       | 审核人                                             |                        |
| audit_time         |                                                    |                        |
| audit_reason       |                                                    |                        |
|                    |                                                    |                        |
| create_userid      |                                                    |                        |
| create_time        |                                                    |                        |
| update_userid      |                                                    |                        |
| update_time        |                                                    |                        |



### StoreProductPeriodPrice 门店商品时间段价格

| 字段             | 描述                                                    | 备注                                             |
| ---------------- | ------------------------------------------------------- | ------------------------------------------------ |
| id               |                                                         |                                                  |
| store_product_id |                                                         | StoreProduct.Id                                  |
| store_id         |                                                         |                                                  |
| product_list_id  | SKU                                                     | ProviderProductList.Id                           |
| order_type       | 使用订单类型（当前仅支持线下）<br />ONLINE<br />OFFLINE |                                                  |
| enable_mark      | 启用禁用标识                                            |                                                  |
| period_from      | 从 [时间] 开始                                          | 格式：HH:MM:SS                                   |
| period_to        | 从 [时间] 结束                                          | 格式：HH:MM:SS                                   |
| formula          | 计算公式操作符                                          | discount 折扣<br />subtract 直减<br />fixed 固定 |
| formula_value    | 计算公式数值                                            | 如0.5                                            |
|                  |                                                         |                                                  |
| is_superimposed  | 优惠能否叠加使用（1T0F）                                | 默认为False                                      |
|                  |                                                         |                                                  |
| create_userid    |                                                         |                                                  |
| create_time      |                                                         |                                                  |
| update_userid    |                                                         |                                                  |
| update_time      |                                                         |                                                  |
| delete_mark      | 删除标识                                                |                                                  |



### StoreProductExtend 门店商品扩展信息

与StoreProduct目前为1:N的关系，用于维护同SKU多编码，或特别需要独立设定的结算方式。

仅作用与线下购买结算，且不支持称重商品。

因包含重要重要信息，当前表需从mongoDB记录变更记录，且可查看。从创建即刻起需创建快照。

| 字段                      | 描述                                                    | 备注                                                         |
| ------------------------- | ------------------------------------------------------- | ------------------------------------------------------------ |
| id                        |                                                         |                                                              |
| store_product_id          |                                                         | StoreProduct.Id                                              |
| store_id                  |                                                         |                                                              |
| product_list_id           | SKU                                                     | ProviderProductList.Id                                       |
| order_type                | 使用订单类型（当前仅支持线下）<br />ONLINE<br />OFFLINE |                                                              |
| enable_mark               | 启用禁用标识                                            |                                                              |
|                           |                                                         |                                                              |
| et_product_code           | 扩展商品编码                                            | 可自编或系统自生成<br />（系统自生成应做前缀特征区分）       |
| et_price_mode             | 扩展终端售价模式                                        | DEFAULT：[缺省与SKU售价一致]<br />CUSTOM：自定义             |
| et_price                  | 扩展终端售价                                            |                                                              |
| profit_sharing_is_default | 是否与SKU设置一致                                       | T1F0                                                         |
| et_profit_sharing_mode    | 扩展分成模式                                            | NONE：无分成模式<br />PERCENT：按金额百分比<br />AMOUNT：按每单 |
| et_profit_sharing_value   | 扩展分成数值                                            |                                                              |
|                           |                                                         |                                                              |
| is_period_price           | 是否应用时间段价格                                      |                                                              |
| ~~is_superimposed~~       | ~~优惠能否叠加使用（1T0F）~~                            | ~~默认为False~~                                              |
|                           |                                                         |                                                              |
| et_price_describe         | 特别价格描述                                            |                                                              |
|                           |                                                         |                                                              |
| create_userid             |                                                         |                                                              |
| create_time               |                                                         |                                                              |
| update_userid             |                                                         |                                                              |
| update_time               |                                                         |                                                              |
| delete_mark               | 删除标识                                                |                                                              |





## 配送中心

### DeliverymanInfo 配送人员信息

| 字段              | 描述                                 | 备注 |
| ----------------- | ------------------------------------ | ---- |
| id                |                                      |      |
| consumer_id       |                                      |      |
| system_user_id    |                                      |      |
| deliveryman_name  | 配送员姓名                           |      |
| deliveryman_phone | 配送员联系方式                       |      |
|                   |                                      |      |
| enable_mark       | 是否启用标志<br />0:启用<br />1:禁用 |      |
|                   |                                      |      |
| create_userid     |                                      |      |
| create_time       |                                      |      |
| update_userid     |                                      |      |
| update_time       |                                      |      |



### DeliverymanStoreRelation 配送人员门店关联信息

| 字段                | 描述 | 备注               |
| ------------------- | ---- | ------------------ |
| id                  |      |                    |
| deliveryman_info_id |      | DeliverymanInfo.Id |
| consumer_id         |      |                    |
| system_user_id      |      |                    |
| store_id            |      |                    |
|                     |      |                    |
| create_userid       |      |                    |
| create_time         |      |                    |
| update_userid       |      |                    |
| update_time         |      |                    |



### OrderDelivery 订单配送信息（配送工单）

仅门店配送订单有此记录，自提订单无需配送

配送路线若有记录，保存于mongoDB

| 字段              | 描述             | 备注 |
| ----------------- | ---------------- | ---- |
| id                |                  |      |
|                   |                  |      |
| delivery_status   | 配送状态         |      |
|                   |                  |      |
| sys_user_id       | 配送员系统用户ID |      |
| deliveryman       | 配送员           |      |
| deliveryman_phone | 配送员联系方式   |      |
|                   |                  |      |
| mongo_route_id    |                  |      |
|                   |                  |      |
| create_userid     |                  |      |
| create_time       |                  |      |
| update_userid     |                  |      |
| update_time       |                  |      |





## 物流运输

### TransOrder 运输订单

配送路线若有记录，保存于mongoDB	

| 字段                 | 描述             | 备注                           |
| -------------------- | ---------------- | ------------------------------ |
| id                   |                  |                                |
| trans_type           | 运输类型         | 采购任务运输<br />订单任务运输 |
| trans_status         | 运输状态         |                                |
|                      |                  |                                |
| drivers_id           |                  |                                |
| cars_id              |                  |                                |
| estimated_start_time | 运输预计开始时间 |                                |
| actual_start_time    | 运输实际开始时间 |                                |
| estimated_end_time   | 运输预计到达时间 |                                |
| actual_end_time      | 运输实际到达时间 |                                |
| estimated_spend_time | 运输预计总耗时   |                                |
| actual_spend_time    | 运输实际总耗时   |                                |
| batch_num            | 批次号           |                                |
| manifest_pic         | 货单图片         |                                |
|                      |                  |                                |
| create_userid        |                  |                                |
| create_time          |                  |                                |
| update_userid        |                  |                                |
| update_time          |                  |                                |



### TransOrderTaskRelation 运输订单任务关联	

| 字段           | 描述 | 备注                  |
| -------------- | ---- | --------------------- |
| id             |      |                       |
| trans_order_id |      |                       |
| pallet_id      |      | CwcOrderTaskPallet.Id |
|                |      |                       |
| create_userid  |      |                       |
| create_time    |      |                       |
| update_userid  |      |                       |
| update_time    |      |                       |



## 商品后处理信息

### StorageDamageTask 货损上报任务

| 字段                | 描述                                                         | 备注                                                         |
| ------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| id                  |                                                              |                                                              |
| task_type           | 任务类型                                                     | 遗失<br />运损<br />破损<br />其它                           |
| task_status         | 任务状态                                                     |                                                              |
|                     |                                                              |                                                              |
| product_list_id     |                                                              | ProviderProductList.Id                                       |
| store_id            |                                                              | StoreInfo.Id                                                 |
| store_storage_id    |                                                              | StoreStorage.Id                                              |
|                     |                                                              |                                                              |
| cwc_id              |                                                              | CwcInfo.Id                                                   |
| cwc_storage_id      |                                                              | CwcStorage.Id                                                |
| cwc_sub_storage _id |                                                              | CwcSubStorage.Id                                             |
| storage_type        | 订单调配库存类型<br />CWC_STORAGE：中央仓库存<br />STORE_STORAGE：门店库存 |                                                              |
| task_id             | CwcProviderTask<br />CwcOrderTask                            | CWC_STORAGE-->CwcProviderTask<br />STORE_STORAGE-->CwcOrderTask |
| record_id           | CwcStorageRecord<br />StoreStorageRecord                     | CWC_STORAGE-->CwcStorageRecord<br />STORE_STORAGE-->StoreStorageRecord |
| quantity            | 变更发生数量                                                 | 入库为正数，出库为负数<br />（便于后续汇总统计，与type减少耦合） |
| pics_url            |                                                              |                                                              |
| task_describe       |                                                              |                                                              |
|                     |                                                              |                                                              |
| audit_status        | 审核状态                                                     |                                                              |
| audit_userid        | 审核人                                                       |                                                              |
| audit_time          |                                                              |                                                              |
| audit_reason        |                                                              |                                                              |
|                     |                                                              |                                                              |
| create_userid       |                                                              |                                                              |
| create_time         |                                                              |                                                              |
| update_userid       |                                                              |                                                              |
| update_time         |                                                              |                                                              |



### StorageConvertTask 库存转换任务	

| 字段                 | 描述                                                         | 备注                               |
| -------------------- | ------------------------------------------------------------ | ---------------------------------- |
| id                   |                                                              |                                    |
| task_type            | 任务类型                                                     |                                    |
| task_status          | 任务状态                                                     |                                    |
|                      |                                                              |                                    |
| storage_type         | 订单调配库存类型<br />CWC_STORAGE：中央仓库存<br />STORE_STORAGE：门店库存 | 调度对象                           |
| cwc_id               |                                                              | CwcInfo.Id                         |
| cwc_storage_id       |                                                              | CwcStorage.Id                      |
| store_id             |                                                              |                                    |
|                      |                                                              |                                    |
| storage_id_from      |                                                              | CwcSubStorage.Id / StoreStorage.Id |
| product_list_id_from | 商品名称                                                     |                                    |
| storage_id_to        |                                                              | CwcSubStorage.Id / StoreStorage.Id |
| product_list_id_to   | 商品名称                                                     |                                    |
|                      |                                                              |                                    |
| convert_scale        | 转换比例（m:n）                                              | 如2:12，from库存扣2，to库存增12    |
|                      |                                                              |                                    |
| audit_status         | 审核状态                                                     |                                    |
| audit_userid         | 审核人                                                       |                                    |
| audit_time           |                                                              |                                    |
| audit_reason         |                                                              |                                    |
| task_describe        |                                                              |                                    |
|                      |                                                              |                                    |
| create_userid        |                                                              |                                    |
| create_time          |                                                              |                                    |
| update_userid        |                                                              |                                    |
| update_time          |                                                              |                                    |



### StorageCountPlan 库存盘点计划

与StorageCountTask对象呈1:N组合关系

| 字段                  | 描述                                                         | 备注                                             |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------------ |
| id                    |                                                              |                                                  |
| plan_name             |                                                              |                                                  |
| plan_type             | 计划类型                                                     |                                                  |
| plan_status           | 计划状态<br />PENDING：盘点中<br />CHECKING：复核中<br />SUCCESS：提交成功<br />FAILURE：提交失败<br />CANCELED：已取消 |                                                  |
|                       |                                                              |                                                  |
| storage_type          | 库存类型<br />CWC_STORAGE：中央仓库存<br />STORE_STORAGE：门店库存 |                                                  |
| cwc_id                |                                                              | CwcInfo.Id                                       |
| store_id              |                                                              |                                                  |
|                       |                                                              |                                                  |
| check_times           | 盘点计划需复核次数                                           |                                                  |
|                       |                                                              |                                                  |
| sku_count             | 盘点商品个数（合计）                                         |                                                  |
| count_before_quantity | 盘前数量（合计）                                             | （提交盘点时写入）                               |
| count_after_quantity  | 盘后数量（合计）                                             | （提交盘点时写入）                               |
| change_quantity       | 变更发生数量（合计）<br />（正负数）                         |                                                  |
| change_percent        | 变更发生比例（合计）<br />（正负数）                         | change_quantity/count_before_quantity<br />*100% |
|                       |                                                              |                                                  |
| plan_describe         | 盘点计划描述                                                 | 提交时输入                                       |
|                       |                                                              |                                                  |
| create_userid         |                                                              |                                                  |
| create_time           |                                                              |                                                  |
| update_userid         |                                                              |                                                  |
| update_time           |                                                              |                                                  |



### StorageCountTask 库存盘点任务

执行盘点时，建议现有剩余库存数量全锁，盘点后锁定数量全解锁

需提供近N天未盘点的商品查询，进行查询关联StorageCountPlan：相应侧库存与提交成功的库存任务以update_time匹配	

| 字段                  | 描述                                                         | 备注                                                         |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| id                    |                                                              |                                                              |
| task_type             | 任务类型                                                     |                                                              |
| task_status           | 任务状态<br />PENDING：盘点中<br />CHECKING：复核中<br />CHECKED：复核完成<br />SUCCESS：提交成功<br />FAILURE：提交失败<br />CANCELED：已取消 |                                                              |
|                       |                                                              |                                                              |
| storage_type          | 库存类型<br />CWC_STORAGE：中央仓库存<br />STORE_STORAGE：门店库存 |                                                              |
| product_list_id       |                                                              |                                                              |
| cwc_id                |                                                              | CwcInfo.Id                                                   |
| cwc_Storage _id       |                                                              | CwcStorage.Id                                                |
| cwc_sub_storage _id   |                                                              | CwcSubStorage.Id                                             |
| store_id              |                                                              |                                                              |
| store_storage_id      |                                                              | StoreStorage.Id                                              |
|                       |                                                              |                                                              |
| check_times           | 盘点计划需复核次数                                           |                                                              |
| checked_times         | 盘点计划已复核次数                                           |                                                              |
| last_check_userid     | 最后复核人                                                   |                                                              |
| last_check_time       | 最后复核时间                                                 |                                                              |
|                       |                                                              |                                                              |
| count_before_quantity | 盘前数量                                                     | 执行时需与相应库存侧<br />current_stock_quantity对比<br />（提交盘点时写入） |
| count_after_quantity  | 盘后数量                                                     | （提交盘点时写入）                                           |
| change_quantity       | 变更发生数量<br />（正负数）                                 |                                                              |
| change_percent        | 变更发生比例<br />（正负数）                                 | change_quantity/count_before_quantity<br />*100%             |
| change_percent_match  | 变更发生比例描述                                             |                                                              |
| task_describe         |                                                              | 出现差异时必录                                               |
|                       |                                                              |                                                              |
| count_plan_id         | 盘点计划ID                                                   | StorageCountPlan.Id                                          |
| record_id             | CwcStorageRecord<br />StoreStorageRecord                     | CWC_STORAGE-->CwcStorageRecord<br />STORE_STORAGE-->StoreStorageRecord |
|                       |                                                              |                                                              |
| create_userid         |                                                              |                                                              |
| create_time           |                                                              |                                                              |
| update_userid         |                                                              |                                                              |
| update_time           |                                                              |                                                              |





## 基础信息

### ProductCategory 商品分类	

| 字段           | 描述         | 备注                                   |
| -------------- | ------------ | -------------------------------------- |
| id             |              |                                        |
| category_type  | 分类类型     | 预留                                   |
| category_name  | 分类名称     |                                        |
| enable_mark    | 启用禁用标识 |                                        |
| index_location | 首页位置     | 仅一级分类有<br />col1-1：第一列第一个 |
| pic_url        | 品类LOGO图   |                                        |
| parent_id      | 上级id       |                                        |
| is_deleted     | 删除标识     |                                        |





## 订单信息

### PayInfo 支付订单信息	

| 字段                  | 描述                                                         | 备注                            |
| --------------------- | ------------------------------------------------------------ | ------------------------------- |
| id                    |                                                              | 根据系统全局规则生成            |
| consumer_id           |                                                              | ConsumerInfo.Id                 |
| ~~store_id~~          |                                                              |                                 |
| pay_status            | 支付状态                                                     |                                 |
| pay_type              | 支付类型                                                     | ONLINE：线上<br />OFFLINE：线下 |
| pay_way               | 支付方式<br />CASH：现金<br />WEPAY：微信<br />ALIPAY_APP：支付宝APP<br />ALIPAY_FACE：支付宝人脸<br />CARD：刷卡 |                                 |
| order_quantity        | 订单数量                                                     |                                 |
| package_quantity      | 包裹数量                                                     |                                 |
| weight_total          | 合计重量                                                     |                                 |
| pre_pay_amount        | 预支付金额（合计）                                           |                                 |
| discount_amount       | 折扣金额（合计）                                             | 会员折扣                        |
| coupon_amount         | 优惠卷抵扣金额（合计）                                       |                                 |
| coupon_ids            | 优惠卷ID集合                                                 | 数组                            |
| coupon_amounts        | 优惠卷金额集合                                               | 数组<br />discount_amount       |
| voucher_amount        | 抵扣券抵扣金额（合计）                                       |                                 |
| voucher_ids           | 抵扣券ID集合                                                 | 数组                            |
| voucher_amounts       | 抵扣券金额集合                                               | 数组<br />discount_amount       |
| delivery_fee          | 配送费                                                       |                                 |
| refund_amount         | 退款金额（商品金额）                                         |                                 |
| refund_delivery_fee   | 退款配送费（配送费）                                         |                                 |
| actual_pay_amount     | 实支付金额（合计）                                           |                                 |
|                       |                                                              |                                 |
| pay_time              | 支付时间                                                     |                                 |
| 3rd_sn                | 三方流水号                                                   |                                 |
| ums_request_id        | 银联请求操作系统流水号                                       | srcReqId                        |
| ums_request_message   | 银联请求报文内容                                             |                                 |
|                       |                                                              |                                 |
| pos_device_id         |                                                              | PosDeviceInfo.Id                |
| is_pay_behalf         | 是否代付（1T0Fd）                                            |                                 |
|                       |                                                              |                                 |
| invoices_task_id      | 发票申请任务ID                                               | InvoicesTask.Id                 |
| is_invoiced           | 是否已开票                                                   |                                 |
| electronic_invoice_no | 电子发票号码                                                 |                                 |
| invoice_total_amount  | 开票金额                                                     |                                 |
|                       |                                                              |                                 |
| cash_collect_amount   | 收取现金金额                                                 |                                 |
| cash_change_amount    | 找零现金金额                                                 |                                 |
|                       |                                                              |                                 |
| create_userid         |                                                              |                                 |
| create_time           |                                                              |                                 |
| update_userid         |                                                              |                                 |
| update_time           |                                                              |                                 |



### PackageInfo 包裹订单信息	

| 字段                  | 描述                                                         | 备注                                                         |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| id                    |                                                              | 根据系统全局规则生成                                         |
| consumer_id           |                                                              | ConsumerInfo.Id                                              |
| payinfo_id            |                                                              | PayInfo.Id                                                   |
| store_id              |                                                              |                                                              |
| provider_model        | 供应商分类（不可变更）                                       | SUPPLIER：供货商（自营）<br />MERCHANT：商家                 |
| package_status        | 包裹状态                                                     |                                                              |
| package_type          | 包裹类型<br />STORE_COMMON：门店通用<br />STORE_CWC：仓储调货<br />CWC_EXPRESS：仓储直发（工厂店）<br />SUPPLIER_DSHIP：供应商代发<br />MERCHANT_DELIVER：商家配送<br />MERCHANT_LOGISTIC：商家快递 |                                                              |
| provider_id           |                                                              |                                                              |
| deliver_promise       | 发货时效承诺                                                 | ProviderInfo.merchant_delivery_promise<br />ProviderInfo.merchant_logistic_promise<br />ProviderInfo.supplier_logistic_promise |
| order_quantity        | 订单数量                                                     |                                                              |
|                       |                                                              |                                                              |
| delivery_way          | 配送方式<br />DELIVERY：送货上门<br />PICKUP：自提           |                                                              |
| storage_type          | 订单调配库存类型<br />CWC_STORAGE：中央仓库存<br />STORE_STORAGE：门店库存 | storageType 库存类型/包裹类型  "store_storage","门店货")  "central_storage","中央仓货"),<br/>"provider_express","供应商直发"),<br/>"merchant_logistic","商家快递"),<br/>"plant_express","云商直发"), |
|                       |                                                              |                                                              |
| order_start_time      | 下单时间（开始）                                             |                                                              |
| order_end_time        | 下单时间（结束）                                             |                                                              |
| delivery_start_time   | 送达时间（开始）                                             |                                                              |
| delivery_end_time     | 送达时间（结束）                                             |                                                              |
| pickup_start_time     | 自提时间（开始）                                             |                                                              |
| pickup_end_time       | 自提时间（开始）                                             |                                                              |
|                       |                                                              |                                                              |
| address               | 收货地址                                                     |                                                              |
| address_lng           | 收货地址经度                                                 |                                                              |
| address_lat           | 收货地址纬度                                                 |                                                              |
| receiver_name         | 接收人姓名                                                   |                                                              |
| receiver_phone        | 接收人电话                                                   |                                                              |
| confirm_delivery_mark | 确认送达标识                                                 |                                                              |
| confirm_delivery_time | 确认送达时间                                                 |                                                              |
| confirm_mark          | 确认收货标识                                                 |                                                              |
| confirm_time          | 确认收货时间                                                 |                                                              |
|                       |                                                              |                                                              |
| order_delivery_id     |                                                              | OrderDelivery.Id                                             |
| logistic_com_no       | 快递公司编号                                                 | 对应字典编码                                                 |
| logistic_code         | 快递单号                                                     | LogisticCode                                                 |
| mongo_route_id        | 快递单号轨迹                                                 |                                                              |
|                       |                                                              |                                                              |
| distributed           |                                                              | 分布式存储标识<br />如24Q2（24年第二季度）                   |
| create_userid         |                                                              |                                                              |
| create_time           |                                                              |                                                              |
| update_userid         |                                                              |                                                              |
| update_time           |                                                              |                                                              |





### OrderInfo 商品订单信息	

| 字段                  | 描述                                                         | 备注                                                         |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| id                    |                                                              | 根据系统全局规则生成                                         |
| consumer_id           |                                                              | ConsumerInfo.Id                                              |
| package_id            |                                                              | PackageInfo.Id                                               |
| order_type            | 订单类型                                                     | ONLINE：线上<br />OFFLINE：线下                              |
| provider_model        | 供应商分类（不可变更）                                       | SUPPLIER：供货商（自营）<br />MERCHANT：商家                 |
| order_status          | 订单状态                                                     |                                                              |
| payinfo_id            |                                                              | PayInfo.Id                                                   |
| store_id              |                                                              |                                                              |
| product_list_id       |                                                              | ProviderProductList.Id                                       |
| provider_id           |                                                              | ProviderProductList.provider_id                              |
| product_code          |                                                              | ProviderProductList.product_code                             |
| et_product_code       | 商品扩展价格编码                                             | StoreProductExtend.et_product_code                           |
| store_product_id      |                                                              | StoreProduct.Id                                              |
| product_list_price_id |                                                              | ProductListPrice.Id                                          |
| events_price_tmpl_id  |                                                              | EventsPriceTmpl.Id                                           |
|                       |                                                              |                                                              |
| product_price         | 商店售价（单价）<br />--门店自定义<br />--平台设定<br />--活动设定 | StoreProduct.store_custom_price<br />ProductListPrice.basic_consumer_price<br />EventsPriceTmpl.events_price |
| quantity              | 数量                                                         |                                                              |
| total_amount          | 原合计价格（合计）                                           |                                                              |
| period_amount         | 时段折扣金额（合计）                                         |                                                              |
| coupon_amount         | 优惠卷抵扣金额（合计）                                       |                                                              |
| voucher_amount        | 抵扣券卷抵扣金额（合计）                                     |                                                              |
| discount_amount       | 企业折扣金额（合计）                                         | 企业VIP折扣金额                                              |
| actual_total_amount   | 实际合计价格（合计）                                         |                                                              |
| ~~dine_status~~       | ~~加工标识~~                                                 | ~~待加工<br />加工中<br />已加工~~                           |
| after_sales_mark      | 售后标识                                                     |                                                              |
| after_sales_order_id  | 售后订单ID                                                   |                                                              |
| after_sales_type      | 售后类型：<br />REFUND：仅退款<br />EXCHANGE：换货<br />RETURN_REFUND：退货且退款<br />PART_RETURN_REFUND：部分退货且退款 |                                                              |
| after_sales_status    | 售后状态                                                     |                                                              |
| storage_type          | 订单调配库存类型<br />CWC_STORAGE：中央仓库存<br />STORE_STORAGE：门店库存 |                                                              |
| cwc_id                | 中央仓ID                                                     | CwcInfo.Id                                                   |
| cwc_storage_id        | 中央仓库存ID                                                 | CwcStorage.Id                                                |
|                       |                                                              | ~~CwcSubStorage.Id<br />（子库存可合并出库，取消记录）~~     |
| order_task_id         | 生产订单任务ID                                               | CwcOrderTask.Id                                              |
| store_storage_id      | 门店库存ID                                                   | StoreStorage.Id                                              |
|                       |                                                              |                                                              |
| events_info_id        | 活动ID                                                       | EventsInfo.Id                                                |
|                       |                                                              |                                                              |
| create_userid         |                                                              |                                                              |
| create_time           |                                                              |                                                              |
| update_userid         |                                                              |                                                              |
| update_time           |                                                              |                                                              |



### PayRecord 支付记录信息

PayInfo与PayRecord形成1:N的关系。因一个支付订单，导致多次退款等原因。

（后台管理系统发起的暂仅支持全额退）

若使用三方支付，需记录三方流水号。	

| 字段                 | 描述              | 备注                                       |
| -------------------- | ----------------- | ------------------------------------------ |
| id                   |                   |                                            |
| consumer_id          |                   | ConsumerInfo.Id                            |
| pay_info_id          |                   | PayInfo.Id                                 |
| order_id             |                   | OrderInfo.Id                               |
| amount               | 发生金额          | 正负——<br />付钱正数<br />退款负数         |
|                      |                   |                                            |
| after_sales_order_id |                   | AfterSalesOrder.Id                         |
| pay_device_no        | 支付设备唯一标识  |                                            |
| is_pay_behalf        | 是否代付（1T0Fd） |                                            |
| 3rd_sn               | 三方流水号        |                                            |
| distributed          |                   | 分布式存储标识<br />如24Q2（24年第二季度） |
| create_userid        |                   |                                            |
| create_time          |                   |                                            |
| update_userid        |                   |                                            |
| update_time          |                   |                                            |



### AfterSalesOrder 售后订单信息

| 字段                | 描述                                                         | 备注                                         |
| ------------------- | ------------------------------------------------------------ | -------------------------------------------- |
| id                  |                                                              |                                              |
| consumer_id         |                                                              | ConsumerInfo.Id                              |
| order_id            |                                                              |                                              |
| store_id            |                                                              |                                              |
| provider_model      | 供应商分类（不可变更）                                       | SUPPLIER：供货商（自营）<br />MERCHANT：商家 |
| provider_id         |                                                              |                                              |
| product_list_id     |                                                              | ProviderProductList.Id                       |
| after_sales_type    | 售后类型：<br />REFUND：仅退款<br />EXCHANGE：换货<br />RETURN_REFUND：退货且退款<br />PART_RETURN_REFUND：部分退货且退款 |                                              |
| after_sales_status  | 售后状态                                                     |                                              |
| is_auto_audit       | 是否自动审核标识                                             | （OrderInfo.order_status）                   |
| audit_status        | 审核状态                                                     |                                              |
| audit_userid        | 审核人                                                       |                                              |
| audit_time          |                                                              |                                              |
| audit_reason        |                                                              |                                              |
|                     |                                                              |                                              |
| actual_total_amount | 订单实际合计价格（合计）                                     | OrderInfo.actual_total_amount                |
| refund_quantity     | 退款数量                                                     |                                              |
| refund_amount       | 退款金额                                                     |                                              |
| refund_reason       | 退款原因                                                     |                                              |
| refund_pics         | 退款附件                                                     |                                              |
| address             | 退货地址                                                     |                                              |
| receiver_name       | 退货接收人姓名                                               |                                              |
| receiver_phone      | 退货接收人电话                                               |                                              |
| logistic_com_no     | 快递公司编号                                                 | 对应字典编码                                 |
| logistic_code       | 退货快递单号                                                 |                                              |
| mongo_route_id      | 快递单号轨迹                                                 |                                              |
|                     |                                                              |                                              |
| create_userid       |                                                              |                                              |
| create_time         |                                                              |                                              |
| update_userid       |                                                              |                                              |
| update_time         |                                                              |                                              |



### OrderProfit 订单利润信息	

供应商计算应以分成作为计算模式，而门店计算应以分润作为计算模式

| 字段                          | 描述                   | 备注                                                         |
| ----------------------------- | ---------------------- | ------------------------------------------------------------ |
| id                            |                        |                                                              |
| provider_model                | 供应商分类（不可变更） | SUPPLIER：供货商（自营）<br />MERCHANT：商家                 |
| payinfo_id                    |                        |                                                              |
| order_id                      |                        |                                                              |
| product_list_id               |                        | ProviderProductList.Id                                       |
| provider_id                   |                        | ProviderProductList.provider_id                              |
| order_type                    | 订单类型               | ONLINE：线上<br />OFFLINE：线下                              |
| store_id                      |                        |                                                              |
| provider_wallet_account       | 供应商钱包账户         | ProviderWalletAccount.Id                                     |
| provider_wallet_account_no    |                        | mid                                                          |
| store_wallet_account          | 门店钱包账户           | StoreWalletAccount.Id                                        |
| store_wallet_account_no       |                        |                                                              |
| base_wallet_account           | 平台钱包账户           | BaseWalletAccount.Id                                         |
| base_wallet_account_no        |                        |                                                              |
|                               |                        |                                                              |
| provide_profit_sharing_mode   | 分成模式               | NONE：无分成模式<br />PERCENT：按金额百分比<br />AMOUNT：按每单 |
| provider_profit_sharing_value | 分成数值               |                                                              |
|                               |                        |                                                              |
| store_profit_sharing_mode     | 分润模式               | NONE：无分成模式<br />PERCENT：按金额百分比<br />AMOUNT：按每单 |
| store_profit_sharing_value    | 分润数值               |                                                              |
|                               |                        |                                                              |
| events_info_id                | 活动ID                 | 用于判断是否活动订单                                         |
| events_price                  | 活动销售价             |                                                              |
| events_cost                   |                        | EventsProductRelation.events_cost <br />EventsPriceTmpl.events_cost |
|                               |                        |                                                              |
| provider_settlement_price     | 供应商结算价           | 现阶段指向ProductListPrice.basic_consumer_price              |
| quantity                      | 数量                   | OrderInfo.quantity                                           |
| provider_settlement_amount    | 供应商结算金额         | provider_settlement_price * quantity                         |
| total_amount                  | 原合计价格（合计）     | OrderInfo.total_amount                                       |
| actual_total_amount           | 实际合计价格（合计）   | OrderInfo.actual_total_amount                                |
| to_provider_amount            | 划至供应商利润         | 按百分比：以provider_settlement_amount为基准计算利润<br />OR<br />按每单：provider_profit_sharing_value * quantity<br />OR<br />活动：以events_cost * quantity为取值（活动结算） |
| to_store_amount               | 划至门店利润           | （actual_total_amount-to_provider_amount）为基准计算利润<br />负数取0<br />按每单，正常结算 |
| profit_amount                 |                        | actual_total_amount-(to_provider_amount+to_store_amount)     |
|                               |                        |                                                              |
| is_countable                  | 是否可统计             | 当订单完结置为可统计                                         |
| is_settlement                 | 是否结算               | 预留                                                         |
|                               |                        |                                                              |
| tax_category_id               |                        | ProductTaxCategory.Id                                        |
| tax_category_code             |                        | ProductTaxCategory.Code                                      |
| tax_rate                      |                        | ProductTaxCategory.tax_rate                                  |
| ~~invoice_total_amount~~      | 开票金额               |                                                              |
|                               |                        |                                                              |
| provider_settlement_sno       | 供应商结算流水号       | 支付分账的子订单号                                           |
| store_settlement_sno          | 门店结算流水号         | 支付分账的子订单号                                           |
| delivery_fee_settlement_sno   | 运费结算流水号         | 支付分账的子订单号                                           |
| base_settlement_sno           | 总部结算流水号         | 支付分账的子订单号                                           |
| provider_exp_amount           | 供应商应发生金额       | 首次发生；正负数                                             |
| provider_act_amount           | 供应商实发生金额       | 首次发生；正负数                                             |
| store_exp_amount              | 门店应发生金额         | 首次发生；正负数                                             |
| store_act_amount              | 门店实发生金额         | 首次发生；正负数                                             |
| base_exp_amount               | 总部应发生金额         | 首次发生；正负数                                             |
| base_act_amount               | 总部实发生金额         | 首次发生；正负数                                             |
|                               |                        |                                                              |
| ~~distributed~~               |                        | ~~分布式存储标识<br />如24Q2（24年第二季度）~~               |
| create_userid                 |                        |                                                              |
| create_time                   |                        |                                                              |
| update_userid                 |                        |                                                              |
| update_time                   |                        |                                                              |





## 供应商订单任务

### ProviderOrderTask 供应商订单任务	

| 字段            | 描述         | 备注                                                         |
| --------------- | ------------ | ------------------------------------------------------------ |
| id              |              |                                                              |
| task_type       | 任务类型     | SUPPLIER_DSHIP：供应商代发<br />MERCHANT_DELIVER：商家配送<br />MERCHANT_LOGISTIC：商家快递 |
| task_status     | 任务状态     | READY：已创建<br />FINISHED：已完成<br />PENDING：发货中<br />CANCELED：已取消<br />REJECTED：已拒绝 |
|                 |              |                                                              |
| provider_id     | 供应商ID     |                                                              |
| provider_model  | 供应商分类   | SUPPLIER：供货商<br />MERCHANT：商家                         |
| deliver_promise | 发货时效承诺 | ProviderInfo.merchant_delivery_promise<br />ProviderInfo.merchant_logistic_promise<br />ProviderInfo.supplier_logistic_promise |
|                 |              |                                                              |
| product_list_id |              | ProviderProductList.Id                                       |
|                 |              |                                                              |
| quantity        | 商品数量     |                                                              |
|                 |              |                                                              |
| order_id        |              |                                                              |
| package_id      |              |                                                              |
|                 |              |                                                              |
| create_userid   |              |                                                              |
| create_time     |              |                                                              |
| update_userid   |              |                                                              |
| update_time     |              |                                                              |



## 发票管理

### InvoicesCompanyInfo 开票主体公司信息	

用于创建开票主体。自动开票，仅可启用一个。

| 字段              | 描述                                                         | 备注                                      |
| ----------------- | ------------------------------------------------------------ | ----------------------------------------- |
| id                |                                                              |                                           |
| company_name      |                                                              |                                           |
| status            | 开票主体公司状态——<br />SUCCESS：创建成功<br />PENDING：等待中（预留）<br />FAILURE：创建失败 |                                           |
| 3rd_company_id    | 三方开票主体公司信息ID                                       |                                           |
|                   |                                                              |                                           |
| org_code          | 组织机构代码                                                 |                                           |
| ~~tax_rate~~      | 税率                                                         |                                           |
| ~~tax_area_code~~ | 税率地区编码                                                 |                                           |
|                   |                                                              |                                           |
| auto_enable_mark  | 自动开票主体启用标识                                         | 仅可开启一个<br />status非SUCCESS不可启用 |
|                   |                                                              |                                           |
| create_userid     |                                                              |                                           |
| create_time       |                                                              |                                           |
| update_userid     |                                                              |                                           |
| update_time       |                                                              |                                           |



### InvoicesTask 开票申请任务	

为了便于用户操作，以及状态核对，发票申请任务将与payinfo为一对一的关系，实际商品取Payinfo中的所有OrderInfo

| 字段                  | 描述                                              | 备注                               |
| --------------------- | ------------------------------------------------- | ---------------------------------- |
| id                    |                                                   |                                    |
| consumer_id           |                                                   | ConsumerInfo.Id                    |
| task_status           | 任务状态                                          |                                    |
| ~~3rd_task_id~~       | 三方任务ID                                        |                                    |
|                       |                                                   |                                    |
| payinfo_id            | payinfo_id                                        |                                    |
| invoice_status        | 发票状态                                          |                                    |
|                       |                                                   |                                    |
| actual_pay_amount     | 支付订单实际支付金额                              | payinfo.actual_pay_amount          |
| invoice_total_amount  | 实际开票总金额<br />=payinfo.invoice_total_amount | =payinfo.invoice_total_amount      |
| electronic_invoice_no | 电子发票号码                                      |                                    |
|                       |                                                   |                                    |
| company_id            | 开票主体公司ID                                    | InvoicesCompanyInfo.Id             |
| 3rd_company_id        | 三方开票主体公司信息ID                            | InvoicesCompanyInfo.3rd_company_id |
| company_name          | 开票主体公司名称                                  | InvoicesCompanyInfo.Name           |
| ~~tax_rate~~          | ~~税率~~                                          | ~~InvoicesCompanyInfo.Tax_rate~~   |
|                       |                                                   |                                    |
| buyer_type            | 购方身份类型                                      | COMPANY：企业<br />PERSONAL：个人  |
| buyer_name            | 购方名称                                          |                                    |
| buyer_org_code        | 组织机构代码                                      |                                    |
| buyer_email           | 购方接收发票邮箱地址                              |                                    |
|                       |                                                   |                                    |
| task_message          |                                                   | 发票开具结果备注                   |
|                       |                                                   |                                    |
| invoice_url           | 上传发票url                                       |                                    |
|                       |                                                   |                                    |
| create_userid         |                                                   |                                    |
| create_time           |                                                   |                                    |
| update_userid         |                                                   |                                    |
| update_time           |                                                   |                                    |





## 财务信息

当前支付结算体系主要按照银联体系执行

- 钱包账户中的wallet_account_no，将对应银联的商户merNo/mid
- 账户明细中，将汇总单次Payinfo中所有的OrderInfo的对应供应商侧、门店侧、总部侧的分成或分润
- 不同账户的明细ID，应可直接区分账户类型
- 订单下单或退款结算时，若任一侧账户异常，需给予明确提示，以便迅速排查



### ProviderWalletAccount 供应商钱包账户	

| 字段                 | 描述           | 备注                                             |
| -------------------- | -------------- | ------------------------------------------------ |
| id                   |                | 以PR开头                                         |
| wallet_account_no    | 账号no.        | merNo/mid                                        |
| wallet_account_name  | 账号主体名称   |                                                  |
| provider_id          |                |                                                  |
| account_type         |                |                                                  |
| enable_mark          | 启用禁用标识   | 暂时支持一个<br />（一个供应商有且启用一个账户） |
|                      |                |                                                  |
| current_exp_balance  | 应存当前余额   |                                                  |
| current_act_balance  | 实存当前余额   |                                                  |
| current_diff_balance | 差额当前余额   |                                                  |
| reserve_balance      | 预留金额       |                                                  |
|                      |                |                                                  |
| bank_card_no         | 绑定银行卡号   |                                                  |
| yl_com_no            | 银联资管企业号 |                                                  |
|                      |                |                                                  |
| create_userid        |                |                                                  |
| create_time          |                |                                                  |
| update_userid        |                |                                                  |
| update_time          |                |                                                  |



### ProviderAccountRecord 供应商钱包明细	

| 字段                 | 描述                                                         | 备注                                                     |
| -------------------- | ------------------------------------------------------------ | -------------------------------------------------------- |
| id                   |                                                              | 以PR开头+YYMMDDHHMMSS+XXXX                               |
| provider_id          |                                                              |                                                          |
| wallet_account_id    |                                                              | ProviderWalletAccount.Id                                 |
| wallet_account_no    |                                                              | ProviderWalletAccount.wallet_account_no<br />(merNo/mid) |
|                      |                                                              |                                                          |
| record_type          | 明细类型<br />ORDER_CONSUME：订单消费<br />DELIVERY_FEE：配送费<br />DT_CASH：提现（资管划付）<br />IT_CASH：提现（资管分账）<br />TASK：任务 |                                                          |
| change_dir           |                                                              | IN：入账（消费）<br />OUT：出账（退款）                  |
|                      |                                                              |                                                          |
| exp_amount           | 应发生金额                                                   | 正负数                                                   |
| act_amount           | 实发生金额                                                   | 正负数                                                   |
| diff_amount          | 发生金额差额                                                 | 正负数 （exp_amount-act_amount）                         |
|                      |                                                              |                                                          |
| current_exp_balance  | 应存当前余额                                                 |                                                          |
| last_exp_balance     | 应存上次余额                                                 |                                                          |
| current_act_balance  | 实存当前余额                                                 |                                                          |
| last_act_balance     | 实存上次余额                                                 |                                                          |
| current_diff_balance | 差额当前余额                                                 |                                                          |
| last_diff_balance    | 差额上次余额                                                 |                                                          |
|                      |                                                              |                                                          |
| bank_card_no         | 操作银行卡号                                                 |                                                          |
| record_describe      | 明细描述                                                     |                                                          |
|                      |                                                              |                                                          |
| relate_record_id     | 关联明细ID                                                   | （明细ID应可根据标识区分账户类型）                       |
| task_id              |                                                              | AccountTask.Id                                           |
|                      |                                                              |                                                          |
| 3rd_order_id         | 三方订单号                                                   |                                                          |
| 3rd_suborder_id      | 三方子订单号                                                 |                                                          |
|                      |                                                              |                                                          |
| create_userid        |                                                              |                                                          |
| create_time          |                                                              |                                                          |
| update_userid        |                                                              |                                                          |
| update_time          |                                                              |                                                          |



### StoreWalletAccount 门店钱包账户	

| 字段                 | 描述           | 备注                                             |
| -------------------- | -------------- | ------------------------------------------------ |
| id                   |                | 以ST开头                                         |
| wallet_account_no    | 账号no.        | merNo/mid                                        |
| wallet_account_name  | 账号主体名称   |                                                  |
| store_id             |                |                                                  |
| account_type         |                |                                                  |
| enable_mark          | 启用禁用标识   | 暂时支持一个<br />（一个供应商有且启用一个账户） |
|                      |                |                                                  |
| current_exp_balance  | 应存当前余额   |                                                  |
| current_act_balance  | 实存当前余额   |                                                  |
| current_diff_balance | 差额当前余额   |                                                  |
| reserve_balance      | 预留金额       |                                                  |
|                      |                |                                                  |
| bank_card_no         | 绑定银行卡号   |                                                  |
| yl_com_no            | 银联资管企业号 |                                                  |
|                      |                |                                                  |
| create_userid        |                |                                                  |
| create_time          |                |                                                  |
| update_userid        |                |                                                  |
| update_time          |                |                                                  |



### StoreAccountRecord 门店钱包明细	

| 字段                 | 描述                                                         | 备注                                                  |
| -------------------- | ------------------------------------------------------------ | ----------------------------------------------------- |
| id                   |                                                              | 以ST开头+YYMMDDHHMMSS+XXXX                            |
| store_id             |                                                              |                                                       |
| wallet_account_id    |                                                              | StoreWalletAccount.Id                                 |
| wallet_account_no    |                                                              | StoreWalletAccount.wallet_account_no<br />(merNo/mid) |
|                      |                                                              |                                                       |
| record_type          | 明细类型<br />ORDER_CONSUME：订单消费<br />DELIVERY_FEE：配送费<br />DT_CASH：提现（资管划付）<br />IT_CASH：提现（资管分账）<br />TASK：任务 |                                                       |
| change_dir           |                                                              | IN：入账（消费）<br />OUT：出账（退款）               |
|                      |                                                              |                                                       |
| exp_amount           | 应发生金额                                                   | 正负数                                                |
| act_amount           | 实发生金额                                                   | 正负数                                                |
| diff_amount          | 发生金额差额                                                 | 正负数 （exp_amount-act_amount）                      |
|                      |                                                              |                                                       |
| current_exp_balance  | 应存当前余额                                                 |                                                       |
| last_exp_balance     | 应存上次余额                                                 |                                                       |
| current_act_balance  | 实存当前余额                                                 |                                                       |
| last_act_balance     | 实存上次余额                                                 |                                                       |
| current_diff_balance | 差额当前余额                                                 |                                                       |
| last_diff_balance    | 差额上次余额                                                 |                                                       |
|                      |                                                              |                                                       |
| bank_card_no         | 操作银行卡号                                                 |                                                       |
| record_describe      | 明细描述                                                     |                                                       |
|                      |                                                              |                                                       |
| relate_record_id     | 关联明细ID                                                   | （明细ID应可根据标识区分账户类型）                    |
| task_id              |                                                              | AccountTask.Id                                        |
|                      |                                                              |                                                       |
| 3rd_order_id         | 三方订单号                                                   |                                                       |
| 3rd_suborder_id      | 三方子订单号                                                 |                                                       |
|                      |                                                              |                                                       |
| create_userid        |                                                              |                                                       |
| create_time          |                                                              |                                                       |
| update_userid        |                                                              |                                                       |
| update_time          |                                                              |                                                       |



### BaseWalletAccount 总部钱包账户	

| 字段                 | 描述                                    | 备注                               |
| -------------------- | --------------------------------------- | ---------------------------------- |
| id                   |                                         | 以BA开头                           |
| wallet_account_no    | 账号no.                                 | merNo/mid                          |
| wallet_account_name  | 账号主体名称                            |                                    |
|                      |                                         |                                    |
| account_type         | ONLINE：线上账户<br />OFFLINE：线下账户 |                                    |
| enable_mark          | 启用禁用标识                            | 同一账户类型，有且只有一个启用账户 |
|                      |                                         |                                    |
| current_exp_balance  | 应存当前余额                            |                                    |
| current_act_balance  | 实存当前余额                            |                                    |
| current_diff_balance | 差额当前余额                            |                                    |
| reserve_balance      | 预留金额                                |                                    |
|                      |                                         |                                    |
| bank_card_no         | 绑定银行卡号                            |                                    |
| yl_com_no            | 银联资管企业号                          |                                    |
|                      |                                         |                                    |
| create_userid        |                                         |                                    |
| create_time          |                                         |                                    |
| update_userid        |                                         |                                    |
| update_time          |                                         |                                    |



### BaseAccountRecord 总部钱包明细	

| 字段                 | 描述                                                         | 备注                                    |
| -------------------- | ------------------------------------------------------------ | --------------------------------------- |
| id                   |                                                              | 以BA开头+YYMMDDHHMMSS+XXXX              |
| wallet_account_id    |                                                              | BaseWalletAccount.Id                    |
| wallet_account_no    |                                                              | BaseWalletAccount.wallet_account_no     |
|                      |                                                              |                                         |
| record_type          | 明细类型<br />ORDER_CONSUME：订单消费<br />DELIVERY_FEE：配送费<br />DT_CASH：提现（资管划付）<br />IT_CASH：提现（资管分账）<br />TASK：任务 |                                         |
| change_dir           |                                                              | IN：入账（消费）<br />OUT：出账（退款） |
|                      |                                                              |                                         |
| exp_amount           | 应发生金额                                                   | 正负数                                  |
| act_amount           | 实发生金额                                                   | 正负数                                  |
| diff_amount          | 发生金额差额                                                 | 正负数 （exp_amount-act_amount）        |
|                      |                                                              |                                         |
| current_exp_balance  | 应存当前余额                                                 |                                         |
| last_exp_balance     | 应存上次余额                                                 |                                         |
| current_act_balance  | 实存当前余额                                                 |                                         |
| last_act_balance     | 实存上次余额                                                 |                                         |
| current_diff_balance | 差额当前余额                                                 |                                         |
| last_diff_balance    | 差额上次余额                                                 |                                         |
|                      |                                                              |                                         |
| bank_card_no         | 操作银行卡号                                                 |                                         |
| record_describe      | 明细描述                                                     |                                         |
|                      |                                                              |                                         |
| relate_record_id     | 关联明细ID                                                   | （明细ID应可根据标识区分账户类型）      |
| task_id              |                                                              | AccountTask.Id                          |
|                      |                                                              |                                         |
| 3rd_order_id         | 三方订单号                                                   |                                         |
| 3rd_suborder_id      | 三方子订单号                                                 |                                         |
|                      |                                                              |                                         |
| create_userid        |                                                              |                                         |
| create_time          |                                                              |                                         |
| update_userid        |                                                              |                                         |
| update_time          |                                                              |                                         |





### WalletAccountTask 钱包账户任务

钱包操作任务业务流。特殊对类型为TRANSFER转账进行说明，理论上TRANSFER应成对出现，OUT为FROM目标，IN为TO目标。d且WalletAccountTask.transfer_task_id应相互对应存储。

| 字段                | 描述                                                         | 备注                                                         |
| ------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| id                  |                                                              |                                                              |
|                     |                                                              |                                                              |
| wallet_type         | 钱包类型<br />STORE：门店钱包<br />PROVIDER：供应商钱包<br />~~GROCER：菜商钱包~~<br />BASE：总部钱包 |                                                              |
| wallet_account_id   |                                                              |                                                              |
| wallet_account_no   | 账号no.                                                      | merNo/mid                                                    |
|                     |                                                              |                                                              |
| task_type           | 任务类型                                                     | ~~订单结算~~(订单因为自动触发)<br />~~TRANS_FEE：运输费结算~~(暂不开放)<br />~~DELIVERY_FEE：配送费结算~~(订单因为自动触发)<br />~~OTHER：其它结算~~<br />WITHDRAW_CASH：提现（资管划付）<br />CORRECT：冲正平账<br />~~TRANSFER：转账~~(暂不支持)<br />TRANSFER_IT_CASH：提现（资管分账）（转账调账并提现） |
| task_reason         | 任务操作说明                                                 |                                                              |
| task_status         | 任务状态                                                     |                                                              |
| task_describe       | 任务描述                                                     |                                                              |
| audit_status        | 审核状态                                                     |                                                              |
| audit_userid        | 审核人                                                       |                                                              |
| audit_time          |                                                              |                                                              |
| audit_reason        |                                                              |                                                              |
|                     |                                                              |                                                              |
| change_dir          |                                                              | IN：入账<br />OUT：出账                                      |
| correct_type        | 冲正平账类型                                                 | （仅冲正平账）<br />exp：应存<br />act：实存<br />diff：差额 |
| change_amount       | 发生金额                                                     | 支持正负数                                                   |
|                     |                                                              |                                                              |
| bank_card_no        | 操作银行卡号                                                 |                                                              |
| ums_request_id      | 银联请求操作系统流水号                                       | srcReqId                                                     |
| ums_request_message | 银联请求报文内容                                             |                                                              |
|                     |                                                              |                                                              |
| create_userid       |                                                              |                                                              |
| create_time         |                                                              |                                                              |
| update_userid       |                                                              |                                                              |
| update_time         |                                                              |                                                              |



### ~~OrderProfitSettlement 订单结算单~~（预留）

| 字段 | 描述 | 备注 |
| ---- | ---- | ---- |
| id   |      |      |
|      |      |      |
|      |      |      |





## 下载中心

### DownloadCenterList 下载中心列表信息

注：每个用户，仅可允许2个等待排队的文件下载

| 字段              | 描述                                                         | 备注                                                         |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| id                |                                                              |                                                              |
| system_mark       | 系统标识                                                     |                                                              |
| system_component  | 系统组件路由                                                 |                                                              |
| component_name    |                                                              |                                                              |
| component_name_cn |                                                              |                                                              |
|                   |                                                              |                                                              |
| file_status       | 文件状态<br />PENDING：等待排队<br />FINISHED：下载成功<br />FAILURE：下载失败<br />EXPIRED：文件失效 |                                                              |
| file_url          | 文件url                                                      |                                                              |
| file_size         | 文件大小                                                     |                                                              |
| file_expiry_date  | 文件过期日期<br />（默认保留7天）                            | 文件到期自动删除OBS<br />并置空file_url<br />修正file_status |
|                   |                                                              |                                                              |
| create_userid     |                                                              |                                                              |
| create_time       |                                                              |                                                              |
| update_userid     |                                                              |                                                              |
| update_time       |                                                              |                                                              |







## 打印信息

### ProductLabelPrintTask 商品标签打印任务	

| 字段                 | 描述                                           | 备注                                                         |
| -------------------- | ---------------------------------------------- | ------------------------------------------------------------ |
| id                   |                                                |                                                              |
| product_list_id      |                                                | ProviderProductList.Id                                       |
| product_list_name    |                                                | ProviderProductList.Name                                     |
| store_id             |                                                | StoreInfo.Id                                                 |
| lable_tmpl_id        |                                                | （预留）                                                     |
| task_status          | 打印任务状态                                   | SUCCESS：打印成功<br />PENDING：打印中<br />FAILURE：打印失败 |
|                      |                                                |                                                              |
| print_price          | 打印价格                                       |                                                              |
| basic_consumer_price | 基础终端用户价格                               |                                                              |
| store_custom_price   | 门店自定义价格                                 |                                                              |
| events_price         | 活动价格                                       |                                                              |
|                      |                                                |                                                              |
| print_count          | 打印标签数量                                   |                                                              |
| mfg_date             | 生产日期<br />（Manufacture Date）             | YYYY-MM-DD                                                   |
| lis_date             | 上架日期<br />（Listing Date）                 | （预留）                                                     |
| exp_date             | 保质期至/此日期前最佳<br />（Expiration Date） | YYYY-MM-DD                                                   |
|                      |                                                |                                                              |
| create_userid        |                                                |                                                              |
| create_time          |                                                |                                                              |
| update_userid        |                                                |                                                              |
| update_time          |                                                |                                                              |





## 扬声器信息

### SpeakerDeviceInfo 扬声器设备信息	

| 字段          | 描述                                                  | 备注                  |
| ------------- | ----------------------------------------------------- | --------------------- |
| id            |                                                       |                       |
| 3rd_device_id | 三方设备唯一标识                                      | 闪优云喇叭：mucid     |
| object_type   | 供储销类型<br />ALL<br />STORE：门店<br />CWC：中央仓 |                       |
| object_id     | 供储销ID                                              | object_type=ALL时为空 |
| status        | 设备开关状态<br />ON<br />OFF<br />UNKNOWN            |                       |
|               |                                                       |                       |
| speed         | 语速（默认6）                                         |                       |
| intonation    | 语调（默认6）                                         |                       |
| volume        | 音量（默认9）                                         |                       |
| person_voice  | 语音角色（默认0）                                     |                       |
|               |                                                       |                       |
|               |                                                       |                       |
| create_userid |                                                       |                       |
| create_time   |                                                       |                       |
| update_userid |                                                       |                       |
| update_time   |                                                       |                       |



### SpeakerPlayRecord 扬声器播放记录

一个device生成一个播放队列进行播放，注意预留queue的播放间隔

| 字段              | 描述                                                         | 备注                 |
| ----------------- | ------------------------------------------------------------ | -------------------- |
| id                |                                                              |                      |
| speaker_device_id |                                                              | SpeakerDeviceInfo.Id |
| 3rd_device_id     | 三方设备唯一标识                                             | 闪优云喇叭：mucid    |
| play_status       | 播放状态<br />SUCCESS：播放成功<br />PENDING：等待播放<br />FAILURE：播放失败 |                      |
| play_content      | 播放内容（50个字）                                           |                      |
|                   |                                                              |                      |
| message           |                                                              |                      |
| queue_sort        |                                                              |                      |
|                   |                                                              |                      |
| create_userid     |                                                              |                      |
| create_time       |                                                              |                      |
| update_userid     |                                                              |                      |
| update_time       |                                                              |                      |

