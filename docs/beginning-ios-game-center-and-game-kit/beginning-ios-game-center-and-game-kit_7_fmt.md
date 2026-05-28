# I, J, H

`IBAction` 方法，55，71，85，170–171，174–175，180

`IBOutlets`，81–82，174

`ID` 字符串，122

`ID` 类型，147

`Image` 属性，69

`imageView`，9–10，13

应用内购买，193–212

- 向应用添加产品，199–202

  - `App IDs`，199

  - 向用户展示产品，202

  - 获取产品列表，200–201

  - 设置，200

- 开发者审批，208–209

- 购买产品，203–207

  - 购买代码，203–204

  - 多个项目，204

  - 处理交易，204–206

  - 恢复此前完成的交易，207

- 收据，209–211

- 在 `iTunes Connect` 中设置应用，195–199

- 提交购买 `GUI` 截图，208

- 测试账户与测试购买，207

- 在 UFO 游戏中，211

`insertSubview` 方法，9

在应用中集成 `Game Center`，19–33

- 验证用户身份，21–26

  - 修改 `GameCenterManager` 类，22–24

    - 从 `UFOViewController` 中修改，24–26

- 好友列表头像，30–31

- `GKLocalPlayer`，28

- 获取好友列表，28–30

- `Sandbox`，26–27

- 测试 `Game Center` 的支持情况，19–21

- 监听状态变化，27–28

- 与玩家交互，31

交互，与 `GKSession` 对象，127

邀请，93–116，126

- 处理收到的邀请，101–103

- 托管比赛，114–116

- `Match GUI`，97–100

- 匹配

  - 自动匹配，104

  - 程序化匹配，105

- 以及配对

  - 常见场景，95–96

  - 使用原因，93–94

- 新的比赛请求，96

- 玩家

  - 玩家活动状态，112–113

  - 将玩家加入比赛，106

  - 玩家属性，108–112

  - 玩家分组，107

  - 重新邀请，106

`Invite Friend` 按钮，98

`inviteHandler` 属性，101–102

`iOS Simulator`，122

`iPod touch`，121，129

`iTunes Connect`

- 在其中配置成就，66–75

  - 修改进度，72–75

  - 展示成就，70–72

- 为 `Game Center` 进行配置，14

- 在其中配置排行榜，37–41

- 入门指南，14–17

- 在其中设置应用，195–199

## L

`LAN` 连接视图，128

`Language` 属性，69

`Leader` 类，110

排行榜，35–62

- 向 UFO 游戏添加分数提交功能，43–45

- 更优的方法，61–62

- 在 `iTunes Connect` 中配置，37–41

- 自定义排行榜，51–56

  - 显示，55–56

  - 过滤结果，54

  - 修改 `GameCenterManager`，53–54

- 在 `Game Center` 中，36–37

- 处理提交分数时的失败情况，46–48

- 重要性，36

- 本地玩家分数，60–61

- 映射玩家 `ID`，56–59

- 提交分数，41–42

- 展示排行榜，48–50

- 设置默认排行榜，42

`loadAchievementsWithCompletionHandler`，72，74，76

`loadFriendsWithCompletionHandler` 方法，29

`loadImageWithCompletionHandler`，87–88

`loadMatchDataWithCompletionHandler` 方法，176–177

`loadPlayersForIdentifiers`，32

`loadScoresWithCompletionHandler` 方法，53，60

本地玩家分数，在排行榜上，60–61

## M

主视图，169

`makeMove` 方法，174–175，179

管理应用内购买按钮，195–196

`Manager` 类，19，28，33

排行榜上的玩家 ID 映射，56–59

`mapPlayerIDtoPlayer` 方法，56，59

匹配图形用户界面，97–100

匹配掩码，110–111

匹配

- 将玩家添加到其中，106

- 托管的，114–116

- 针对的新请求，96

匹配

- 自动地，104

- 编程地，105

`matchMakerViewController`，115，144–145，150

`matchmakerViewController:didFindMatch`，115

`matchmakerViewController.hosted`，115

匹配机制，邀请以及

- 其常见场景，95–96

- 使用原因，93–94

`matchOrSession`，147–151，165

网格/部分网格网络，136

消息，在网络设计中格式化，140

监控玩家状态，用于 Game Center 的语音聊天，186

`movePlayer` 方法，7–8，155

移动牛，UFOs 示例游戏，10–12

购买多个物品，204

静音，用于 Game Center 的语音聊天，185–186

## N

网络设计，131–142

- 格式化消息，140

- 不常见的网络，136

- 预测与外推法，139–140

- 防止作弊和超时相关断连，140–141

- 可靠数据与不可靠数据，136–138

- 仅发送必要数据，138–139

- 网络类型，132–135

  - 客户端-主机网络，134–135

  - 点对点网络，132–133

  - 环形网络，135

- 系统故障时的应对措施，141–142

网络连接，Game Kit，2

开始新游戏，173–174

`newX`，158–159

非消耗性购买，196–197

非续期订阅，197

`NSArray` 类，149

`NSArray` 对象，52，84

