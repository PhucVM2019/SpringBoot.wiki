# Tao project SpringBoot
2021-04-25 23:19:45 PhucVM

`Đây là hướng dẫn mà khi ai đọc cũng có hiểu và làm theo nên xin ai đọc đừng cười. Trân trọng`
- tham khảo tại: https://www.codejava.net/frameworks/spring-boot/spring-boot-hello-world-example

-vào trang: https://start.spring.io/ để tạo project SpringBoot.
sau khi tạo thông tin xong, tải về máy, cấu hình file `pom.xml`, 
```.xml
                <dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-devtools</artifactId>
			<scope>runtime</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web-services</artifactId>
		</dependency>
		<!-- JSP -->
		<dependency>
			<groupId>org.apache.tomcat.embed</groupId>
			<artifactId>tomcat-embed-jasper</artifactId>
			<scope>provided</scope>
		</dependency>
		<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>jstl</artifactId>
		</dependency>
		<!-- # -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-tomcat</artifactId>
			<scope>provided</scope>
		</dependency>
```
cấu hình project thông qua file `application.properties` 
```.properties
#config View
spring.mvc.view.prefix:/WEB-INF/view/
spring.mvc.view.suffix:.jsp
```
- tạo thư mục `WEB-INF/view` để lưu các file `.jsp`.

- để return về 1 view trong springBoot.
```.java
@Controller
public class test {
	@RequestMapping("/test")
	public String test() {
	    return "category/test";
	}
}
```
- như bên trên được hiểu là trả về view nằm trong trong thư mục `catagory` và file `test.jsp`.

- để có thể run hoặc debug được project làm như sau: `Run As` or `Debug As` -> `Java Aplication` trên trình duyệt local: `http://localhost:8080/test`
- Như thế là đã có thể chạy được 1 project đơn giản và trả về 1 view rồi, đơn giản đúng không 💯 🥇 
# Tạo file log cho project sử dụng log4j.
- tạo 1 file `log4j.properties` thuộc thư mục `resources`
trong file `log4j.properties` điền các thông tin sau:
```.properties
# LOG4J configuration
log4j.rootLogger=INFO, Appender1, Appender2
 
log4j.appender.Appender1=org.apache.log4j.ConsoleAppender
log4j.appender.Appender1.layout=org.apache.log4j.PatternLayout
log4j.appender.Appender1.layout.ConversionPattern=%-7p %d [%t] %c %x - %m%n
 
log4j.appender.Appender2=org.apache.log4j.FileAppender
log4j.appender.Appender2.File=C:/Logs/spring-boot.log
log4j.appender.Appender2.layout=org.apache.log4j.PatternLayout
log4j.appender.Appender2.layout.ConversionPattern=%-7p %d [%t] %c %x - %m%n
```
#Tiếp theo làm sao để kết nối được với cơ sở dữ liệu thì chúng ta cùng đi tìm hiểu
