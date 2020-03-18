Welcome to the ccm wiki!


## API 接口

| 路径 | 请求方法 | SolidityNode | 说明 |
| --- | :---: | :---: | --- |
| /getaccount | `POST` | yes | 地址账户信息查询接口 |
| /listwitnesses | `POST` | yes | 超级代表列表查询接口 |
| /getassetissuelist | `POST` | yes | Token 列表查询接口 |
| /getpaginatedassetissuelist | `POST` | yes | Token 列表查询接口（分页查询） |
| /getassetissuebyname | `POST` | yes | 根据名称查询 Token 接口 |
| /getassetissuelistbyname | `POST` | yes | 根据名称查询 Token 列表接口 |
| /getassetissuebyid | `POST` | yes | 根据 ID 查询 Token 接口 |
| /getnowblock | `POST` | yes | 查询最新区块 |
| /getblockbynum | `POST` | yes | 根据区块高度查询区块 |
| /gettransactionbyid | `POST` | yes | 根据 ID 查询交易 |
| /gettransactioncountbyblocknum | `POST` | yes | 查询指定区块上的交易数量 |
| /gettransactioninfobyid | `POST` | yes | 根据 ID 查询交易手续费 |
| /getdelegatedresource | `POST` | yes | 查看一个账户代理给另外一个账户的资源情况 |
| /getnodeinfo | `POST` | yes | 获取当前节点的信息的接口 |
| /createtransaction | `POST` | no | 创建一个转账交易 |
| /broadcasttransaction | `POST` | no | 广播一个签名的交易 |
| /updateaccount | `POST` | no | 修改账户名称 |
| /votewitnessaccount | `POST` | no | 对超级代表进行投票 |
| /createassetissue | `POST` | no | 发行 Token 接口 |
| /updatewitness | `POST` | no | 修改超级代表的 URL |
| /createaccount | `POST` | no | 创建账号，一个已经激活的账号创建一个新账号 |
| /createwitness | `POST` | no | 申请成为超级代表 |
| /transferasset | `POST` | no | 转账 Token |
| /participateassetissue | `POST` | no | 参与 Token 发行 |
| /freezebalance | `POST` | no | 冻结 CCM，获取带宽，获取投票权 |
| /unfreezebalance | `POST` | no | 解冻已经结束冻结期的 CCM，会同时失去这部分 CCM 带来的带宽和投票权 |
| /unfreezeasset | `POST` | no | 解冻已经结束冻结期的 Token |
| /withdrawbalance | `POST` | no | 超级代表提现奖励到余额，每 24 个小时可以提现一次 |
| /updateasset | `POST` | no | 修改 Token 信息 |
| /listnodes | `POST` | no | 查询 API 所在机器连接的节点 |
| /getassetissuebyaccount | `POST` | no | 查询账户发行的 Token |
| /getaccountnet | `POST` | no | 查询带宽信息 |
| /getblockbylatestnum | `POST` | no | 查询最新的几个块 |
| /getpaginatedproposallist | `POST` | no | 分页查询提案列表 |
| /getpaginatedexchangelist | `POST` | no | 分页查询交易对列表 |
| /totaltransaction | `POST` | no | 统计所有交易总数 |
| /getnextmaintenancetime | `POST` | no | 获取下次统计投票的时间 |
| /validateaddress | `POST` | no | 检查地址是否正确 |
| /deploycontract | `POST` | no | 部署合约 |
| /triggersmartcontract | `POST` | no | 调用合约 |
| /getcontract | `POST` | no | 获取合约 |
| /proposalcreate | `POST` | no | 创建提案 |
| /getproposalbyid | `POST` | no | 根据 ID 查询提案 |
| /listproposals | `POST` | no | 查询所有提案 |
| /proposalapprove | `POST` | no | 提案批准 |
| /proposaldelete | `POST` | no | 删除提案 |
| /getaccountresource | `POST` | no | 查询账户的资源信息 |
| /updatesetting | `POST` | no | 更新合约的 consume_user_resource_percent |
| /updateenergylimit | `POST` | no | 更新合约的 origin_energy_limit |





