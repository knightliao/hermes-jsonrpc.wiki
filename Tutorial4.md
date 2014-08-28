Tutorial 4 请求带有权限验证 Json RPC Client 撰写方法（最佳实践）
=======

在 [Tutorial2](https://github.com/knightliao/hermes-jsonrpc/wiki/Tutorial2) 的基础上，我们可以控制访问权限。

您只需要修改您的配置文件为：

demo.properties:

	SERVICE_URL=/export/DemoServiceDriver
	SERVER=127.0.0.1:8089
	connectionTimeout=1000
	readTimeout=2000000
	server.username=hello
	server.password=hermesjsonrpc

修改applicationContext.xml中的定义：

    <bean id="demoServiceDriver"
    class="com.github.knightliao.hermesjsonrpc.client.RpcProxyFactorySpring">
        <property name="serviceInterface">
            <value>com.github.knightliao.hermesjsonrpc.demo.client.DemoServiceDriver
            </value>
        </property>
        <property name="serviceUrl" value="${SERVICE_URL}" />
        <property name="servers" value="${SERVER}" />
        <property name="encoding" value="UTF-8" />
        <property name="connectionTimeout" value="${connectionTimeout}" />
        <property name="readTimeout" value="${readTimeout}" />
        <property name="userName" value="${server.username}" />
        <property name="password" value="${server.password}" />
    </bean>

即一切OK。