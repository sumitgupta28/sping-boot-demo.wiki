# HandlerInterceptors vs. Filters

<img width="1349" height="435" alt="image" src="https://github.com/user-attachments/assets/fe6f1060-0f5c-44c2-9d0a-90dd5ba56a32" />

<img width="1349" height="435" alt="image" src="https://github.com/user-attachments/assets/a3a5982b-f7f2-47c0-87f4-ac3aa9afd06c" />

<img width="680" height="664" alt="image" src="https://github.com/user-attachments/assets/775ac42a-0fc7-4403-9446-e5d1ad99bfc0" />

<img width="768" height="287" alt="image" src="https://github.com/user-attachments/assets/2641d3c9-14fb-4497-9191-97586b472b62" />




Filters intercept requests before they reach the DispatcherServlet, making them ideal for coarse-grained tasks such as:

* Authentication
* Logging and auditing
* Image and data compression
* Any functionality we want to be decoupled from Spring MVC

```java
@Component
public class LogFilter implements Filter {

    private Logger logger = LoggerFactory.getLogger(LogFilter.class);

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) 
      throws IOException, ServletException {
        logger.info("Hello from: " + request.getLocalAddr());
        chain.doFilter(request, response);
    }

}
```

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.web.servlet.ServletComponentScan;

@SpringBootApplication
@ServletComponentScan // Enable scanning for Servlet components like Filters
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

HandlerIntercepors, on the other hand, intercepts requests between the DispatcherServlet and our Controllers. This is done within the Spring MVC framework, providing access to the Handler and ModelAndView objects. This reduces duplication and allows for more fine-grained functionality such as:

* Handling cross-cutting concerns such as application logging
* Detailed authorization checks
* Manipulating the Spring context or model

```java
public class LogInterceptor implements HandlerInterceptor {

    private Logger logger = LoggerFactory.getLogger(LogInterceptor.class);

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) 
      throws Exception {
        logger.info("preHandle");
        return true;
    }

    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView) 
      throws Exception {
        logger.info("postHandle");
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) 
      throws Exception {
        logger.info("afterCompletion");
    }

}
```


```java
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebMvcConfig implements WebMvcConfigurer {

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new MyPerformanceInterceptor())
                .addPathPatterns("/api/**"); // Apply to specific paths
    }
}
```