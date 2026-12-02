
![image.png](https://gcore.jsdelivr.net/gh/yyu-jx/blog-images@main/images/20261202214737434.png)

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