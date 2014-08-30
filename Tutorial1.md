Tutorial 1 Json GSON RPC Server撰写方法（最佳实践）
=======

以 demos/server-demo 为例

## 提供的服务接口 ##

	package com.github.knightliao.hermesjsonrpc.demo;

	/**
	 * 
	 * @author liaoqiqi
	 * @version 2014-8-21
	 */
	public interface DemoServiceDriver {
	
	    public class Request {
	
	        public Request(int maxValue, int minValue) {
	            super();
	            this.maxValue = maxValue;
	            this.minValue = minValue;
	        }
	
	        private int maxValue;
	
	        public int getMaxValue() {
	            return maxValue;
	        }
	
	        public void setMaxValue(int maxValue) {
	            this.maxValue = maxValue;
	        }
	
	        public int getMinValue() {
	            return minValue;
	        }
	
	        public void setMinValue(int minValue) {
	            this.minValue = minValue;
	        }
	
	        @Override
	        public String toString() {
	            return "Request [maxValue=" + maxValue + ", minValue=" + minValue
	                    + "]";
	        }
	
	        private int minValue;
	    }
	
	    public class Response {
	
	        public Response(int value) {
	            super();
	            this.value = value;
	        }
	
	        private int value;
	
	        public int getValue() {
	            return value;
	        }
	
	        public void setValue(int value) {
	            this.value = value;
	        }
	
	        @Override
	        public String toString() {
	            return "Response [value=" + value + "]";
	        }
	    }
	
	    Response getRandom(Request seed);
	}


## 提供的服务接口实现 ##

	package com.github.knightliao.hermesjsonrpc.demo.server;

	import org.springframework.stereotype.Service;
	
	import com.github.knightliao.apollo.utils.common.RandomUtil;
	import com.github.knightliao.hermesjsonrpc.demo.DemoServiceDriver;
	
	/**
	 * 
	 * @author liaoqiqi
	 * @version 2014-8-21
	 */
	@Service(value = "demoService")
	public class DemoService implements DemoServiceDriver {
	
	    public Response getRandom(Request seed) {
	
	        return new Response(RandomUtil.random(seed.getMinValue(),
	                seed.getMaxValue()));
	    }
	
	}

## 使用 Spring的AOP代理工厂来代理此服务 ##

在 applicationContext.xml 里添加：

	    <bean id="apiInternalProxyBase" class="org.springframework.aop.framework.ProxyFactoryBean"
	        abstract="true">
	    </bean>
	
	    <bean id="demoServiceProxy" parent="apiInternalProxyBase">
	        <property name="target" ref="demoService"></property>
	        <property name="proxyInterfaces"
	            value="com.github.knightliao.hermesjsonrpc.demo.DemoServiceDriver">
	        </property>
	    </bean>

这里使用了Spring的AOP利器，target为真正的类，proxyInterfaces为被代理的接口

## 将服务以Servlet的方式暴露 ##

### 添加servlet ###

在web.xml里添加以下信息

    <servlet>
        <display-name>json-rpc servlet</display-name>
        <servlet-name>jsonRpcServlet</servlet-name>
        <servlet-class>com.github.knightliao.hermesjsonrpc.server.RpcServlet</servlet-class>
        <load-on-startup>2</load-on-startup>
    </servlet>

    <servlet-mapping>
        <servlet-name>jsonRpcServlet</servlet-name>
        <url-pattern>/export/*</url-pattern>
    </servlet-mapping>

### 将Servlet与服务进行关联 ###

在 applicationContext.xml 里添加：

	    <bean class="com.github.knightliao.hermesjsonrpc.server.RpcExporter" scope="singleton">
	        <property name="serviceInterfaceName"
	            value="com.github.knightliao.hermesjsonrpc.demo.DemoServiceDriver" />
	        <property name="serviceBean">
	            <ref bean="demoServiceProxy" />
	        </property>
	    </bean>

这里意思是将 demoServiceProxy 这个Bean实例 以 demoServiceProxy 接口方式 在 Web Servlet上暴露出来。

请求以POST方式显露给外面。

## HELP界面：接口信息 ##

在开启服务后，如果大家访问 http://127.0.0.1:8089/export 

就可以看到本服务提供的所有接口详细信息

![](http://ww2.sinaimg.cn/mw1024/60c9620fjw1ejv0ls93bjj20id043mxk.jpg)