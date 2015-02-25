# 系统整体设计

前期只在客户端进行数据的存储，后期添加服务端，可以把数据备份到服务端。
client-side 使用 sqllit 进行数据的存储，前期保存所有的数据；等到后期添加了server-side 以后，client 仅仅保存未同步到 server 的数据。

# Client-Side 数据库设计