`NSData` 对象，46–47，146–149，151，175–177

`NSPropertyListSerialization` 方法，175–177

`NSString`，42，52，56，59，146，148，151，154，157，160

`NSUserDefaults`，205–206，211

`numberOfRowsInSection` 方法，87

## O

排序属性，137

开销，用于 Game Kit 的语音聊天，187

## P

`participantQuitInTurnWithOutcome` 方法，175，179

`participantQuitOutOfTurnWithOutcome` 方法，172，180

`paymentQueue:updatedTransactions` 方法，207

Peer Picker 系统，117–130

- 优势，117–118

- 委托方法，127–130

- 示例，118–120

- `GKSession` 对象交互，127

- 呈现，122–126

- 会话，120–122

点对点网络，132–133

`peerID` 属性，121，127，129

`peerID` 字符串，121

`peerIDString` 属性，145–146，150–151

`peerMatch` 属性，145–146，150–151

`peerPicker` 控制器，128

`peerPickerController`，122–123，128–129，144–145，150

`peerPickerControllerDidCancel`，128

`percentageComplete`，75，81，89

`percentageCompleted`，74

`percentageCompleteOfAchievementWithIdentifier`，77–79，89

`percentComplete`，72–75，77–79，81，90–91

`PercentComplete:` 方法，90

`performSelector` 方法，11–12

Picker 类型，148

`playButtonPressed` 方法，44

`playerGroup`，96，107，112

`playerID`，185–186

`playerNameforID` 方法，58–59

玩家

活动状态，112–113

添加到比赛，106

属性，108–112

分组，107

ID，在排行榜上的映射，56–59

监控状态，用于 Game Center 的语音聊天，186

UFO 示例游戏

添加移动，7–8

绘制，6

使用，31

`playersToInvite` 属性，96，101–102，181

Points 属性，67

`populateAchievementCache`，76–77

提交分数

排行榜，41–42

UFO 示例游戏，43–45

Pre-earned Description 属性，69

预测，在网络设计中，139–140

`presentationLayer` 方法，12–13

呈现排行榜，48–50

向用户呈现产品，202

恢复之前完成的交易，207

Priority 属性，137

`processGameCenterAuthentication` 方法，22，25，29–31

处理交易，204–206

`productArray` 类，201–202，204

产品，添加到应用，199–202

App ID，199

向用户呈现产品，202

获取产品列表，200–201

设置，200

`productsRequest` 方法，200–203

程序化匹配，回合制游戏，180

购买产品，203–207

代码，203–204

多个项目，204

处理交易，204–206

恢复之前完成的交易，207

### ![images](img/square2.jpg) Q

退出，回合制游戏，180

### ![images](img/square2.jpg) R

收据，应用内购买，209–211

`receivedData` 方法，151–155，158，160，162

接收数据，通过网络，150–153

`recordTransactionData` 方法，205–206

重新邀请，106

可靠数据，在网络设计中，136–138

请求，新比赛，96

必要开销，用于 Game Kit 的语音聊天，187

`resetAchievement`，79

恢复之前完成的交易，207

`retrieveAchievementMetadata` 方法，86

Retry 属性，137

环形网络，135

旋转事件，UFO 示例游戏，7

使用，31

### S

- Sandbox，26–27，204，207，209–210

- 得分格式类型，39

- `scores`

    - 添加到 UFO 示例游戏中，43–45

    - 处理提交时的失败情况，46–48

    - 排行榜，41–42

    - 本地玩家在排行榜上，60–61

    - 共享，160

    - UFO 示例游戏，6–7

- 屏幕截图，提交购买 GUI，208

- 通过网络发送数据，147–150

- 在网络设计中发送所需信息，138–139

- `sendString` 方法，147–148

- 使用服务器托管比赛，114–116

- `sessionForConnectionType`，128

- `sessionID` 属性，122，127–128

- `sessionMode` 属性，127

- 会话

    - 音频

        - Game Center 的语音聊天，184

        - Game Kit 的语音聊天，187

    - 点对点选择器系统，120–122

- `setupVoiceChat` 方法，189

- `sharedAccelerometer`，5–6

- `sharedMatchmaker` 方法，101–102，105–106，112，115

- 共享得分，160

- `shouldAutorotateToInterfaceOrientation`，52

- `shouldAutorotateToInterfaceOrientation` 方法，7

- 使用测试账户登录，207

- 单人游戏，修改为多人游戏，143–144

- Skorpiostech，119–120

- `SKPaymentTransactionObserver`，203–204

- `SKProductsRequestDelegate`，200

- UFO 示例游戏的源代码，5–14

    - 绑架奶牛，13–14

    - 添加玩家移动，7–8

    - 为 Game Center 配置 iTunes Connect，14

    - 在视图中绘制玩家，6

    - 处理旋转事件，7

    - 使用 `UIImage` 执行碰撞检测，12

    - 设置加速计代理，5–6

    - 设置奶牛、光束和得分，6–7

    - 生成并移动奶牛，10–12

    - 监听触摸事件，8–10

- `spawnCow` 方法，147，157–158，164

