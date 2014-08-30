Tutorial 2 Json GSON RPC Client 撰写方法（最佳实践）
=======

以 demos/client-demo 为例

## 提供的服务接口 ##
	
参见 [Tutorial 1](https://github.com/knightliao/hermes-jsonrpc/wiki/Tutorial1)

## 添加配置文件 ##

demo.properties:

	SERVICE_URL=/export/DemoServiceDriver
	SERVER=127.0.0.1:8089
	connectionTimeout=1000
	readTimeout=2000
	
在applicationContext.xml里添加：

	 <bean id="propertyConfigurerForProject1"
	        class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">
	        <property name="order" value="1" />
	        <property name="systemPropertiesModeName" value="SYSTEM_PROPERTIES_MODE_OVERRIDE" />
	        <property name="ignoreResourceNotFound" value="true" />
	        <property name="ignoreUnresolvablePlaceholders" value="true" />
	        <property name="locations">
	            <list>
	                <value>classpath*:/demo.properties</value>
	            </list>
	        </property>
	    </bean>

## 使用client提供的工具 RpcProxyFactorySpring 来代理接口 ##

在applicationContext.xml里添加：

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
    </bean>

## 主程序 ##

	package com.github.knightliao.hermesjsonrpc.demo.client;
	
	import org.slf4j.Logger;
	import org.slf4j.LoggerFactory;
	import org.springframework.context.support.ClassPathXmlApplicationContext;
	
	import com.github.knightliao.hermesjsonrpc.demo.DemoServiceDriver;
	import com.github.knightliao.hermesjsonrpc.demo.DemoServiceDriver.Request;
	import com.github.knightliao.hermesjsonrpc.demo.DemoServiceDriver.Response;
	
	/**
	 * 
	 * @author liaoqiqi
	 * @version 2014-8-21
	 */
	public class DemoClientMain {
	
	    protected static final Logger LOG = LoggerFactory
	            .getLogger(DemoClientMain.class);
	    private static String[] fn = null;
	
	    // 初始化spring文档
	    private static void contextInitialized() {
	        fn = new String[] { "applicationContext.xml" };
	    }
	
	    public static void main(String[] args) {
	
	        contextInitialized();
	        ClassPathXmlApplicationContext ctx = new ClassPathXmlApplicationContext(
	                fn);
	
	        //
	        // process
	        //
	        DemoServiceDriver demoServiceDriver = (DemoServiceDriver) ctx
	                .getBean("demoServiceDriver");
	
	        LOG.info("start to process");
	
	        for (int i = 0; i < 1000; ++i) {
	
	            try {
	
	                Response ret = demoServiceDriver.getRandom(new Request(0,
	                        i * 10));
	
	                LOG.info(ret + "");
	            } catch (Exception e) {
	                LOG.warn(e.toString());
	            }
	
	            try {
	                Thread.sleep(1000);
	            } catch (InterruptedException e) {
	                e.printStackTrace();
	            }
	        }
	
	        LOG.info("end. ");
	        System.exit(0);
	    }
	}

