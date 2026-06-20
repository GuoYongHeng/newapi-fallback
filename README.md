# 配置原始渠道

## 找到添加渠道

![添加渠道入口](/assets/add_channel_entry.png)

## 进入添加渠道页面

![添加渠道](/assets/addd_channel.png)

# 配置备用渠道

这里用deepseek做claude kiro的备用渠道

## 添加渠道配置

![备用渠道](/assets/fallback-channel.png)

## 设置渠道优先级

设置渠道优先级，调用模型的时候，会先调用优先级高的模型，优先级搞的模型调用失败，则会调用优先级低的模型

当渠道优先级相同的时候，会根据权重在不同渠道之间轮询

![渠道优先级](/assets/channel_prio.png)

## 设置失败重试次数

只有重试次数大于0次，才会在调用主渠道失败的时候去备用渠道重试

![设置重试次数](/assets/retry_cnt.png)