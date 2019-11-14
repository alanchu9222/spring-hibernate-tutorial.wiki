### IOC - to outsource the construction and management of objects

### SW Engineering best practice - code to an interface

## Spring Development Process
### A Spring Bean is a Java Object generated from a Spring container 
### 1. Configure Spring Beans
### 2. Create Spring Container - Application Context
1. ClassPathXml
2. AnnotationConfig
3. GenericWeb
### 3. Retrieve Beans from Spring Container

### Hello Spring App
1. Create the Main and Components
2. Create the interface
3. Create application context file
4. Get the bean: specifying the name of the bean and the interface
```
package io.github.alanchu;
import org.springframework.context.support.ClassPathXmlApplicationContext;
public class HelloSpringApp {
	public static void main(String[] args) {
		// load the spring config file
		ClassPathXmlApplicationContext context = 
				new ClassPathXmlApplicationContext("applicationContext.xml");
		// retrieve a bean from the bean container
		Coach theCoach = context.getBean("myCoach", Coach.class);
		// call method from the bean
		System.out.println(theCoach.getDailyWorkout());
		// close the application context
		context.close();
	}
}
```
* Note: Context creation: ClassPathXmlApplicationContext 
* Note: Getting the bean using the name of the bean and he interface: 
```
Coach theCoach = context.getBean("myCoach", Coach.class);
```