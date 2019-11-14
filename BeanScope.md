### Singleton (default)
1. Only one instance
2. All requests to the bean: returned as shared reference to the same bean
3. Cached in memory

### Prototype - new bean for each request
```
<bean id="myCoach" class="io.github.alanchu.TrackCoach" scope="prototype">
	<constructor-arg ref="myFortuneService" />
</bean>
```
### Request - scoped for a http request
### Session - scoped to a http session
### Global-session - scoped for a global http web session



