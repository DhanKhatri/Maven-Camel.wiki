Next Page: 
   language: Java Spring Framework -Spring boot/spring cloud/spring security
   Database: Oracle - SQL
   Status : Progress...
 -- --- ---- ----- ------ --------
#MainApp.java
package com.camel.main;

import org.springframework.context.support.AbstractApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class MainApp {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		
AbstractApplicationContext ctx = new ClassPathXmlApplicationContext("applicationContext-camel.xml");
	try { 
	Thread.sleep(5*60*1000);
	}catch(InterruptedException e){
		e.printStackTrace();
	}
	ctx.stop();
	ctx.close();
	}
	}
- -- --- ----- ------

#Myprocessor.java
package com.camel.processor;

import org.apache.camel.Exchange;
import org.apache.camel.Processor;

public class MyProcessor implements Processor{
public void process(Exchange exchange) throws Exception{
	System.out.println("Camel Project is created !!");
}
	
}
--- --- ----- -------
#MyRoute.java
package com.camel.route;

import org.apache.camel.builder.RouteBuilder;

import com.camel.processor.MyProcessor;

public class MyRoute extends RouteBuilder {
	@Override
	public void configure() throws Exception {
		from("file:C:/inputFolder?noop=true").process(new MyProcessor()).to("file:C:/outputFolder");
	}
}

