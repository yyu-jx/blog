
![image.png](https://gcore.jsdelivr.net/gh/yyu-jx/blog-images@main/images/20261202214835146.png)


RocketMQ 的架构设计充分体现了高可用、高并发、高扩展性的分布式系统设计理念，整体组成如下：

- **Producer（生产者）**：消息的生产者，负责将消息发送给 Broker;
    
- **Topic（主题）**：对消息进行分类的逻辑标识。每条消息都必须指定一个 Topic，它代表一类具有相同业务逻辑的消息。
    
- **Broker（消息存储与转发节点）**：
    
    - **作用**：负责消息的存储、投递。支持部署多个 Broker 形成集群，每个 Broker 都有独立的存储空间与消息队列。
    - **架构分层**：
        - **存储层**：CommitLog（顺序写磁盘）+ ConsumeQueue（逻辑队列索引）+ IndexFile（消息检索）。
        - **服务层**：处理 Producer/Consumer 的读写请求，支持同步/异步刷盘、主从复制。
    - **高可用设计**：
        - **主从同步（HA）**：Master-Slave 主从模式，支持同步双写（SYNC_MASTER）或异步复制（ASYNC_MASTER）。
        - **故障切换**：当 Master 主节点发生故障，Slave 从节点会自动接管;
    - **生产环境配置**：根据业务场景选择刷盘策略（同步刷盘保证消息零丢失，但性能会下降）。
- **Consumer（消费者）**：消息的消费者，负责从 Broker 中消费消息；
    
- **NameServer (服务发现与路由管理）**：
    
    - **作用**：轻量级服务发现与路由中心；
    - **核心职责**：
        - **Broker 管理**：接收 Broker 心跳，维护 Broker 的路由元数据。
        - **路由推送**：Producer / Consumer 在启动时，会连接到 NameServer 主动获取最新路由地址信息。
    - **生产环境部署**：线上环境中，集群推荐部署多个 NameServer 节点（通常 2-4 台），避免单点故障，客户端随机选择节点访问。

- **MessageQueue（消息队列）**：消息存储和分发的最小单元。每个 Topic 可以分配多个 MessageQueue，每个 MessageQueue 都属于一个特定的 Broker。Producer 发送消息时，RocketMQ 通过负载均衡策略选择合适的 MessageQueue 进行投递。


##  MQ 是如何流转的

![image.png](https://gcore.jsdelivr.net/gh/yyu-jx/blog-images@main/images/20261202221032128.png)


**消息发送**：

- Producer 从 NameServer 获取 Broker 列表。
- 通过轮询或自定义策略选择 Broker，发送消息给 Broker。

**消息存储**：

- Broker 收到消息后，先写入 CommitLog。
- 异步构建 ConsumeQueue（存储逻辑队列的物理偏移量）和 IndexFile（支持Key查询），以便于消费者快速检索消息。

**消息消费**：

- Consumer 拉取或接收消息，并在消费成功后更新消费位点。
- 消费失败时，Broker 将消息转入延迟队列，重新投递给 Consumer。若超出最大重试次数，消息将进入死信队列（DLQ），防止影响其他消息的正常消费。

**消息确认（ACK）**：

- 消费成功后，Consumer 更新消费进度到 Broker，确保消息不被重复消费。



## **长轮询 Pull 模式**

![image.png](https://gcore.jsdelivr.net/gh/yyu-jx/blog-images@main/images/20261203180107013.png)


RocketMQ 中，之所以要默认要设计成 Pull 长轮询模式，主要有以下方面的考量：

- **流量控制**：主动权完全由 Consumer 控制，消费者可以根据自身处理能力动态调整拉取频率和批量大小（`pullBatchSize`），避免 Broker 无脑 Push 导致 Consumer 过载。
- **实时性与资源消耗的平衡**：
    - **长轮询 vs 短轮询**：相比传统 Pull 模式频繁轮询（如每 1s 一次），长轮询减少空转次数，降低网络消耗（减少 90%+ 无效请求）。
    - **实时性保障**：消息到达 Broker 后，被挂起的请求会立即被唤醒，消费者立即感知到，**端到端延迟可控制在毫秒级**。
- **故障容错与位点控制**：
    - **Offset 位点自主管理**：Consumer 本地维护消费进度（或提交至 Broker），在重启、扩容时，能够精准控制消费位点。
    - **对比真实 Push 模式**：若 Broker 强推消息，在网络闪断等场景下容易出现消息重复或丢失的情况；