- 生成奶牛，UFO 示例游戏，10–12

- 开始新游戏按钮，170

- `startAnimating`，6，9，11

- 为 Game Center 启动语音聊天，185

- 监听状态变化，27–28

- 为 Game Center 停止语音聊天，185

- StoreKit，193–212

    - 向应用添加产品，199–202

        - App ID，199

        - 向用户展示产品，202

        - 获取产品列表，200–201

        - 设置，200

    - 开发者批准，208–209

    - 购买产品，203–207

        - 对应的代码，203–204

        - 多个项目，204

        - 处理交易，204–206

        - 恢复之前完成的交易，207

    - 收据，209–211

    - 在 iTunes Connect 中设置应用，195–199

    - 提交购买 GUI 的屏幕截图，208

    - 测试账户和测试购买，207

    - 在 UFO 游戏中的应用，211

- `stringByAppendingString` 方法，155

- 从提交失败中恢复，89–91

- 立即提交选项，209

- 使用新二进制文件提交选项，209

- 使用二进制文件提交选项，209

- `submitAchievement:percentComplete` 方法，73

- `submitAllSavedScores` 方法，47–48

- 提交购买 GUI 的屏幕截图，208

- 测试对 Game Center 的支持，19–21

### ![images](img/square2.jpg) T

测试账号，207

测试对 Game Center 的支持，19–21

测试购买，207

`textLabel`，87–89

`tickThreeSeconds`，79–80

`tictactoeGameViewController` 类，173–174

超时断连，在网络设计中的预防，140–141

Title 属性，69

触摸事件，UFOs 示例游戏，8–10

`touchesBegan` 方法，161

`touchesEnd` 方法，161

`tractorBeam`，12

`tractorBeamOn`，7–10，12–13

交易

- 处理，204–206

- 恢复先前完成的交易，207

Tree Network，136

回合制游戏，167–181

- 继续进行中的游戏，176–177

- 结束比赛，178–179

- `GKTurnBasedEventHandler`，181

- `GKTurnedBasedMatchmakerViewCo ntroller`，171–173

- 走第一步，174–176

- 新的示例项目，168–170

- 程序化比赛，180

- 退出与弃权，180

- 开始新游戏，173–174

### ![images](img/square2.jpg) U

`UFOAchievementViewController` 类，84–86

`UFOAppDelegate` 类，5

`UFOAppDelegate` 文件，5

`UFOGameCenterViewController` 类，146

`UFOGameViewController` 类，5–6，43，45，61，77，81，145，151，154

`UFOGameViewController.h`，144

`UFOGameViewController.m` 中的 `viewDidLoad:` 方法，188

`UFOGameViewController.xib`，43

`UFOLeaderboardCiewController` 类，54

`UFOLeaderboardViewController` 类，51–52，54–55，57–58，61

UFOs 示例游戏，3–14

- 为其添加分数提交功能，43–45

- 其中的应用内购买，211

# 源代码，5–14

- 绑架奶牛，13–14
- 添加玩家移动，7–8
- 为 Game Center 配置 iTunes Connect，14
- 将玩家绘制到视图，6
- 处理旋转事件，7
- 使用 `UIImage` 执行命中测试，12
- 设置加速度计委托，5–6
- 设置奶牛、光束和分数，6–7
- 生成并移动奶牛，10–12
- 监听触摸事件，8–10

# 理解游戏，3–4

`UFOViewController` 类，5，24–26，98，102–103，112，122
`UFOViewController.m` 文件，21，25，27，29–30，32，150
`UFOVoiceChatClient` 类，189–190
`UIAlert`，123，203
`UIAlertView`，80–81
`UIButtons`，71，174
`UIImage`，UFOs 示例游戏，12
`UIImageView`，6，9–10，12–13
`UITableViewCellStyleSubtitle`，52–53，59，202
`UITableViewCellSytleDefault`，88
`UIViewController`，84–85
`unachievedDescription`，88
不可靠数据，在网络设计中，136–138
`updateCowPaths` 方法，147，157–158，165
`updateCowPathsFromNetwork` 方法，158
`userDefaults`，90

## ![images](img/square2.jpg) V

`valueChanged` 动作，54
`verifyReceipt` 方法，210–211
`viewDidAppear`，80
`viewDidLoad` 方法，6，10，25，27，55，61，154，176，200，211
`viewDidUnload` 方法，200
`ViewWillDisappear`，80

# 语音聊天，183–192

- 针对 Game Center，183–186
  - 创建音频会话，184
  - 创建新的语音通道，184
  - 监控玩家状态，186
  - 启动与停止，185
  - 音量与静音，185–186
- 针对 Game Kit，3，186–188
  - 创建音频会话，187
  - 让一切运行起来，188
  - 必要的开销，187
- 整合起来，188–192

`VOIP`（网络语音协议），183
音量，针对 Game Center 的语音聊天，185–186

## ![images](img/square2.jpg) W,X

Wi-Fi 网络，117、121
`Words with Friends`，167–168
`WWDC`（全球开发者大会），167

## ![images](img/square2.jpg) Y,Z

`y 轴`，158