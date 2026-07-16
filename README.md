# speedsterApp

商家端（Merchant）

├── 登录认证
│   ├── Login                 登录
│   ├── Logout                退出登录
│   ├── RefreshToken          刷新Token
│   ├── GetProfile            获取个人信息
│   └── UpdateProfile         修改个人信息
│
├── 入驻管理
│   ├── CreateMerchantApply   提交入驻申请
│   ├── GetMyApply            查看申请详情
│   ├── UpdateMerchantApply   修改申请资料
│   ├── CancelMerchantApply   取消申请
│   └── GetApplyProgress      查看审核进度
│
├── 工作台
│   ├── Dashboard             首页统计
│   ├── TodayStatistics       今日统计
│   ├── BusinessStatistics    营业统计
│   └── SalesTrend            销售趋势
│
├── 商家信息
│   ├── GetMerchant           获取商家信息
│   ├── UpdateMerchant        修改商家信息
│   ├── UploadLogo            上传Logo
│   ├── UploadCover           上传封面
│   └── UpdateNotice          修改商家公告
│
├── 门店管理
│   ├── GetStore              门店详情
│   ├── UpdateStore           修改门店信息
│   ├── OpenStore             开始营业
│   ├── CloseStore            暂停营业
│   ├── GetBusinessTime       获取营业时间
│   └── SaveBusinessTime      保存营业时间
│
├── 商品管理
│   ├── CreateCategory        新增分类
│   ├── UpdateCategory        修改分类
│   ├── DeleteCategory        删除分类
│   ├── ListCategory          分类列表
│   │
│   ├── CreateProduct         新增商品
│   ├── UpdateProduct         修改商品
│   ├── DeleteProduct         删除商品
│   ├── ListProduct           商品列表
│   ├── GetProduct            商品详情
│   ├── PutOnShelf            商品上架
│   ├── PutOffShelf           商品下架
│   ├── UpdateStock           修改库存
│   └── BatchUpdateProduct    批量操作商品
│
├── 订单管理
│   ├── ListOrder             订单列表
│   ├── GetOrder              订单详情
│   ├── AcceptOrder           接单
│   ├── RejectOrder           拒单
│   ├── FinishCooking         完成制作
│   ├── CancelOrder           取消订单
│   └── PrintOrder            打印小票
│
├── 配送管理
│   ├── GetDelivery           配送详情
│   ├── CallRider             呼叫骑手
│   ├── DeliveryStatistics    配送统计
│   └── DeliverySetting       配送设置
│
├── 营销中心
│   ├── Coupon                优惠券
│   ├── FullReduction         满减活动
│   ├── Discount              折扣活动
│   ├── Gift                  赠品活动
│   └── ActivityList          活动列表
│
├── 财务中心
│   ├── Settlement            结算记录
│   ├── Bill                  账单
│   ├── Withdraw              提现
│   ├── WithdrawRecord        提现记录
│   └── IncomeStatistics      收入统计
│
├── 消息中心
│   ├── MessageList           消息列表
│   ├── ReadMessage           已读消息
│   └── Announcement          平台公告
│
└── 系统设置
    ├── ChangePassword        修改密码
    ├── NotificationSetting   消息通知设置
    ├── StoreSetting          门店设置
    └── Logout                退出登录
