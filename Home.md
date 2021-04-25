# Tao project SpringBoot
2021-04-25 23:19:45 PhucVM

`Đây là hướng dẫn mà khi ai đọc cũng có hiểu và làm theo nên xin ai đọc đừng cười. Trân trọng`

vào trang: https://start.spring.io/ để tạo project SpringBoot.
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
```properties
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