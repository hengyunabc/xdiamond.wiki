

在spring boot里，可以这样子配置bean：

```java
@Configuration
@ConfigurationProperties(prefix = "memcached")
@EnableConfigurationProperties
public class ClientExampleAnnotationConfig {
	String serverlist;
	public String getServerlist() {
		return serverlist;
	}
	public void setServerlist(String serverlist) {
		this.serverlist = serverlist;
	}
}
```
当配置Properties里有`memcached.serverlist=localhost:11211` 这样子的配置，则会自动注入到`serverlist`这个field里。

目前，xdiamond里原生还没有支持这个功能。不过想要支持的话，可以把xdiamond client里获取到的properties加入到Spring的`PropertySource` 里就可以了。

```java
/**
 * 
 * @author hengyunabc
 *
 */
public class PropertySourcesAdderBean
		implements InitializingBean, ApplicationContextAware, PriorityOrdered, BeanFactoryPostProcessor {

	private Properties properties;

	private ApplicationContext applicationContext;

	public PropertySourcesAdderBean() {

	}

	public void afterPropertiesSet() throws Exception {

		PropertiesPropertySource propertySource = new PropertiesPropertySource("xdiamond", this.properties);

		Environment environment = applicationContext.getEnvironment();
		if (environment instanceof ConfigurableEnvironment) {
			ConfigurableEnvironment configurableEnvironment = (ConfigurableEnvironment) applicationContext
					.getEnvironment();
			configurableEnvironment.getPropertySources().addFirst(propertySource);
		}
	}

	public Properties getProperties() {
		return properties;
	}

	public void setProperties(Properties properties) {
		this.properties = properties;
	}

	public void setApplicationContext(ApplicationContext applicationContext) throws BeansException {

		this.applicationContext = applicationContext;

	}

	@Override
	public int getOrder() {
		return 0;
	}

	@Override
	public void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) throws BeansException {

	}

}
```

然后，在xml里配置上这个bean：


```xml
	<bean id="xDiamondConfig"
		class="io.github.xdiamond.client.spring.XDiamondConfigFactoryBean">
		<property name="serverHost" value="${xdiamond.server.host:localhost}" />
		<property name="serverPort" value="5678" />
		<property name="groupId" value="io.github.xdiamond" />
		<property name="artifactId" value="xdiamond-client-example" />
		<property name="version" value="0.0.1-SNAPSHOT" />
		<property name="profile" value="${xdiamond.project.profile:dev}" />
		<property name="secretKey" value="${xdiamond.project.secretkey:123456}"></property>
		<property name="bSyncToSystemProperties" value="true"></property>
	</bean>

	<bean id="propertySources" class="io.github.xdiamond.example.PropertySourcesAdderBean">
		<property name="properties">
			<bean class="java.util.Properties" factory-bean="xDiamondConfig"
				factory-method="getProperties">
			</bean>
		</property>
	</bean>
```