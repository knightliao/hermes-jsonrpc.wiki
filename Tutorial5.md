Tutorial 5 Json Protostuff RPC 撰写方法（最佳实践）
=======


## server撰写方法 ##

与 Tutorial 1 [完全 一样。
](https://github.com/knightliao/hermes-jsonrpc/wiki/Tutorial1)

## client撰写方法 ##

	<bean id="demoServiceDriver"
	    class="com.github.knightliao.hermesjsonrpc.client.RpcProxyFactorySpring">
	        <property name="serviceInterface">
	            <value>com.github.knightliao.hermesjsonrpc.demo.DemoServiceDriver
	            </value>
	        </property>
	        <property name="serviceUrl" value="${SERVICE_URL}" />
	        <property name="servers" value="${SERVER}" />
	        <property name="encoding" value="UTF-8" />
	        <property name="connectionTimeout" value="${connectionTimeout}" />
	        <property name="readTimeout" value="${readTimeout}" />
	        <property name="userName" value="${server.username}" />
	        <property name="password" value="${server.password}" />
	        <property name="codecType" value="application/json-hermes-protostuff" />
	    </bean>

在代理接口对象时，增加一个属性：

	<property name="codecType" value="application/json-hermes-protostuff" />

上面这个是指采用protosutff压缩协议来做JSONRPC传输。如果想采用GSON（默认）压缩协议来做JSONRPC传输，可以改成以下：

	<property name="codecType" value="application/json-hermes-gson" />

