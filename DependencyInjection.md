### Dependency Injection
* The client delegates to another object the responsibility of providing its dependencies
* [Dependency Injection in C#](https://www.codementor.io/mrfojo/c-with-dependency-injection-k2qfxbb8q)

### Three types of dependency injection
1. Constructor injection
```
<bean id="myCoach" class="io.github.alanchu.TrackCoach">
   <constructor-arg ref="myFortuneService" />
</bean>
```
2. Setter injection
```
<bean id="myCricketCoach" class="io.github.alanchu.CricketCoach">
  <property name="fortuneService" ref="myFortuneService" />
</bean>	
```
3. Literal Value Injection
```
<property name="emailAddress" value="thebestcoach@yahoo.com" />
<property name="team" value="Sunrisers Hyderabad" />
```
4. Loading literal values from a file
```
<context:property-placeholder location="classpath:sport.properties"/>
<bean id="myCricketCoach" class="io.github.alanchu.CricketCoach">
	<property name="fortuneService" ref="myFortuneService" />
	<property name="emailAddress" value="${foo.email}" />
	<property name="team" value="${foo.team}" />
</bean>
```
* sport.properties
```
foo.email = "myeasycoach.yahoo.com"
foo.team = "Royal Challengers Bangalore"
```

* Full config file below
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xmlns:context="http://www.springframework.org/schema/context"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans.xsd
    http://www.springframework.org/schema/context
    http://www.springframework.org/schema/context/spring-context.xsd">

	<!-- add entry to enable component scanning -->
	<bean id="myFortuneService" 
		class="io.github.alanchu.HappyFortuneService"></bean>	

	<bean id="myCoach" class="io.github.alanchu.TrackCoach">
		<constructor-arg ref="myFortuneService" />
	</bean>
	
	<bean id="myCricketCoach" class="io.github.alanchu.CricketCoach">
		<property name="fortuneService" ref="myFortuneService" />
		<property name="emailAddress" value="thebestcoach@yahoo.com" />
		<property name="team" value="Sunrisers Hyderabad" />
	</bean>	

    <bean id="myLoggerConfig" class="io.github.alanchu.MyLoggerConfig" init-method="initLogger">
    	<property name="rootLoggerLevel" value="FINE" />
    	<property name="printedLoggerLevel" value="FINE"/>
    </bean>
</beans>
```
* Referring to the Configuration file from the Main Class
```
public class setterDemoClass {
	public static void main(String[] args) {
		// Load spring config file
		ClassPathXmlApplicationContext context = 
				new ClassPathXmlApplicationContext("applicationContext.xml");
		// Retrieve bean from spring container
		CricketCoach theCoach = context.getBean("myCricketCoach", CricketCoach.class);
		// Call methods in the bean
		System.out.println(theCoach.getDailyWorkout());
		System.out.println(theCoach.getDailyFortune());		
		System.out.println(theCoach.getEmailAddress());		
		System.out.println(theCoach.getTeam());		
		
		// Close the context
		context.close();
	}
}
```