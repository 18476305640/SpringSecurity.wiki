PDF学习时资料：https://zjazn.lanzoui.com/isVeptdibri



# SpringSecurity

>**SpringSecurity概述：它是一个功能强大基于SpringBoot的安全框架，它有两个重要的功能点就是`认证`与`授权`， 它是重量级的一个框架。与之同款的有Apache的Shiro，它是经量级的框架。认证就是认证角色，授权是授权给角色，两者相辅相成。**
>
>在传统基于session的认证中，我们大量作用了拦截器。在拦截器内对资源的请求进行拦截，比如只有登录的用户中权限中存在对应的权限才能访问。否则无权访问。而Spring Security为我们提供了认证授权与拦截。



## 初始化单机版

>环境：java
>
>介绍：我们先在SpringBoot上直接演示基本的认证与授权。认证就是我们就是登录的过程，SpringSecurity默认已经给我们写了一个登录界面,即登录/login  、退出登录logout, 当我们未登录时访问系统定义的资源时，默认会转到/login下进行登录
>
>![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622549014706-1622549014699.png)
>
>当登录访问无对应权限的资源时，报403
>
>![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622550324090-1622550324083.png)
>
>下面的代码说明，主要是我们写了父工程。且在下面的pom中加入了一些多余的依赖，但相信我，这些都是我们最常用的依赖。注释掉的依赖常用但使用不到的强大依赖。而Security的依赖是：
>
>```xml
>   <dependency>
>       <groupId>org.springframework.boot</groupId>
>       <artifactId>spring-boot-starter-security</artifactId>
>   </dependency>
>```
>
>过程：创建父工程  ->  创建子工程（  创建modul -> 改pom -> 写yml  ->  主启动类 ->  配置类  -> 业务类）->  测试



### 1）创建父工程

1. SpringSecurity模块
2. pom依赖：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.itheima.springsecurity</groupId>
    <artifactId>SpringSecurity</artifactId>
    <packaging>pom</packaging>
    <version>1.0-SNAPSHOT</version>
    <modules>
        <module>mainService</module>
    </modules>

    <distributionManagement>
        <site>
            <id>website</id>
            <url>scp://webhost.company.com/www/website</url>
        </site>
    </distributionManagement>

    <!--统一管理jar包版本-->
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
        <junit.version>4.12</junit.version>
        <lombok.version>1.16.18</lombok.version>
        <mysql.version>5.1.47</mysql.version>
        <druid.version>1.1.16</druid.version>
        <mybatis.spring.boot.version>1.3.0</mybatis.spring.boot.version>
    </properties>

    <!--子模块继承之后，提供作用：锁定版本+子module不用groupId和version-->
    <dependencyManagement>
        <dependencies>
            <!--spring boot 2.2.2-->
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>2.2.2.RELEASE</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

            <!--spring cloud Hoxton.SR1-->
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>Hoxton.SR1</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
            <!--spring cloud alibaba 2.1.0.RELEASE-->
            <dependency>
                <groupId>com.alibaba.cloud</groupId>
                <artifactId>spring-cloud-alibaba-dependencies</artifactId>
                <version>2.1.0.RELEASE</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
            <dependency>
                <groupId>mysql</groupId>
                <artifactId>mysql-connector-java</artifactId>
                <version>${mysql.version}</version>
            </dependency>
            <dependency>
                <groupId>com.alibaba</groupId>
                <artifactId>druid</artifactId>
                <version>${druid.version}</version>
            </dependency>
            <dependency>
                <groupId>org.mybatis.spring.boot</groupId>
                <artifactId>mybatis-spring-boot-starter</artifactId>
                <version>${mybatis.spring.boot.version}</version>
            </dependency>
            <dependency>
                <groupId>junit</groupId>
                <artifactId>junit</artifactId>
                <version>${junit.version}</version>
            </dependency>
            <dependency>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>${lombok.version}</version>
                <optional>true</optional>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <version>2.4.4</version>
                <configuration>
                    <fork>true</fork>
                    <addResources>true</addResources>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

### 2）创建子工程

1）创建modul

mainService



2)  改pom 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>SpringSecurity</artifactId>
        <groupId>com.itheima.springsecurity</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>mainService</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <!--web/actuator这两个一般一起使用，写在一起-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!--监控-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
<!--        &lt;!&ndash;seata&ndash;&gt;-->
<!--        <dependency>-->
<!--            <groupId>com.alibaba.cloud</groupId>-->
<!--            <artifactId>spring-cloud-starter-alibaba-seata</artifactId>-->
<!--            &lt;!&ndash; 因为兼容版本问题,所以需要剔除它自带的seata的包 &ndash;&gt;-->
<!--            <exclusions>-->
<!--                <exclusion>-->
<!--                    <artifactId>seata-all</artifactId>-->
<!--                    <groupId>io.seata</groupId>-->
<!--                </exclusion>-->
<!--            </exclusions>-->
<!--        </dependency>-->
<!--        <dependency>-->
<!--            <groupId>io.seata</groupId>-->
<!--            <artifactId>seata-all</artifactId>-->
<!--            <version>1.0.0</version>-->
<!--        </dependency>-->

<!--        &lt;!&ndash;openFeign：微服务之间的调用不适用ribbon就是用feign&ndash;&gt;-->
<!--        <dependency>-->
<!--            <groupId>org.springframework.cloud</groupId>-->
<!--            <artifactId>spring-cloud-starter-openfeign</artifactId>-->
<!--        </dependency>-->



<!--        &lt;!&ndash;spring cloud alibaba nacos&ndash;&gt;-->
<!--        <dependency>-->
<!--            <groupId>com.alibaba.cloud</groupId>-->
<!--            <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>-->
<!--        </dependency>-->
<!--        &lt;!&ndash;SpringCloud alibaba sentinel-datasource-nacos：后续做持久化用到&ndash;&gt;-->
<!--        <dependency>-->
<!--            <groupId>com.alibaba.csp</groupId>-->
<!--            <artifactId>sentinel-datasource-nacos</artifactId>-->
<!--        </dependency>-->
<!--        &lt;!&ndash;SpringCloud alibaba Sentinel&ndash;&gt;-->
<!--        <dependency>-->
<!--            <groupId>com.alibaba.cloud</groupId>-->
<!--            <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>-->
<!--        </dependency>-->

<!--        &lt;!&ndash;Mybatis和SpringBoot的整合&ndash;&gt;-->
<!--        <dependency>-->
<!--            <groupId>org.mybatis.spring.boot</groupId>-->
<!--            <artifactId>mybatis-spring-boot-starter</artifactId>-->
<!--        </dependency>-->
<!--        <dependency>-->
<!--            <groupId>com.alibaba</groupId>-->
<!--            <artifactId>druid</artifactId>-->
<!--            &lt;!&ndash;如果没写版本,从父层面找,找到了就直接用,全局统一&ndash;&gt;-->
<!--        </dependency>-->

        <!--mysql-connector-java-->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
        </dependency>
        <!--jdbc-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
        </dependency>
        <!--热部署-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <scope>runtime</scope>
            <optional>true</optional>
        </dependency>

        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>

        <!--以下是>spring security依赖-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        <!--jsp页面使用jstl标签-->
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>jstl</artifactId>
        </dependency>
    </dependencies>
</project>

```



3)  写yml

```yaml
server:
  port: 8080
spring:
  application:
    name: security‐springboot
  mvc:
    view:
      prefix: /WEB-INF/views/
      suffix: .jsp
```



4）主启动类

```java
package com.itheima.springsecurity;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration;

@SpringBootApplication(exclude= {DataSourceAutoConfiguration.class})
public class SecuritySpringBootApp {
    public static void main(String[] args) {
        SpringApplication.run(SecuritySpringBootApp.class,args);
    }

}
```



5）配置类

WebConfig： 不是必须配置，作用是当我们访问/时，会转到我们设置的 /login 下。

```java
package com.itheima.springsecurity.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.ViewControllerRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {
    //默认Url根路径跳转到/login,此url为spring security提供
    @Override
    public void addViewControllers(ViewControllerRegistry registry) {
        registry.addViewController("/").setViewName("redirect:/login");
    }
}
```



WebSecurityConfig ：必须且Security最核心配置

```java
package com.itheima.springsecurity.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.crypto.password.NoOpPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;

/**
 * @author Administrator
 * @version 1.0
 **/
@Configuration
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

    //定义用户信息服务（查询用户信息）
    @Bean
    public UserDetailsService userDetailsService(){
        InMemoryUserDetailsManager manager = new InMemoryUserDetailsManager();
        manager.createUser(User.withUsername("zhuangjie").password("3333").authorities("p1").build());
        manager.createUser(User.withUsername("lisi").password("456").authorities("p2").build());
        return manager;
    }

    //密码编码器
    @Bean
    public PasswordEncoder passwordEncoder(){
        return NoOpPasswordEncoder.getInstance();
    }

    //安全拦截机制（最重要）
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
                .antMatchers("/r/r1").hasAuthority("p1")
                .antMatchers("/r/r2").hasAuthority("p2")
                .antMatchers("/r/**").authenticated()//所有/r/**的请求必须认证通过
                .anyRequest().permitAll()//除了/r/**，其它的请求可以访问
                .and()
                .formLogin()//允许表单登录
                .successForwardUrl("/login-success");//自定义登录成功的页面地址

    }
}
```



6）业务类

```java
package com.itheima.springsecurity.controller;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

/**
 * @author Administrator
 * @version 1.0
 **/
@RestController
public class LoginController {

    @RequestMapping(value = "/login-success",produces = {"text/plain;charset=UTF-8"})
    public String loginSuccess(){
        return " 登录成功";
    }

    /**
     * 测试资源1
     * @return
     */
    @GetMapping(value = "/r/r1",produces = {"text/plain;charset=UTF-8"})
    public String r1(){
        return " 访问资源1";
    }

    /**
     * 测试资源2
     * @return
     */
    @GetMapping(value = "/r/r2",produces = {"text/plain;charset=UTF-8"})
    public String r2(){
        return " 访问资源2";
    }
}
```



7）测试

我们访问 http://127.0.0.1:8080/r/r1 未登录下访问，发现会跳转到 /login登录界面。当我们访问，

登录（WebSecurityConfig类下的信息进行登录）后，比如我们使用具有p1权限的zhuangjie 用户，我们将有权访问 http://127.0.0.1:8080/r/r1 ，发现正常访问

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622550664930-1622550664911.png)

而访问   http://127.0.0.1:8080/r/r2时，因为zhuangjie 用户没有p2权限,所以访问发现

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622550324090-1622550324083.png)

END





## 工作原理

>涉及上面：初始化单机版中的 config > WebSecurityConfig类
>
>我们知道SpringSecurity是一款安全的框架，必然控制着用户的访问资源，我们可以想到可以通过Filter或AOP等技术来实现。SpringSecurity是通过一filter来实现的，且filter包含一系列的filter。
>
>![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622689845085-1622689845078.png)
>
>而在fillter中有两个我们需要知道的，那就是`UsernamePasswordAuthenticationFilter` 认证 、`FilterSecurityInterceptor` 授权，但注意最终干活的是上图filter右边的两个大将`AuthenticationManager` 与 `AccessDecisionManager` 。
>
>![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622690411172-1622690411155.png)
>
>这就是SpringSecurity



我们说了，SpringSecurity有用户认证与授权，那两者具体流程是怎样的呢？

### **认证**

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622691104683-1622691104663.png)



**UserDetailsService: **

我们知道，DaoAuthenticationProvider会调用UserDetailsService 的loadUserByUsername方法，![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622702623077-1622702623066.png)

因为UserDetailsService是一个接口，所以我们可以通过实现UserDetailsService来重写loadUserByUsername方法，而loadUserByUsername方法最终就返回用户的信息（我们可以通过查询数据库，再将用户数据进行构建成UserDetails 返回）。所以：我们注释掉单机版中使用的WebSerurityConfig的userDetailsService这个功能方法

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622702799777-1622702799769.png)

然后我们写一个类SpringDataUserDetailsService来实现UserDetailsService，重写里面的loadUserByUsername方法。注意写上@Service：

```java
package com.itheima.springsecurity.service;import org.springframework.security.core.userdetails.User;import org.springframework.security.core.userdetails.UserDetails;import org.springframework.security.core.userdetails.UserDetailsService;import org.springframework.security.core.userdetails.UsernameNotFoundException;import org.springframework.stereotype.Service;@Servicepublic class SpringDataUserDetailsService implements UserDetailsService {    @Override    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {        //登录账号        System.out.println("username="+username);        //根据账号去查询数据库        //这里暂时使用静态数据        UserDetails userDeatill = User.withUsername(username).password("3333").authorities("p1").build();        return userDeatill;    }}
```

这样，我们重启，然后再次访问时，就想调用我们写的SpringDataUserDetailsService类下的loadUserByUsername实现类方法了。最终返回一个UserDetails对象。来完成工作！

**PasswordEncoder:**

同样的，我们之前用的是 “密码对密码” 的方式，即返回NoOpPasswordEncoder.getInstance(); ,这样的话，在数据库中，我们存的得是原密码，但我们知道在数据库中不可以存原密码的，而是经过加密的方式再存入数据库，所以下面我们使用  BCrypt  编码器进行编码。即返回一个BCryptPasswordEncoder实现即可。

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622704472580-1622704472572.png)

在登录测试前，我们需要知道原密码编码后的是什么，不然无法完成测试，即：在pom中加入：

```xml
<dependency>	<groupId>org.springframework.boot</groupId>	<artifactId>spring‐boot‐starter‐test</artifactId>	<scope>test</scope></dependency>
```

然后在写测试类来获取密码编码后的密码：

```java
package com.itheima.springsecurity;import org.junit.Test;import org.junit.runner.RunWith;import org.springframework.security.crypto.bcrypt.BCrypt;import org.springframework.test.context.junit4.SpringRunner;@RunWith(SpringRunner.class)public class TestBCrypt {    @Test    public void test1() {        //对原始密码加密        String hashpw = BCrypt.hashpw("3333",BCrypt.gensalt());        System.out.println(hashpw);//校验原始密码和BCrypt密码是否一致        boolean checkpw = BCrypt.checkpw("3333",                "$2a$10$sZ8wGx4y/pmB3X8BAFelS.jjGc6LO0x9n1asGW/XEOOeP0auvadJq");        System.out.println(checkpw);    }}
```

这样我们就需要了原密码为`3333` 编译后的密码：$2a$10$sZ8wGx4y/pmB3X8BAFelS.jjGc6LO0x9n1asGW/XEOOeP0auvadJq

，注意，`String hashpw = BCrypt.hashpw("3333",BCrypt.gensalt());`  中的有两个参数，第一个是原密码，第二个是“辅料” 。BCrypt.gensalt()每次运行生成的数不同，所以每次运行相同的原密码生成的编码后的也不同，但都能完成与原密码的认证。

```
BCrypt.checkpw("3333",                "$2a$10$sZ8wGx4y/pmB3X8BAFelS.jjGc6LO0x9n1asGW/XEOOeP0auvadJq");
```

通过 BCrypt.checkpw("原密码","BCrypt编码实例")，发现结果为true.

测试：

访问进行登录，发现，不可以登录！

模仿数据库返回密码编码实例。修改 **service -> SpringDataUserDetailsService**: 

```java
....        UserDetails userDeatill = User.withUsername(username).password("$2a$10$sZ8wGx4y/pmB3X8BAFelS.jjGc6LO0x9n1asGW/XEOOeP0auvadJq").authorities("p1").build();        return userDeatill;....
```

访问进行登录，发现，可以登录！

### **授权**

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622700381615-1622700381600.png)

授权的原理是通过投票机制来决定资源是否可以被访问的，那就是AccessDecisionManager接口，该接口下有三个实现类，即三种投票决策机制：打开该接口`Ctrl+H` 可以查看它的实现类有三个：

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622707299625-1622707299620.png)

默认是使用第一个AffirmativeBased ，打开这个类：

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622706967978-1622706967943.png)

打个断点，访问/r/r2 ,将鼠标点击在28行，

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622707494616-1622707494598.png)

让程序执行在这一行（最后一个按钮可以），查看数据，如上图，第一个光亮行是用户具有的权限p1，而访问/r/r2需要具有的权限是第二光亮行 p2。所以投票结果是：-1，页面返回403

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622707701859-1622707701853.png)



## 自定义与加强

### 自定义登录页面

>我们知道，SpringSecurity在上面的单机版中，登录页面与退出页面有自带的，那我们如何进行自定义呢。我们需要修改WebConfig配置，让我们访问”/“ 自动跳转到我们自定义的视图路径下，配置 WebSecurityConfig类的configure方法。



pom:新增

```xml
<dependency>    <groupId>org.apache.tomcat.embed</groupId>    <artifactId>tomcat-embed-jasper</artifactId>    <scope>provided</scope></dependency>
```

WebMvcConfigurer：

```java
package com.itheima.springsecurity.config;import org.springframework.context.annotation.Configuration;import org.springframework.web.servlet.config.annotation.ViewControllerRegistry;import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;@Configurationpublic class WebConfig implements WebMvcConfigurer {    //默认Url根路径跳转到/login,此url为spring security提供    @Override    public void addViewControllers(ViewControllerRegistry registry) {        registry.addViewController("/").setViewName("redirect:/login-view");        registry.addViewController("/login-view").setViewName("login");    }}
```

WebSecurityConfig：

```java
package com.itheima.springsecurity.config;import org.springframework.context.annotation.Bean;import org.springframework.context.annotation.Configuration;import org.springframework.security.config.annotation.web.builders.HttpSecurity;import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;import org.springframework.security.core.userdetails.User;import org.springframework.security.core.userdetails.UserDetailsService;import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;import org.springframework.security.crypto.password.NoOpPasswordEncoder;import org.springframework.security.crypto.password.PasswordEncoder;import org.springframework.security.provisioning.InMemoryUserDetailsManager;/** * @author Administrator * @version 1.0 **/@Configurationpublic class WebSecurityConfig extends WebSecurityConfigurerAdapter {....    //安全拦截机制（最重要）    @Override    protected void configure(HttpSecurity http) throws Exception {        http                .csrf().disable()   //屏蔽CSRF控制,即spring security不再限制CSRF                .authorizeRequests()                .antMatchers("/r/r1").hasAuthority("p2")                .antMatchers("/r/r2").hasAuthority("p2")                .antMatchers("/r/**").authenticated()//所有/r/**的请求必须认证通过                .anyRequest().permitAll()//除了/r/**，其它的请求可以访问                .and()                .formLogin()//允许表单登录                    .loginPage("/login-view") //登录页面                    .loginProcessingUrl("/login")                    .successForwardUrl("/login-success");//自定义登录成功的页面地址    }}
```

yml如下 :

```yaml
server:  port: 8080spring:  application:    name: security‐springboot  mvc:    view:      prefix: /WEB-INF/views/      suffix: .jsp
```

login.jsp

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622723970458-1622723970431.png)

```jsp
<%@ page contentType="text/html;charset=UTF-8" pageEncoding="utf-8" %><html><head>    <title>用户登录</title></head><body><form action="login" method="post">    用户名：<input type="text" name="username"><br>    密&nbsp;&nbsp;&nbsp;码:    <input type="password" name="password"><br>    <input type="submit" value="登录"></form></body></html>
```

启动测试：访问  http://127.0.0.1:8080/login-view

当无法访问时，关闭，点击模块插件 springboot -> springboot:run 右击运行启动！

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622724048408-1622724048405.png)

显示：发现正常登录

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622724179063-1622724179061.png)



### 连接数据库认证

>连接数据库认证，之前我们都是静态的用户数据，下面我们就连接数据库进行认证。
>
>![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622728345203-1622728345189.png)
>
>SpringUserDatailsService是我们之前定义用于模拟数据库获取数据进行登录的类，下面我们将改造这个类，加入连接数据库。根据用户名去数据库获取用户信息。SpringUserDatailsService再返回 UserDetails。所以主要是创建Dao。
>
>以下步骤：创建数据库环境 ->  搭建Dao



1）<span id="connectDBAuth">创建数据库环境</span>：

```sql
CREATE DATABASE `user_db` CHARACTER SET 'utf8' COLLATE 'utf8_general_ci';use user_db;CREATE TABLE `t_user` (`id` bigint(20) NOT NULL COMMENT '用户id',`username` varchar(64) NOT NULL,`password` varchar(64) NOT NULL,`fullname` varchar(255) NOT NULL COMMENT '用户姓名',`mobile` varchar(11) DEFAULT NULL COMMENT '手机号',PRIMARY KEY (`id`) USING BTREE) ENGINE=InnoDB DEFAULT CHARSET=utf8 ROW_FORMAT=DYNAMIC;insert into t_user(id,username,password,fullname) values(1,"root","$2a$10$sZ8wGx4y/pmB3X8BAFelS.jjGc6LO0x9n1asGW/XEOOeP0auvadJq","管理员");
```

运行上面的sql，会创建一个数据库 `user_db` 下 `t_user` 表，表下有一条记录：

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622728830014-1622728830010.png)



2）搭建Dao

以下步骤：改pom ->  改yml >  业务（修改SecuritySpringBootApp >  写model > 写UserDao ->   写UserDtoMapper.xml  >  改SpringDataUserDetailsService）

开始：

1. 改pom ,新加入：

   ```xml
           <!--Mybatis和SpringBoot的整合-->        <dependency>            <groupId>org.mybatis.spring.boot</groupId>            <artifactId>mybatis-spring-boot-starter</artifactId>        </dependency>        <dependency>            <groupId>com.alibaba</groupId>            <artifactId>druid</artifactId>            <!--如果没写版本,从父层面找,找到了就直接用,全局统一-->        </dependency>        <!--mysql-connector-java-->        <dependency>            <groupId>mysql</groupId>            <artifactId>mysql-connector-java</artifactId>        </dependency>        <!--jdbc-->        <dependency>            <groupId>org.springframework.boot</groupId>            <artifactId>spring-boot-starter-jdbc</artifactId>        </dependency>
   ```

2. 改yml

   ```yaml
   server:  port: 8080spring:  application:    name: security‐springboot  datasource:    type: com.alibaba.druid.pool.DruidDataSource      #当前数据源操作类型    driver-class-name: org.gjt.mm.mysql.Driver        #mysql驱动包    url: jdbc:mysql://localhost:3306/user_db?useUnicode=true&characterEncoding-utr-8&useSSL=false    username: root    password: 3333  mvc:    view:      prefix: /WEB-INF/views/      suffix: .jspmybatis:  mapper-locations: classpath:mapper/*.xml  type-aliases-package: com.itheima.springsecurity.model      #所有Entity别名类所在包
   ```

3. 业务类

修改SecuritySpringBootApp, 除去@SpringBootApplication注意的不连接数据库配置

```java
package com.itheima.springsecurity;import org.springframework.boot.SpringApplication;import org.springframework.boot.autoconfigure.SpringBootApplication;@SpringBootApplicationpublic class SecuritySpringBootApp {    public static void main(String[] args) {        SpringApplication.run(SecuritySpringBootApp.class,args);    }}
```

写model，创建model包下User

```java
package com.itheima.springsecurity.model;import lombok.AllArgsConstructor;import lombok.Data;import lombok.NoArgsConstructor;@Data@AllArgsConstructor@NoArgsConstructorpublic class User {    private Integer id;    private String username;    private String password;    private String fullname;    private String mobile;}
```

写UserDao接口：

```java
package com.itheima.springsecurity.dao;import com.itheima.springsecurity.model.User;import org.apache.ibatis.annotations.Mapper;import org.apache.ibatis.annotations.Param;@Mapperpublic interface UserDao {    User getUserByname(@Param("username") String username);}
```

mapper:  在resources下mapper包下创建  UserDtoMapper.xml

```xml
<?xml version="1.0" encoding="UTF-8" ?><!DOCTYPE mapper        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"        "http://mybatis.org/dtd/mybatis-3-mapper.dtd"><mapper namespace="com.itheima.springsecurity.dao.UserDao">    <resultMap id="userData" type="com.itheima.springsecurity.model.User" >        <id column="id" property="id" jdbcType="BIGINT"></id>        <result column="username" property="username" jdbcType="VARCHAR"></result>        <result column="password" property="password" jdbcType="VARCHAR"></result>        <result column="fullname" property="fullname" jdbcType="VARCHAR"></result>        <result column="mobile" property="mobile" jdbcType="VARCHAR"></result>    </resultMap>    <select id="getUserByname" parameterType="String" resultMap="userData" >        select * from t_user where username=#{username}    </select></mapper>
```

修改  SpringDataUserDetailsService ，连接数据库查询用户信息返回UserDetails

```java
package com.itheima.springsecurity.service;import com.itheima.springsecurity.dao.UserDao;import lombok.extern.slf4j.Slf4j;import org.springframework.security.core.userdetails.User;import org.springframework.security.core.userdetails.UserDetails;import org.springframework.security.core.userdetails.UserDetailsService;import org.springframework.security.core.userdetails.UsernameNotFoundException;import org.springframework.stereotype.Service;import javax.annotation.Resource;@Service@Slf4jpublic class SpringDataUserDetailsService implements UserDetailsService {    @Resource    private UserDao userDao;    @Override    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {        //登录账号        log.info("**********登录的账号是："+username);        //根据账号去查询数据库        //因为Security存在User这个类，所以下面我们写的这个User不能再引入了，就能以下面的方式定义是我们写的User        com.itheima.springsecurity.model.User userData = userDao.getUserByname(username);        log.info("**********从数据库获取的用户信息："+userData.toString());        //这里暂时使用静态数据        UserDetails userDeatill = User.withUsername(userData.getUsername()).password(userData.getPassword()).authorities("p1").build();        return userDeatill;    }}
```

测试：

点击  `springboot:run`  运行模块

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622729544107-1622729544103.png)

访问：http://127.0.0.1:8080/login-view查看是否成功登录，博主测试成功！



### 会话

>用户认证通过后,为了避免用户的每次操作都进行认证可将用户的信息保存在会话中（10）。spring security提供会话管理,认证通过后将身份信息放入SecurityContextHolder上下文,SecurityContext与当前线程进行绑定,方便获取用户身份。
>
>![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622691104683-1622691104663.png)



1. 获取用户信息

下面通过获取Session的用户信息在Controller中使用。即下面的getUsername方法可以获取用户名，然后在其它方法中调用。

```java
package com.itheima.springsecurity.controller;import org.springframework.security.core.Authentication;import org.springframework.security.core.context.SecurityContextHolder;import org.springframework.web.bind.annotation.GetMapping;import org.springframework.web.bind.annotation.RequestMapping;import org.springframework.web.bind.annotation.RestController;/** * @author Administrator * @version 1.0 **/@RestControllerpublic class LoginController {    @RequestMapping(value = "/login-success",produces = {"text/plain;charset=UTF-8"})    public String loginSuccess(){        return getUsername()+" 登录成功";    }    /**     * 测试资源1     * @return     */    @GetMapping(value = "/r/r1",produces = {"text/plain;charset=UTF-8"})    public String r1(){        return getUsername()+"访问资源1";    }    /**     * 测试资源2     * @return     */    @GetMapping(value = "/r/r2",produces = {"text/plain;charset=UTF-8"})    public String r2(){        return getUsername()+"访问资源2";    }    /**     * 获取当前登录用户名     * @return     */    private String getUsername(){        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();        if(!authentication.isAuthenticated()){            return null;        }        Object principal = authentication.getPrincipal();        String username = null;        if (principal instanceof org.springframework.security.core.userdetails.UserDetails) {            username =                    ((org.springframework.security.core.userdetails.UserDetails)principal).getUsername();        } else {            username = principal.toString();        }        return username;    }}
```

**会话控制**

除此，我们还可以进行会话管理，比如不使用session，然后设置Session的生命时长。

**1）是否使用Session**

| 机制       | 描述                                                         |
| ---------- | ------------------------------------------------------------ |
| always     | 如果没有session存在就创建一个                                |
| ifRequired | 如果需要就创建一个Session(默认)登录时                        |
| never      | SpringSecurity 将不会创建Session,但是如果应用中其他地方创建了Session,那么SpringSecurity将会使用它。 |
| stateless  | SpringSecurity将绝对不会创建Session,也不使用Session          |

当以后我们改为token的，就要用到 stateless。怎么设置呢，即在之前的WebSecurityConfig类中添加 http下面的内容。

```java
				.and().sessionManagement()  //关闭session                .sessionCreationPolicy(SessionCreationPolicy.STATELESS);
```

即：

```java
package com.itheima.springsecurity.config;import org.springframework.context.annotation.Bean;import org.springframework.context.annotation.Configuration;import org.springframework.security.config.annotation.web.builders.HttpSecurity;import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;import org.springframework.security.config.http.SessionCreationPolicy;import org.springframework.security.core.userdetails.User;import org.springframework.security.core.userdetails.UserDetailsService;import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;import org.springframework.security.crypto.password.NoOpPasswordEncoder;import org.springframework.security.crypto.password.PasswordEncoder;import org.springframework.security.provisioning.InMemoryUserDetailsManager;/** * @author Administrator * @version 1.0 **/@Configurationpublic class WebSecurityConfig extends WebSecurityConfigurerAdapter {    //密码编码器    @Bean    public PasswordEncoder passwordEncoder(){        //return NoOpPasswordEncoder.getInstance();        return new BCryptPasswordEncoder();    }    //安全拦截机制（最重要）    @Override    protected void configure(HttpSecurity http) throws Exception {        http                .csrf().disable()   //屏蔽CSRF控制,即spring security不再限制CSRF                .authorizeRequests()                .antMatchers("/r/r1").hasAuthority("p1")                .antMatchers("/r/r2").hasAuthority("p2")                .antMatchers("/r/**").authenticated()//所有/r/**的请求必须认证通过                .anyRequest().permitAll()//除了/r/**，其它的请求可以访问                .and()                .formLogin()//允许表单登录                    .loginPage("/login-view") //登录页面                    .loginProcessingUrl("/login")                    .successForwardUrl("/login-success")  //自定义登录成功的页面地址                .and().sessionManagement()  //关闭session                .sessionCreationPolicy(SessionCreationPolicy.STATELESS);    }}
```

**2）会话超时**
可以再sevlet容器中设置Session的超时时间,如下设置Session有效期为3600s;
spring boot 配置文件:

```properties
server.servlet.session.timeout=3600s
```

session超时之后,可以通过Spring Security 设置跳转的路径。

```java
http.sessionManagement().expiredUrl("/login‐view?error=EXPIRED_SESSION").invalidSessionUrl("/login‐view?error=INVALID_SESSION");
```

expired指session过期,invalidSession指传入的sessionid无效。

### 自定义退出

>我们不定义，只要请求/logout ，那么就会退出登录状态了。当然我们可以对退出，进行自定义

我们可以通过配置以下来进行自定义退出，即在上面的WebSecurityConfig类中。追加相关配置

```java
@Overrideprotected void configure(HttpSecurity http) throws Exception {http.authorizeRequests()//....and().logout()            //(1).logoutUrl("/logout") // (2).logoutSuccessUrl("/login‐view?logout") // (3).logoutSuccessHandler(logoutSuccessHandler)  //(4).addLogoutHandler(logoutHandler) // (5).invalidateHttpSession(true); // (6)}
```

(1)提供系统退出支持,使用 WebSecurityConfigurerAdapter 会自动被应用
(2)设置触发退出操作的URL (默认是 /logout ).
(3)退出之后跳转的URL。默认是 /login?logout 。
(4)定制的 LogoutSuccessHandler ,用于实现用户退出成功时的处理。如果指定了这个选项那么
logoutSuccessUrl() 的设置会被忽略。
(5)添加一个 LogoutHandler ,用于实现用户退出时的清理工作.默认 SecurityContextLogoutHandler 会被添加
为最后一个 LogoutHandler 。
(6)指定是否在退出时让 HttpSession 无效。 默认设置为 true。
**注意:如果让logout在GET请求下生效,必须关闭防止CSRF攻击csrf().disable()。如果开启了CSRF,必须使用**
**post方式请求/logout**



### 连接数据库授权

>环境：与上面的紧密相关，推荐clone GIT： 
>
>之前我们的用户权限是静态的，即不是从数据库获取的权限。
>
>下面我们就来连接数据库，根据用户id获取用户所具有的权限。所以在构建 UserDetails时，加入“权限数组”。下面就工作其它就是写数据库的环境与写Dao，然后在 构建UserDetails返回SpringDataUserDetailsService这个类中调用，再构建成字符数组加入UserDetails构建中。



数据库环境

在 <a href="#connectDBAuth">连接数组库认证</a>的数据库`user_db` 下，创建其它表，数据库导出的脚本如下：

```sql
/* Navicat Premium Data Transfer Source Server         : zj Source Server Type    : MySQL Source Server Version : 50733 Source Host           : 127.0.0.1:3306 Source Schema         : user_db Target Server Type    : MySQL Target Server Version : 50733 File Encoding         : 65001 Date: 04/06/2021 17:09:26*/SET NAMES utf8mb4;SET FOREIGN_KEY_CHECKS = 0;-- ------------------------------ Table structure for t_permission-- ----------------------------DROP TABLE IF EXISTS `t_permission`;CREATE TABLE `t_permission` (  `id` varchar(32) NOT NULL,  `code` varchar(32) NOT NULL COMMENT '权限标识符',  `description` varchar(64) DEFAULT NULL COMMENT '描述',  `url` varchar(128) DEFAULT NULL COMMENT '请求地址',  PRIMARY KEY (`id`)) ENGINE=InnoDB DEFAULT CHARSET=utf8;-- ------------------------------ Records of t_permission-- ----------------------------BEGIN;INSERT INTO `t_permission` VALUES ('1', 'p1', '测试资源\n1', '/r/r1');INSERT INTO `t_permission` VALUES ('2', 'p3', '测试资源2', '/r/r2');COMMIT;-- ------------------------------ Table structure for t_role-- ----------------------------DROP TABLE IF EXISTS `t_role`;CREATE TABLE `t_role` (  `id` varchar(32) NOT NULL,  `role_name` varchar(255) DEFAULT NULL,  `description` varchar(255) DEFAULT NULL,  `create_time` datetime DEFAULT NULL,  `update_time` datetime DEFAULT NULL,  `status` char(1) NOT NULL,  PRIMARY KEY (`id`),  UNIQUE KEY `unique_role_name` (`role_name`)) ENGINE=InnoDB DEFAULT CHARSET=utf8;-- ------------------------------ Records of t_role-- ----------------------------BEGIN;INSERT INTO `t_role` VALUES ('1', '管理员', NULL, NULL, NULL, '');COMMIT;-- ------------------------------ Table structure for t_role_permission-- ----------------------------DROP TABLE IF EXISTS `t_role_permission`;CREATE TABLE `t_role_permission` (  `role_id` varchar(32) NOT NULL,  `permission_id` varchar(32) NOT NULL,  PRIMARY KEY (`role_id`,`permission_id`)) ENGINE=InnoDB DEFAULT CHARSET=utf8;-- ------------------------------ Records of t_role_permission-- ----------------------------BEGIN;INSERT INTO `t_role_permission` VALUES ('1', '1');INSERT INTO `t_role_permission` VALUES ('1', '2');COMMIT;-- ------------------------------ Table structure for t_user-- ----------------------------DROP TABLE IF EXISTS `t_user`;CREATE TABLE `t_user` (  `id` bigint(20) NOT NULL COMMENT '用户id',  `username` varchar(64) NOT NULL,  `password` varchar(64) NOT NULL,  `fullname` varchar(255) NOT NULL COMMENT '用户姓名',  `mobile` varchar(11) DEFAULT NULL COMMENT '手机号',  PRIMARY KEY (`id`) USING BTREE) ENGINE=InnoDB DEFAULT CHARSET=utf8 ROW_FORMAT=DYNAMIC;-- ------------------------------ Records of t_user-- ----------------------------BEGIN;INSERT INTO `t_user` VALUES (1, 'root', '$2a$10$sZ8wGx4y/pmB3X8BAFelS.jjGc6LO0x9n1asGW/XEOOeP0auvadJq', '管理员', NULL);COMMIT;-- ------------------------------ Table structure for t_user_role-- ----------------------------DROP TABLE IF EXISTS `t_user_role`;CREATE TABLE `t_user_role` (  `user_id` varchar(32) NOT NULL,  `role_id` varchar(32) NOT NULL,  `create_time` datetime DEFAULT NULL,  `creator` varchar(255) DEFAULT NULL,  PRIMARY KEY (`user_id`,`role_id`)) ENGINE=InnoDB DEFAULT CHARSET=utf8;-- ------------------------------ Records of t_user_role-- ----------------------------BEGIN;INSERT INTO `t_user_role` VALUES ('1', '1', NULL, NULL);COMMIT;SET FOREIGN_KEY_CHECKS = 1;
```



**构建Dao**

在model下创建PermissionDto模型类：

```java
package com.itheima.springsecurity.model;import lombok.AllArgsConstructor;import lombok.Data;import lombok.NoArgsConstructor;@Data@AllArgsConstructor@NoArgsConstructorpublic class PermissionDto {    private String id;    private String code;    private String description;    private String url;}
```



Dao:

```java
package com.itheima.springsecurity.dao;import com.itheima.springsecurity.model.PermissionDto;import com.itheima.springsecurity.model.UserDto;import org.apache.ibatis.annotations.Mapper;import org.apache.ibatis.annotations.Param;import java.util.List;@Mapperpublic interface UserDao {    UserDto getUserByname(@Param("username") String username);    List<PermissionDto> getPermissionByname(@Param("id") String id);}
```



Mapper:  resources > mapper >  UserDtoMapper.xml:  加入

```xml
<?xml version="1.0" encoding="UTF-8" ?><!DOCTYPE mapper        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"        "http://mybatis.org/dtd/mybatis-3-mapper.dtd"><mapper namespace="com.itheima.springsecurity.dao.UserDao">    <resultMap id="userData" type="com.itheima.springsecurity.model.UserDto" >        <id column="id" property="id" jdbcType="BIGINT"></id>        <result column="username" property="username" jdbcType="VARCHAR"></result>        <result column="password" property="password" jdbcType="VARCHAR"></result>        <result column="fullname" property="fullname" jdbcType="VARCHAR"></result>        <result column="mobile" property="mobile" jdbcType="VARCHAR"></result>    </resultMap>    <resultMap id="permissionData" type="com.itheima.springsecurity.model.PermissionDto" >        <id column="user_id" property="id" jdbcType="VARCHAR" />        <result column="code" property="code" jdbcType="VARCHAR" />        <result column="description" property="description" jdbcType="VARCHAR" />        <result column="url" property="url" jdbcType="VARCHAR" />    </resultMap>    <select id="getUserByname" parameterType="String" resultMap="userData" >        select * from t_user where username=#{username}    </select>        <select id="getPermissionByname" parameterType="String" resultMap="permissionData" >        SELECT user_id, CODE, description, url FROM            (                SELECT  ur.user_id,rp.permission_id  FROM t_user_role ur                LEFT JOIN t_role_permission rp ON rp.role_id=ur.role_id   WHERE ur.user_id=#{id}            ) AS t_cre        LEFT JOIN t_permission pe ON pe.id=t_cre.permission_id;    </select></mapper>
```

**使用Dao**

修改service >  SpringDataUserDetailsService: 

```java
package com.itheima.springsecurity.service;import com.itheima.springsecurity.dao.UserDao;import com.itheima.springsecurity.model.PermissionDto;import com.itheima.springsecurity.model.UserDto;import lombok.extern.slf4j.Slf4j;import org.springframework.security.core.userdetails.User;import org.springframework.security.core.userdetails.UserDetails;import org.springframework.security.core.userdetails.UserDetailsService;import org.springframework.security.core.userdetails.UsernameNotFoundException;import org.springframework.stereotype.Service;import javax.annotation.Resource;import java.util.ArrayList;import java.util.List;@Service@Slf4jpublic class SpringDataUserDetailsService implements UserDetailsService {    @Resource    private UserDao userDao;    @Override    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {        //登录账号        log.info("**********登录的账号是："+username);                //1）连接数据库认证        //根据账号去查询数据库        //因为Security存在User这个类，所以下面我们写的这个User不能再引入了，就能以下面的方式定义是我们写的User        UserDto userDto = userDao.getUserByname(username);        log.info("**********从数据库获取的用户信息："+userDto.toString());        //2）连接数据库授权！！        List<PermissionDto> list = userDao.getPermissionByname(userDto.getId() + "");        log.info("**********权限数组记录数："+list.size());        List<String> permissions = new ArrayList<>();        list.iterator().forEachRemaining(c -> permissions.add(c.getCode()));        String[] perarray = new String[permissions.size()];        permissions.toArray(perarray);        //这里暂时使用静态数据        UserDetails userDeatill = User.withUsername(userDto.getUsername()).password(userDto.getPassword()).authorities(perarray).build();        return userDeatill;    }}
```



### web授权

>web授权，就是我们之前写在`WebSecurityConfig `配置类中的，比如  .antMatchers("/r/r1").hasAuthority("p1")   
>
>我们在写时，要特别注意顺序，因为只对最先命中的生效。



在上面例子中我们完成了认证拦截,并对/r/**下的某些资源进行简单的授权保护,但是我们想进行灵活的授权控
制该怎么做呢?通过给 http.authorizeRequests() 添加多个子节点来定制需求到我们的URL,如下代码:

```java
@Overrideprotected void configure(HttpSecurity http) throws Exception {http.authorizeRequests()  (1).antMatchers("/r/r1").hasAuthority("p1") (2).antMatchers("/r/r2").hasAuthority("p2") (3).antMatchers("/r/r3").access("hasAuthority('p1') and hasAuthority('p2')") (4).antMatchers("/r/**").authenticated() (5).anyRequest().permitAll() (6).and().formLogin()// ...}
```

(1) http.authorizeRequests() 方法有多个子节点,每个macher按照他们的声明顺序执行。
(2)指定"/r/r1"URL,拥有p1权限能够访问
(3)指定"/r/r2"URL,拥有p2权限能够访问

( 4)指定了"/r/r3"URL,同时拥有p1和p2权限才能够访问

(5)指定了除了r1、r2、r3之外"/r/**"资源,同时通过身份认证就能够访问,这里使用SpEL(Spring Expression
Language)表达式。
(6)剩余的尚未匹配的资源,不做保护。



**保护URL常用的方法有:**
authenticated() 保护URL,需要用户登录
permitAll() 指定URL无需保护,一般应用与静态资源文件
hasRole(String role) 限制单个角色访问,角色将被增加 “ROLE_” .所以”ADMIN” 将和 “ROLE_ADMIN”进行比较.
hasAuthority(String authority) 限制单个权限访问
hasAnyRole(String... roles)允许多个角色访问.
hasAnyAuthority(String... authorities) 允许多个权限访问.
access(String attribute) 该方法使用 SpEL表达式, 所以可以创建复杂的限制.
hasIpAddress(String ipaddressExpression) 限制IP地址或子网



### 方法授权

>方法授权就是使用注解在方法，而不是之前我们使用的集中配置的方式。
>
>![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622804415658-1622804415652.png)
>
>因为下我们使用方法进行授权，所以我们需要将之前的集中授权注释掉。来使用我们方法进行授权。

1） 第一步，我们先注释掉集中式授权的方法，如上图

2）开启使用方法授权，在有@configuration注解下追加 `@EnableGlobalMethodSecurity` 注解来开启方法授权方式。如下：

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622804651788-1622804651782.png)

3）使用方法进行授权，做完以上二步后，我们就可以在Controller的方法上使用注解进行方法授权了。

如果想设置访问  `/r/r1` 需要`p1` 权限，那么我们在方法上使用 `@PreAuthorize` 注解，如下：

```java
 ....    @GetMapping(value = "/r/r1",produces = {"text/plain;charset=UTF-8"})    @PreAuthorize("hasAuthority('p1')")    public String r1(){        return getUsername()+"访问资源1";    }....
```

4）测试，访问`r/r1`  就可以发现可以方法，我们将 @PreAuthorize 注释的`p1` 权限改为用户不具有的权限比如p100, 再测试，就会发现报403了。博主测试成功！



## 分布式上的OAuth与SpringSecurity

>![image-20210604193355670](/home/zhuangjie/snap/typora/38/.config/Typora/typora-user-images/image-20210604193355670.png)
>
>分布式系统具体如下基本特点:
>1、分布性:每个部分都可以独立部署,服务之间交互通过网络进行通信,比如:订单服务、商品服务。
>2、伸缩性:每个部分都可以集群方式部署,并可针对部分结点进行硬件及软件扩容,具有一定的伸缩能力。
>3、共享性:每个部分都可以作为共享资源对外提供服务,多个部分可能有操作共享资源的情况。
>4、开放性:每个部分根据需求都可以对外发布共享资源的访问接口,并可允许第三方系统访问。
>
>**分布式认证与授权的需求**
>
>分布式系统的每个服务都会有认证、授权的需求,如果每个服务都实现一套认证授权逻辑会非常冗余,考虑分布式系统共享性的特点,需要由独立的认证服务处理系统认证授权的请求;考虑分布式系统开放性的特点,不公对系统内部服务提供认证,对第三方系统也要提供认证。分布式认证的需求总结如下:
>**统一认证授权**
>提供独立的认证服务,统一处理认证授权。
>无论是不同类型的用户,还是不同种类的客户端(web端,H5、APP),均采用一致的认证、权限、会话机制,实现统一认证授权要实现统一则认证方式必须可扩展,支持各种认证需求,比如:用户名密码认证、短信验证码、二维码、人脸识别认证方式,并可以非常灵活的切换。
>
>**应用接入认证**
>应提供扩展和开放能力,提供安全的系统对接机制,并可开放部分API给接入第三方使用,一方应用(内部 系统服务)和三方应用(第三方应用)均采用统一机制接入。
>
>**Session与token哪种方式更适合分布式？**
>
>我们知道Session登录后，Session是存在所在服务器上的，而对于分布式，我们就需要以下才能保证Session为分布式服务。
>
>**Session复制:**多台应用服务器之间同步session,使session保持一致,对外透明。
>**Session黏贴:**当用户访问集群中某台服务器后,强制指定后续所有请求均落到此机器上。
>**Session集中存储：**将Session存入分布式缓存中,所有服务器应用实例统一从分布式缓存中存取Session。
>
>总体来讲,基于session认证的认证方式,可以更好的在服务端对会话进行控制,且安全性较高。但是,session机制方式基于cookie,在复杂多样的移动客户端上不能有效的使用,并且无法跨域,另外随着系统的扩展需提高session的复制、黏贴及存储的容错性。
>
>而基于token:
>
>基于token的认证方式,服务端不用存储认证数据,易维护扩展性强, 客户端可以把token 存在任意地方,并且可实现web和app统一认证机制。其缺点也很明显,token由于自包含信息,因此一般数据量较大,而且每次请求都需要传递,因此比较占带宽。另外,token的签名验签操作也会给cpu带来额外的处理负担。
>
>所以在分布式我们需要token的分式进行授权与认证。
>
>![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622807494475-1622807494450.png)
>
>而对于下面我们学习中，使用如下架构来学习：
>
>**技术方案**
>根据 选型的分析,决定采用基于token的认证方式,它的优点是:
>1、适合统一认证的机制,客户端、一方应用、三方应用都遵循一致的认证机制。
>2、token认证方式对第三方应用接入更适合,因为它更开放,可使用当前有流行的开放协议Oauth2.0、JWT等。
>3、一般情况服务端无需存储会话信息,减轻了服务端的压力。
>分布式系统认证技术方案见下图:
>
>![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622807551922-1622807551911.png)
>
>流程描述:
>(1)用户通过接入方(应用)登录,接入方采取OAuth2.0方式在统一认证服务(UAA)中认证。
>(2)认证服务(UAA)调用验证该用户的身份是否合法,并获取用户权限信息。
>(3)认证服务(UAA)获取接入方权限信息,并验证接入方是否合法。
>(4)若登录用户以及接入方都合法,认证服务生成jwt令牌返回给接入方,其中jwt中包含了用户权限及接入方权限。
>(5)后续,接入方携带jwt令牌对API网关内的微服务资源进行访问。
>(6)API网关对令牌解析、并验证接入方的权限是否能够访问本次请求的微服务。
>(7)如果接入方的权限没问题,API网关将原请auaa求header中附加解析后的明文Token,并将请求转发至微服务。
>(8)微服务收到请求,明文token中包含登录用户的身份和权限信息。因此后续微服务自己可以干两件事:1,用户授权拦截(看当前用户是否有权访问该资源)2,将用户信息存储进当前线程上下文(有利于后续业务逻辑随时获取当前用户信息)
>
>**OAauth2.0**
>
>Auth(开放授权)是一个开放标准,允许用户授权第三方应用访问他们存储在另外的服务提供者上的信息,而不
>需要将用户名和密码提供给第三方应用或分享他们数据的所有内容。OAuth2.0是OAuth协议的延续版本,但不向后兼容OAuth 1.0即完全废止了OAuth1.0。很多大公司如Google,Yahoo,Microsoft等都提供了OAUTH认证服务,这些都足以说明OAUTH标准逐渐成为开放资源授权的标准。
>
>![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622857914238-1622857914235.png)
>
>其实，一个OAauto系统内，有客户端，资源拥有者（用户）,授权服务器、资源服务器。第三方想要获取到客户的端就可以进行登录了，量如何获取用户的信息，首先需要授权服务器需要话询问用户是否给第三方服务器授权，确认授权后，就会给第三方服务器纷发token，第三方服务器拿着token就可以从资源服务器获取用户信息了，最后进行登录。
>
>Spring Cloud Security OAuth2
>
>能实现对用户的合法性进行验证并颁发token等功能
>
>![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622858517229-1622858517212.png)
>
>

### OAuth2.0初体验

OAuth2.0初体验的全部代码：<a href="https://github.com/18476305640/SpringSecurity/tree/oauthinit">github</a>

>以下步骤：在OAuth2.0初体验中整个流程如下：
>
>![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622944776075-1622944776069.png)
>
>在浏览器获取`授权码`  时我们需要验证身份，如果账号密码认证，这里要使用之前的单机版中的认证，即需要连接数据库进行身份认证+我们需要配置AuthorizationServer（OAuth2.0的配置1）、TokenConfigOAuth2.0的配置2）、WebSecurityConfig（认证配置）的配置：
>
>1）AuthorizationServer配置：
>
>继承` AuthorizationServerConfigurerAdapter`  重写一些方式（配置）: 
>
>既然要完成认证,它首先得知道客户端信息从哪儿读取,因此要进行客户端详情配置。
>既然要颁发token,那必须得定义token的相关endpoint,以及token如何存取,以及客户端支持哪些类型的token。既然暴露除了一些endpoint,那对这些endpoint可以定义一些安全上的约束等。
>
>2）TokenConfig配置：具体如何存储token
>
>3）WebSecurityConfig配置：SpringSecurity 安全机制
>
>X） 除了上面的配置外，我们需要将之前的SpringSecrurity从数据库获取账号密码进行安全认证的一些类，比如model、dao、mapper、然后在SpringDataUserDetailsService上调用dao实现认证功能。
>
>以下步骤：创建父工程（创建module、pom）、一个子工程(创建module、pom、写yml、主启动类、业务类[二个OAuth配置+认证全套] )

开始

#### 父工程

1）创建模块 SpringSecurityOAauth2

2）pom

```xml
<?xml version="1.0" encoding="UTF-8"?><project xmlns="http://maven.apache.org/POM/4.0.0"         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">    <modelVersion>4.0.0</modelVersion>    <groupId>com.itheima.oaauth</groupId>    <artifactId>SpringSecurityOAauth2</artifactId>    <packaging>pom</packaging>    <version>1.0-SNAPSHOT</version>    <modules>        <module>distributed-security-uaa</module>        <module>distributed-security-order</module>    </modules>    <distributionManagement>        <site>            <id>website</id>            <url>scp://webhost.company.com/www/website</url>        </site>    </distributionManagement>    <!--统一管理jar包版本-->    <properties>        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>        <maven.compiler.source>1.8</maven.compiler.source>        <maven.compiler.target>1.8</maven.compiler.target>        <junit.version>4.12</junit.version>        <lombok.version>1.16.18</lombok.version>        <mysql.version>5.1.47</mysql.version>        <druid.version>1.1.16</druid.version>        <mybatis.spring.boot.version>1.3.0</mybatis.spring.boot.version>        <jwt.version>1.0.10.RELEASE</jwt.version>        <oauth.version>2.1.3.RELEASE</oauth.version>    </properties>    <!--子模块继承之后，提供作用：锁定版本+子module不用groupId和version-->    <dependencyManagement>        <dependencies>            <!--spring boot 2.2.2-->            <dependency>                <groupId>org.springframework.boot</groupId>                <artifactId>spring-boot-dependencies</artifactId>                <version>2.2.2.RELEASE</version>                <type>pom</type>                <scope>import</scope>            </dependency>            <!--spring cloud Hoxton.SR1-->            <dependency>                <groupId>org.springframework.cloud</groupId>                <artifactId>spring-cloud-dependencies</artifactId>                <version>Hoxton.SR1</version>                <type>pom</type>                <scope>import</scope>            </dependency>            <!--spring cloud alibaba 2.1.0.RELEASE-->            <dependency>                <groupId>com.alibaba.cloud</groupId>                <artifactId>spring-cloud-alibaba-dependencies</artifactId>                <version>2.1.0.RELEASE</version>                <type>pom</type>                <scope>import</scope>            </dependency>            <dependency>                <groupId>mysql</groupId>                <artifactId>mysql-connector-java</artifactId>                <version>${mysql.version}</version>            </dependency>            <dependency>                <groupId>com.alibaba</groupId>                <artifactId>druid</artifactId>                <version>${druid.version}</version>            </dependency>            <dependency>                <groupId>org.mybatis.spring.boot</groupId>                <artifactId>mybatis-spring-boot-starter</artifactId>                <version>${mybatis.spring.boot.version}</version>            </dependency>            <dependency>                <groupId>junit</groupId>                <artifactId>junit</artifactId>                <version>${junit.version}</version>            </dependency>            <dependency>                <groupId>org.projectlombok</groupId>                <artifactId>lombok</artifactId>                <version>${lombok.version}</version>                <optional>true</optional>            </dependency>            <!--OAauth 相关父工程依赖，而SpringSecurity自带在此无需加入-->            <dependency>                <groupId>javax.interceptor</groupId>                <artifactId>javax.interceptor-api</artifactId>                <version>1.2</version>            </dependency>            <dependency>                <groupId>com.alibaba</groupId>                <artifactId>fastjson</artifactId>                <version>1.2.47</version>            </dependency>            <dependency>                <groupId>org.springframework.security</groupId>                <artifactId>spring-security-jwt</artifactId>                <version>1.0.10.RELEASE</version>            </dependency>            <dependency>                <groupId>org.springframework.security.oauth.boot</groupId>                <artifactId>spring-security-oauth2-autoconfigure</artifactId>                <version>2.1.3.RELEASE</version>            </dependency>        </dependencies>    </dependencyManagement>    <build>        <plugins>            <plugin>                <groupId>org.springframework.boot</groupId>                <artifactId>spring-boot-maven-plugin</artifactId>                <version>2.4.4</version>                <configuration>                    <fork>true</fork>                    <addResources>true</addResources>                </configuration>            </plugin>        </plugins>    </build></project>
```



#### 子工程

1）创建模块 `distributed-security-uaa`（授权服务器）

2）pom

```xml
<?xml version="1.0" encoding="UTF-8"?><project xmlns="http://maven.apache.org/POM/4.0.0"         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">    <parent>        <artifactId>SpringSecurityOAauth2</artifactId>        <groupId>com.itheima.oaauth</groupId>        <version>1.0-SNAPSHOT</version>    </parent>    <modelVersion>4.0.0</modelVersion>    <artifactId>distributed-security-uaa</artifactId>    <properties>        <maven.compiler.source>8</maven.compiler.source>        <maven.compiler.target>8</maven.compiler.target>    </properties>    <dependencies>        <!--web/actuator这两个一般一起使用，写在一起-->        <dependency>            <groupId>org.springframework.boot</groupId>            <artifactId>spring-boot-starter-web</artifactId>        </dependency>        <!--监控-->        <dependency>            <groupId>org.springframework.boot</groupId>            <artifactId>spring-boot-starter-actuator</artifactId>        </dependency>        <!--        &lt;!&ndash;seata&ndash;&gt;-->        <!--        <dependency>-->        <!--            <groupId>com.alibaba.cloud</groupId>-->        <!--            <artifactId>spring-cloud-starter-alibaba-seata</artifactId>-->        <!--            &lt;!&ndash; 因为兼容版本问题,所以需要剔除它自带的seata的包 &ndash;&gt;-->        <!--            <exclusions>-->        <!--                <exclusion>-->        <!--                    <artifactId>seata-all</artifactId>-->        <!--                    <groupId>io.seata</groupId>-->        <!--                </exclusion>-->        <!--            </exclusions>-->        <!--        </dependency>-->        <!--        <dependency>-->        <!--            <groupId>io.seata</groupId>-->        <!--            <artifactId>seata-all</artifactId>-->        <!--            <version>1.0.0</version>-->        <!--        </dependency>-->        <!--        &lt;!&ndash;openFeign：微服务之间的调用不适用ribbon就是用feign&ndash;&gt;-->        <!--        <dependency>-->        <!--            <groupId>org.springframework.cloud</groupId>-->        <!--            <artifactId>spring-cloud-starter-openfeign</artifactId>-->        <!--        </dependency>-->        <!--        &lt;!&ndash;spring cloud alibaba nacos&ndash;&gt;-->        <!--        <dependency>-->        <!--            <groupId>com.alibaba.cloud</groupId>-->        <!--            <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>-->        <!--        </dependency>-->        <!--        &lt;!&ndash;SpringCloud alibaba sentinel-datasource-nacos：后续做持久化用到&ndash;&gt;-->        <!--        <dependency>-->        <!--            <groupId>com.alibaba.csp</groupId>-->        <!--            <artifactId>sentinel-datasource-nacos</artifactId>-->        <!--        </dependency>-->        <!--        &lt;!&ndash;SpringCloud alibaba Sentinel&ndash;&gt;-->        <!--        <dependency>-->        <!--            <groupId>com.alibaba.cloud</groupId>-->        <!--            <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>-->        <!--        </dependency>-->        <!--Mybatis和SpringBoot的整合-->        <dependency>            <groupId>org.mybatis.spring.boot</groupId>            <artifactId>mybatis-spring-boot-starter</artifactId>        </dependency>        <dependency>            <groupId>com.alibaba</groupId>            <artifactId>druid</artifactId>            <!--如果没写版本,从父层面找,找到了就直接用,全局统一-->        </dependency>        <!--mysql-connector-java-->        <dependency>            <groupId>mysql</groupId>            <artifactId>mysql-connector-java</artifactId>        </dependency>        <!--jdbc-->        <dependency>            <groupId>org.springframework.boot</groupId>            <artifactId>spring-boot-starter-jdbc</artifactId>        </dependency>        <!--热部署-->        <dependency>            <groupId>org.springframework.boot</groupId>            <artifactId>spring-boot-devtools</artifactId>            <scope>runtime</scope>            <optional>true</optional>        </dependency>        <dependency>            <groupId>org.projectlombok</groupId>            <artifactId>lombok</artifactId>            <optional>true</optional>        </dependency>        <dependency>            <groupId>org.springframework.boot</groupId>            <artifactId>spring-boot-starter-test</artifactId>            <scope>test</scope>        </dependency>        <!--以下是>spring security依赖-->        <dependency>            <groupId>org.springframework.boot</groupId>            <artifactId>spring-boot-starter-security</artifactId>        </dependency>        <!--上面是之前单机版授权认证的配置，以下就OAuth学习相关依赖-->        <dependency>            <groupId>com.alibaba</groupId>            <artifactId>fastjson</artifactId>        </dependency>        <dependency>            <groupId>org.springframework.cloud</groupId>            <artifactId>spring-cloud-starter-oauth2</artifactId>        </dependency>        <dependency>            <groupId>org.springframework.security</groupId>            <artifactId>spring-security-jwt</artifactId>        </dependency>        <dependency>            <groupId>org.springframework.boot</groupId>            <artifactId>spring-boot-starter-freemarker</artifactId>        </dependency>        <dependency>            <groupId>org.springframework.data</groupId>            <artifactId>spring-data-commons</artifactId>        </dependency>        <dependency>            <groupId>org.springframework.cloud</groupId>            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>        </dependency>        <dependency>            <groupId>org.springframework.cloud</groupId>            <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>        </dependency>        <dependency>            <groupId>org.springframework.cloud</groupId>            <artifactId>spring-cloud-starter-netflix-ribbon</artifactId>        </dependency>        <dependency>            <groupId>org.springframework.cloud</groupId>            <artifactId>spring-cloud-starter-openfeign</artifactId>        </dependency>        <dependency>            <groupId>com.netflix.hystrix</groupId>            <artifactId>hystrix-javanica</artifactId>        </dependency>        <dependency>            <groupId>org.springframework.retry</groupId>            <artifactId>spring-retry</artifactId>        </dependency>    </dependencies></project>
```

3）写yml

```yaml
server:  port: 53020  servlet:    context‐path: /uaa#  tomcat:#    protocol_header: x‐forwarded‐proto#    remote_ip_header: x‐forwarded‐for#  use‐forward‐headers: truespring:  application:    name: uaa‐service  datasource:    type: com.alibaba.druid.pool.DruidDataSource    driver-class-name: org.gjt.mm.mysql.Driver    url: jdbc:mysql://localhost:3306/user_db?useUnicode=true&characterEncoding-utr-8&useSSL=false    username: root    password: 3333#  freemarker:#    charset: UTF-8#    content‐type: text/html#    enabled: true#    request‐context‐attribute: rc#    suffix: .html#  http:#    encoding:#      charset: UTF-8#      enabled: true#      force: true#  main:#    allow‐bean‐definition‐overriding: true#  mvc:#    throw‐exception‐if‐no‐handler‐found: true#  resources:#    add‐mappings: falsefeign:  compression:    request:      enabled: true      mime‐types:        - text/xml        - application/xml        - application/json      min‐request‐size: 2048    response:      enabled: true  hystrix:    enabled: true#logging:#  level:#    org:#      springframework:#        web: info#    root: debugmanagement:  endpoints:    web:      exposure:        include: refresh,health,info,envmybatis:  mapper-locations: classpath:mapper/*.xml  type-aliases-package: com.itheima.oauth.model
```

4）主启动类： com.itheima.oauth > UAAServer

```java
package com.itheima.oauth;import org.springframework.boot.SpringApplication;import org.springframework.boot.autoconfigure.SpringBootApplication;import org.springframework.cloud.client.discovery.EnableDiscoveryClient;import org.springframework.cloud.netflix.hystrix.EnableHystrix;import org.springframework.cloud.openfeign.EnableFeignClients;@SpringBootApplication@EnableDiscoveryClient@EnableHystrix@EnableFeignClients(basePackages = {"com.itheima.oauth"})public class UAAServer {    public static void main(String[] args) {        SpringApplication.run(UAAServer.class, args);    }}
```

5）业务类



**两个OAuth配置类：**

AuthorizationServer

```java
package com.itheima.oauth.config;import org.springframework.beans.factory.annotation.Autowired;import org.springframework.context.annotation.Bean;import org.springframework.context.annotation.Configuration;import org.springframework.security.authentication.AuthenticationManager;import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;import org.springframework.security.oauth2.config.annotation.configurers.ClientDetailsServiceConfigurer;import org.springframework.security.oauth2.config.annotation.web.configuration.AuthorizationServerConfigurerAdapter;import org.springframework.security.oauth2.config.annotation.web.configuration.EnableAuthorizationServer;import org.springframework.security.oauth2.config.annotation.web.configurers.AuthorizationServerEndpointsConfigurer;import org.springframework.security.oauth2.config.annotation.web.configurers.AuthorizationServerSecurityConfigurer;import org.springframework.security.oauth2.provider.ClientDetailsService;import org.springframework.security.oauth2.provider.code.AuthorizationCodeServices;import org.springframework.security.oauth2.provider.code.InMemoryAuthorizationCodeServices;import org.springframework.security.oauth2.provider.token.AuthorizationServerTokenServices;import org.springframework.security.oauth2.provider.token.DefaultTokenServices;import org.springframework.security.oauth2.provider.token.TokenStore;import org.springframework.http.HttpMethod;/** * @author Administrator * @version 1.0 * 授权服务配置 **/@Configuration@EnableAuthorizationServerpublic class AuthorizationServer extends AuthorizationServerConfigurerAdapter {    //AuthorizationServerTokenServices中使用    @Autowired    private TokenStore tokenStore;    @Autowired    private ClientDetailsService clientDetailsService;    //令牌访问端点配置    @Autowired    private AuthorizationCodeServices authorizationCodeServices;    @Autowired    private AuthenticationManager authenticationManager;    //客户端详情服务    @Override    public void configure(ClientDetailsServiceConfigurer clients)            throws Exception {        //clients.withClientDetails(clientDetailsService);        clients.inMemory()// 使用in-memory存储                .withClient("c1")// client_id                .secret(new BCryptPasswordEncoder().encode("secret"))//客户端密钥                .resourceIds("res1")//资源列表                .authorizedGrantTypes("authorization_code", "password","client_credentials","implicit","refresh_token")// 该client允许的授权类型authorization_code,password,refresh_token,implicit,client_credentials                .scopes("all")// 允许的授权范围                .autoApprove(false)//false跳转到授权页面                //加上验证回调地址                .redirectUris("http://www.baidu.com");    }    @Bean    public AuthorizationServerTokenServices tokenService() {        DefaultTokenServices service=new DefaultTokenServices();        service.setClientDetailsService(clientDetailsService);        service.setSupportRefreshToken(true);        service.setTokenStore(tokenStore);        service.setAccessTokenValiditySeconds(7200); // 令牌默认有效期2小时        service.setRefreshTokenValiditySeconds(259200); // 刷新令牌默认有效期3天        return service;    }    //设置授权码模式的授权码如何存取，暂时采用内存方式    @Bean    public AuthorizationCodeServices authorizationCodeServices() { //设置授权码模式的授权码如何存取,暂时采用内存方式        return new InMemoryAuthorizationCodeServices();    }    @Override    public void configure(AuthorizationServerEndpointsConfigurer endpoints) {        endpoints                .authenticationManager(authenticationManager)                .authorizationCodeServices(authorizationCodeServices)                .tokenServices(tokenService())                .allowedTokenEndpointRequestMethods(HttpMethod.POST);    }    //配置令牌端点(Token Endpoint)的安全约束    @Override    public void configure(AuthorizationServerSecurityConfigurer security){        security                .tokenKeyAccess("permitAll()")                .checkTokenAccess("permitAll()")                .allowFormAuthenticationForClients();    }}
```

TokenConfig：

```java
package com.itheima.oauth.config;import org.springframework.context.annotation.Bean;import org.springframework.context.annotation.Configuration;import org.springframework.security.oauth2.provider.token.TokenStore;import org.springframework.security.oauth2.provider.token.store.InMemoryTokenStore;@Configurationpublic class TokenConfig {    //以怎样的方式存储Token    @Bean    public TokenStore tokenStore() {        return new InMemoryTokenStore();//内存    }}
```

**认证系列配置类与连接数据库创建Dao**

**model**

```java
package com.itheima.oauth.model;import lombok.AllArgsConstructor;import lombok.Data;import lombok.NoArgsConstructor;@Data@AllArgsConstructor@NoArgsConstructorpublic class PermissionDto {    private String id;    private String code;    private String description;    private String url;}
```



```java
package com.itheima.oauth.model;import lombok.AllArgsConstructor;import lombok.Data;import lombok.NoArgsConstructor;@Data@AllArgsConstructor@NoArgsConstructorpublic class UserDto {    private Integer id;    private String username;    private String password;    private String fullname;    private String mobile;}
```

**dao**

```java
package com.itheima.oauth.dao;import com.itheima.oauth.model.PermissionDto;import com.itheima.oauth.model.UserDto;import org.apache.ibatis.annotations.Mapper;import org.apache.ibatis.annotations.Param;import java.util.List;@Mapperpublic interface UserDao {    UserDto getUserByname(@Param("username") String username);    List<PermissionDto> getPermissionById(@Param("id") String id);}
```

**mapper**:  resource > UserDtoMapper.xml

```xml
<?xml version="1.0" encoding="UTF-8" ?><!DOCTYPE mapper        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"        "http://mybatis.org/dtd/mybatis-3-mapper.dtd"><mapper namespace="com.itheima.oauth.dao.UserDao">    <resultMap id="userData" type="com.itheima.oauth.model.UserDto" >        <id column="id" property="id" jdbcType="BIGINT"></id>        <result column="username" property="username" jdbcType="VARCHAR"></result>        <result column="password" property="password" jdbcType="VARCHAR"></result>        <result column="fullname" property="fullname" jdbcType="VARCHAR"></result>        <result column="mobile" property="mobile" jdbcType="VARCHAR"></result>    </resultMap>    <resultMap id="permissionData" type="com.itheima.oauth.model.PermissionDto" >        <id column="user_id" property="id" jdbcType="VARCHAR" />        <result column="code" property="code" jdbcType="VARCHAR" />        <result column="description" property="description" jdbcType="VARCHAR" />        <result column="url" property="url" jdbcType="VARCHAR" />    </resultMap>    <select id="getUserByname" parameterType="String" resultMap="userData" >        select * from t_user where username=#{username}    </select>        <select id="getPermissionById" parameterType="String" resultMap="permissionData" >        SELECT user_id, CODE, description, url FROM            (                SELECT  ur.user_id,rp.permission_id  FROM t_user_role ur                LEFT JOIN t_role_permission rp ON rp.role_id=ur.role_id   WHERE ur.user_id=#{id}            ) AS t_cre        LEFT JOIN t_permission pe ON pe.id=t_cre.permission_id;    </select></mapper>
```



WebSecurityConfig: 主体配置

```java
package com.itheima.oauth.config;import org.springframework.context.annotation.Bean;import org.springframework.context.annotation.Configuration;import org.springframework.security.authentication.AuthenticationManager;import org.springframework.security.config.annotation.method.configuration.EnableGlobalMethodSecurity;import org.springframework.security.config.annotation.web.builders.HttpSecurity;import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;import org.springframework.security.crypto.password.PasswordEncoder;@Configuration@EnableGlobalMethodSecurity(securedEnabled = true,prePostEnabled = true)public class WebSecurityConfig extends WebSecurityConfigurerAdapter {    @Bean    public PasswordEncoder passwordEncoder() {        return new BCryptPasswordEncoder();    }    @Bean    public AuthenticationManager authenticationManagerBean() throws Exception {        return super.authenticationManagerBean();    }    //安全拦截机制(最重要)    @Override    protected void configure(HttpSecurity http) throws Exception {        http.csrf().disable()                .authorizeRequests()                .antMatchers("/get").permitAll()                .antMatchers("/r/r1").hasAnyAuthority("p1")                .antMatchers("/login*").permitAll()                .anyRequest().authenticated()                .and()                .formLogin();    }}
```



SpringDataUserDetailsService 分离配置

```java
package com.itheima.oauth.service;


import com.itheima.oauth.dao.UserDao;
import com.itheima.oauth.model.PermissionDto;
import com.itheima.oauth.model.UserDto;
import lombok.extern.slf4j.Slf4j;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

import javax.annotation.Resource;
import java.util.ArrayList;
import java.util.List;

@Service
@Slf4j
public class SpringDataUserDetailsService implements UserDetailsService {
    @Resource
    private UserDao userDao;
    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        //登录账号
        log.info("**********登录的账号是："+username);

        //1）连接数据库认证
        //根据账号去查询数据库
        //因为Security存在User这个类，所以下面我们写的这个User不能再引入了，就能以下面的方式定义是我们写的User
        UserDto userDto = userDao.getUserByname(username);
        log.info("**********从数据库获取的用户信息："+userDto.toString());
        //2）连接数据库授权！！
        List<PermissionDto> list = userDao.getPermissionById(userDto.getId() + "");
        log.info("**********权限数组记录数："+list.size());
        List<String> permissions = new ArrayList<>();
        list.iterator().forEachRemaining(c -> permissions.add(c.getCode()));

        String[] perarray = new String[permissions.size()];
        permissions.toArray(perarray);
        //这里暂时使用静态数据
        UserDetails userDeatill = User.withUsername(userDto.getUsername()).password(userDto.getPassword()).authorities(perarray).build();
        return userDeatill;
    }
}
```



测试：启动服务，访问：http://127.0.0.1:53020/uaa/oauth/authorize?client_id=c1&response_type=code&scope=all&redirect_uri=http://www.baidu.com

登录，允许 -> 跳转到redirect_uri（http://www.baidu.com） ，就会看到redirect_uri 有一个code的参数，这就是授权码，然后将授权将用postman发post请求获取token：

http://127.0.0.1:53020/uaa/oauth/token?client_id=c1&client_secret=secret&grant_type=authorization_code&code=mmbCBa&redirect_uri=http://www.baidu.com

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622948762609-1622948762597.png)



就会返回json，里面就有access_token与refresh_token，到此成功！

#### #其它模式

除了上面的授权码模式外，还有其它模式，支持哪些模式，需要配置的，在上面我们已经配置好了，如下：

AuthorizationServer:

```java
    //客户端详情服务
    @Override
    public void configure(ClientDetailsServiceConfigurer clients)
            throws Exception {
...         
                .authorizedGrantTypes("authorization_code", "password","client_credentials","implicit","refresh_token")// 该client允许的授权类型authorization_code,password,refresh_token,implicit,client_credentials
....

    }
```

**简化模式**

一般来说,简化模式用于没有服务器端的第三方单页面应用,因为没有服务器端就无法接收授权码。

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622967457891-1622967457886-image.8GZ830.png)

/uaa/oauth/authorize?client_id=c1&response_type=token&scope=all&redirect_uri=http://www.baidu.com



注:fragment 主要是用来标识 URI 所标识资源里的某个资源,在 URI 的末尾通过 (#)作为 fragment 的开头,
其中 # 不属于 fragment 的值。如https://domain/index#L18这个 URI 中 L18 就是 fragment 的值。大家只需要
知道js通过响应浏览器地址栏变化的方式能获取到fragment 就行了。

**密码模式**

这种模式十分简单,但是却意味着直接将用户敏感信息泄漏给了client,因此这就说明这种模式只能用于client是我
们自己开发的情况下。因此密码模式一般用于我们自己开发的,第一方原生App或第一方单页面应用。

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622967536086-1622967536082-image.Y1T330.png)

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622967599943-1622967599934-image.LN3E40.png)

**客户端模式**

这种模式是最方便但最不安全的模式。因此这就要求我们对client完全的信任,而client本身也是安全的。因
此这种模式一般用来提供给我们完全信任的服务器端服务。比如,合作方系统对接,拉取一组用户信息。



![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622967705358-1622967705356-image.HZ5M40.png)

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622967776711-1622967776704-image.AFYD40.png)



END!



### 加入资源服务器

>我们在授权服务器得到token后，我们就可以访问资源服务器中的内容了（当一个请求拿着token来访问时，资源服务器会通过我们配置的指定授权服务的token有效性开发接口，来进行检验，检验token有验后，就解析用户具有哪些权限，如果权限满足访问的api接口时，就行通过执行业务）。当然，我们需要对资源服务器进行配置。下面是写资源服务器，写好后进行测试

1）写资源服务器

以下步骤：建module-> 改pom -> 写yml -> 主启动类 -> 业务类（配置类与资源url）

开始：

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622988093818-1622988093766.png)

**建module:**    distributed-security-order

**改pom：** 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>SpringSecurityOAauth2</artifactId>
        <groupId>com.itheima.oaauth</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>distributed-security-order</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>

<!--        <dependency>-->
<!--            <groupId>org.springframework.cloud</groupId>-->
<!--            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>-->
<!--        </dependency>-->

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-security</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-oauth2</artifactId>
        </dependency>
        <dependency>
            <groupId>javax.interceptor</groupId>
            <artifactId>javax.interceptor-api</artifactId>
        </dependency>

        <dependency>
            <groupId>com.alibaba</groupId>
            <artifactId>fastjson</artifactId>
        </dependency>

        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
        </dependency>


    </dependencies>

</project>
```

**写yml: (这里是properties,  <a href="https://toyaml.com/index.html">互转工具</a>)**

```properties
spring.application.name=order‐service
server.port=53021
spring.main.allow‐bean‐definition‐overriding = true
logging.level.root = debug
logging.level.org.springframework.web = info
spring.http.encoding.enabled = true
spring.http.encoding.charset = UTF-8
spring.http.encoding.force = true
server.tomcat.remote_ip_header = x‐forwarded‐for
server.tomcat.protocol_header = x‐forwarded‐proto
server.use‐forward‐headers = true
server.servlet.context‐path = /order
spring.freemarker.enabled = true
spring.freemarker.suffix = .html
spring.freemarker.request‐context‐attribute = rc
spring.freemarker.content‐type = text/html
spring.freemarker.charset = UTF-8
spring.mvc.throw‐exception‐if‐no‐handler‐found = true
spring.resources.add‐mappings = false
#eureka.client.serviceUrl.defaultZone = http://localhost:53000/eureka/
#eureka.instance.preferIpAddress = true
#eureka.instance.instance‐id = ${spring.application.name}:${spring.cloud.client.ip‐address}:${spring.application.instance_id:${server.port}}
management.endpoints.web.exposure.include = refresh,health,info,env
feign.hystrix.enabled = true
feign.compression.request.enabled = true
feign.compression.request.mime‐types[0] = text/xml
feign.compression.request.mime‐types[1] = application/xml
feign.compression.request.mime‐types[2] = application/json
feign.compression.request.min‐request‐size = 2048
feign.compression.response.enabled = true
```



主启动类

```java
package com.itheima.order;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

@SpringBootApplication
@EnableDiscoveryClient
public class OrderServer {
    public static void main(String[] args) {
        SpringApplication.run(OrderServer.class,args);
    }

}
```



**业务类（分类配置类与资源类Controller）**

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1622988155089-1622988155082.png)

ResouceServerConfig:

```java
package com.itheima.order.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.method.configuration.EnableGlobalMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.oauth2.config.annotation.web.configuration.EnableResourceServer;
import org.springframework.security.oauth2.config.annotation.web.configuration.ResourceServerConfigurerAdapter;
import org.springframework.security.oauth2.config.annotation.web.configurers.AuthorizationServerSecurityConfigurer;
import org.springframework.security.oauth2.config.annotation.web.configurers.ResourceServerSecurityConfigurer;
import org.springframework.security.oauth2.provider.token.RemoteTokenServices;
import org.springframework.security.oauth2.provider.token.ResourceServerTokenServices;

@Configuration
@EnableResourceServer
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class ResouceServerConfig extends
        ResourceServerConfigurerAdapter {
    public static final String RESOURCE_ID = "res1";

    @Override
    public void configure(ResourceServerSecurityConfigurer resources) {
        resources.resourceId(RESOURCE_ID)
                .tokenServices(tokenService())
                .stateless(true);
    }

    @Override
    public void configure(HttpSecurity http) throws Exception {
        http
                .authorizeRequests()
                .antMatchers("/**").access("#oauth2.hasScope('all')")
                .and().csrf().disable()
                .sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS);

    }

    //资源服务令牌解析服务
    @Bean
    public ResourceServerTokenServices tokenService() {
        //使用远程服务请求授权服务器校验token,必须指定校验token 的url、client_id,client_secret
        //当访问资源时，会调用远程授权服务器检验token是否正确
        RemoteTokenServices service=new RemoteTokenServices();
        service.setCheckTokenEndpointUrl("http://localhost:53020/uaa/oauth/check_token");
        service.setClientId("c1");
        service.setClientSecret("secret");
        return service;
    }

}
```

**注意：**这里可能存在一个问题，如果不验证权限时，即资源需要p2，但用户没有，但也能访问时。

需要加入一个配置类WebSecurityConfig ：（博主没有该问题，所以没有加，应该是不需要加的，哈哈）

```java  
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.method.configuration.EnableGlobalMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;

/**
 * @author Administrator
 * @version 1.0
 **/
@Configuration
@EnableGlobalMethodSecurity(securedEnabled = true,prePostEnabled = true)
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {


    //安全拦截机制（最重要）
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.csrf().disable()
                .authorizeRequests()
//                .antMatchers("/r/r1").hasAuthority("p2")
//                .antMatchers("/r/r2").hasAuthority("p2")
                .antMatchers("/r/**").authenticated()//所有/r/**的请求必须认证通过
                .anyRequest().permitAll()//除了/r/**，其它的请求可以访问
        ;


    }
}
```

OrderController:

```java
package com.itheima.order.controller;

import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class OrderController {
    @GetMapping(value = "/r1")
    @PreAuthorize("hasAnyAuthority('p1')") //拥有p1权限方可访问此url
    public String r1() {
        return "访问资源1";
    }
    @GetMapping(value = "/r2")
    @PreAuthorize("hasAnyAuthority('p2')") //拥有p2权限方可访问此url
    public String r2() {
        return "访问资源2";
    }
    @GetMapping(value = "/r3")
    @PreAuthorize("hasAnyAuthority('p3')") //拥有p3权限方可访问此url
    public String r3() {
        return "访问资源3";
    }
}
```



### 采用JWT令牌服务

>之前我们采用的是授权服务器进行认证token，这样很消耗资源，所以我们采用“本地式” 检验令牌。为什么可以用本地的呢，本质是之前的那样方式，token是不携带信息的，所以资源服务器无法进行本地检验，现在采用jwt的方式，我们可以将信息比如用户的权限等信息让jwt携带着，这样，我们就可以在资源服器进行本地化的检验了。
>
><a href="https://github.com/18476305640/SpringSecurity/tree/oauthjwt">github</a>
>
>以下步骤：配置授权服务器 ->  配置资源服务器 ->  测试



**配置授权服务器**

修改 TokenConfig :  替换了  tokenStore() 方法

```java
package com.itheima.oauth.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.oauth2.provider.token.TokenStore;
import org.springframework.security.oauth2.provider.token.store.InMemoryTokenStore;
import org.springframework.security.oauth2.provider.token.store.JwtAccessTokenConverter;
import org.springframework.security.oauth2.provider.token.store.JwtTokenStore;

@Configuration
public class TokenConfig {
    // no need
//    //以怎样的方式存储Token
//    @Bean
//    public TokenStore tokenStore() {
//        return new InMemoryTokenStore();//内存
//    }

    //jwt
    private String SIGNING_KEY = "zjazn";
    @Bean
    public TokenStore tokenStore() {
        return new JwtTokenStore(accessTokenConverter());
    }
    @Bean
    public JwtAccessTokenConverter accessTokenConverter() {
        JwtAccessTokenConverter converter = new JwtAccessTokenConverter();
        converter.setSigningKey(SIGNING_KEY); //对称秘钥,资源服务器使用该秘钥来验证
        return converter;
    }

}
```



修改：AuthorizationServer: 

二点：

​		 第一：修改了 configure(ClientDetailsServiceConfigurer clients) 方法

​		 第二：@Autowired    

​					private JwtAccessTokenConverter accessTokenConverter;

```java
package com.itheima.oauth.config;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.oauth2.config.annotation.configurers.ClientDetailsServiceConfigurer;
import org.springframework.security.oauth2.config.annotation.web.configuration.AuthorizationServerConfigurerAdapter;
import org.springframework.security.oauth2.config.annotation.web.configuration.EnableAuthorizationServer;
import org.springframework.security.oauth2.config.annotation.web.configurers.AuthorizationServerEndpointsConfigurer;
import org.springframework.security.oauth2.config.annotation.web.configurers.AuthorizationServerSecurityConfigurer;
import org.springframework.security.oauth2.provider.ClientDetailsService;
import org.springframework.security.oauth2.provider.code.AuthorizationCodeServices;
import org.springframework.security.oauth2.provider.code.InMemoryAuthorizationCodeServices;
import org.springframework.security.oauth2.provider.token.AuthorizationServerTokenServices;
import org.springframework.security.oauth2.provider.token.DefaultTokenServices;
import org.springframework.security.oauth2.provider.token.TokenEnhancerChain;
import org.springframework.security.oauth2.provider.token.TokenStore;
import org.springframework.http.HttpMethod;
import org.springframework.security.oauth2.provider.token.store.JwtAccessTokenConverter;

import java.util.Arrays;


/**
 * @author Administrator
 * @version 1.0
 * 授权服务配置
 **/
@Configuration
@EnableAuthorizationServer
public class AuthorizationServer extends AuthorizationServerConfigurerAdapter {

    //AuthorizationServerTokenServices中使用
    @Autowired
    private TokenStore tokenStore;
    @Autowired
    private ClientDetailsService clientDetailsService;

    //令牌访问端点配置
    @Autowired
    private AuthorizationCodeServices authorizationCodeServices;
    @Autowired
    private AuthenticationManager authenticationManager;

    //2:JWT后加入：
    @Autowired
    private JwtAccessTokenConverter accessTokenConverter;


    //客户端详情服务
    @Override
    public void configure(ClientDetailsServiceConfigurer clients)
            throws Exception {
        //clients.withClientDetails(clientDetailsService);
        clients.inMemory()// 使用in-memory存储
                .withClient("c1")// client_id
                .secret(new BCryptPasswordEncoder().encode("secret"))//客户端密钥
                .resourceIds("res1")//资源列表
                .authorizedGrantTypes("authorization_code", "password","client_credentials","implicit","refresh_token")// 该client允许的授权类型authorization_code,password,refresh_token,implicit,client_credentials
                .scopes("all")// 允许的授权范围
                .autoApprove(false)//false跳转到授权页面
                //加上验证回调地址
                .redirectUris("http://www.baidu.com");

    }


    //1:jwt前
//    @Bean
//    public AuthorizationServerTokenServices tokenService() {
//        DefaultTokenServices service=new DefaultTokenServices();
//        service.setClientDetailsService(clientDetailsService);
//        service.setSupportRefreshToken(true);
//        service.setTokenStore(tokenStore);
//        service.setAccessTokenValiditySeconds(7200); // 令牌默认有效期2小时
//        service.setRefreshTokenValiditySeconds(259200); // 刷新令牌默认有效期3天
//        return service;
//    }

    //1:jwt后
    //令牌管理服务
    @Bean
    public AuthorizationServerTokenServices tokenService() {
        DefaultTokenServices service=new DefaultTokenServices();
        service.setClientDetailsService(clientDetailsService);//客户端详情服务
        service.setSupportRefreshToken(true);//支持刷新令牌
        service.setTokenStore(tokenStore);//令牌存储策略
        //令牌增强
        TokenEnhancerChain tokenEnhancerChain = new TokenEnhancerChain();
        tokenEnhancerChain.setTokenEnhancers(Arrays.asList(accessTokenConverter));
        service.setTokenEnhancer(tokenEnhancerChain);

        service.setAccessTokenValiditySeconds(7200); // 令牌默认有效期2小时
        service.setRefreshTokenValiditySeconds(259200); // 刷新令牌默认有效期3天
        return service;
    }

    //设置授权码模式的授权码如何存取，暂时采用内存方式
    @Bean
    public AuthorizationCodeServices authorizationCodeServices() { //设置授权码模式的授权码如何存取,暂时采用内存方式
        return new InMemoryAuthorizationCodeServices();
    }
    @Override
    public void configure(AuthorizationServerEndpointsConfigurer endpoints) {
        endpoints
                .authenticationManager(authenticationManager)
                .authorizationCodeServices(authorizationCodeServices)
                .tokenServices(tokenService())
                .allowedTokenEndpointRequestMethods(HttpMethod.POST);
    }

    //配置令牌端点(Token Endpoint)的安全约束
    @Override
    public void configure(AuthorizationServerSecurityConfigurer security){
        security
                .tokenKeyAccess("permitAll()")
                .checkTokenAccess("permitAll()")
                .allowFormAuthenticationForClients();
    }

}
```



**资源服务器**

1. 从授权服务器上拷贝  TokenConfig 到资源服务器的config下。
2. 修改 ResouceServerConfig 这个类： 1~3

```java
package com.itheima.order.config;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.method.configuration.EnableGlobalMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.oauth2.config.annotation.web.configuration.EnableResourceServer;
import org.springframework.security.oauth2.config.annotation.web.configuration.ResourceServerConfigurerAdapter;
import org.springframework.security.oauth2.config.annotation.web.configurers.AuthorizationServerSecurityConfigurer;
import org.springframework.security.oauth2.config.annotation.web.configurers.ResourceServerSecurityConfigurer;
import org.springframework.security.oauth2.provider.token.RemoteTokenServices;
import org.springframework.security.oauth2.provider.token.ResourceServerTokenServices;
import org.springframework.security.oauth2.provider.token.TokenStore;

@Configuration
@EnableResourceServer
@EnableGlobalMethodSecurity(prePostEnabled = true)
public class ResouceServerConfig extends
        ResourceServerConfigurerAdapter {
    public static final String RESOURCE_ID = "res1";

    //2、jwt后加入
    @Autowired
    TokenStore tokenStore;



    //3、替换配置
    @Override
    public void configure(ResourceServerSecurityConfigurer resources) {
        resources.resourceId(RESOURCE_ID)
//                .tokenServices(tokenService()) //jwt前
                .tokenStore(tokenStore) //jwt后
                .stateless(true);
    }

    @Override
    public void configure(HttpSecurity http) throws Exception {
        http
                .authorizeRequests()
                .antMatchers("/**").access("#oauth2.hasScope('all')")
                .and().csrf().disable()
                .sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS);

    }

    //1、jwt屏蔽下面这个方法
//    //资源服务令牌解析服务
//    @Bean
//    public ResourceServerTokenServices tokenService() {
//        //使用远程服务请求授权服务器校验token,必须指定校验token 的url、client_id,client_secret
//        //当访问资源时，会调用远程授权服务器检验token是否正确
//        RemoteTokenServices service=new RemoteTokenServices();
//        service.setCheckTokenEndpointUrl("http://localhost:53020/uaa/oauth/check_token");
//        service.setClientId("c1");
//        service.setClientSecret("secret");
//        return service;
//    }



}
```



**测试**

1. 先访问  http://127.0.0.1:53020/uaa/oauth/authorize?client_id=c1&response_type=code&scope=all&redirect_uri=http://www.baidu.com  获取授权码

   

2. 根据授权码请求token

   http://localhost:53020/uaa/oauth/check_token

   ![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1623140316906-1623140316897.png)

3. 授权服务器检验token ,测试

   ![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1623140546010-1623140545991.png)

4. 使用token获取资源 （不会去访问授权服务器）

   http://localhost:53021/order/r3

   Authorization     Bearer  <token>

   

   



![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1623142142128-1623142142084.png)





### 配置让数据库存储客户端与授权码

>之前我们使用的都是内存的方式存储客户端与授权码的信息，现在我们需要改为用数据库的方式，因为之前我们已经配置了数据源，还有OAuto或Springsecurity已经帮我们写好了如何将数据存入数据库，所以我们就需要在我们指定的数据源中创建指定的数据表即可，除此我们还需要进行一些配置，当然只涉及了授权服务器。
>
>以下步骤：建表  -> 对授权服务器进行配置 -> 测试



1. 建表

   在数据源 user_db 数据库创建两张表

   oauth_client_details 表

   ```sql
   DROP TABLE IF EXISTS `oauth_client_details`;
   CREATE TABLE `oauth_client_details`
    (
   `client_id` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL COMMENT '客户端标
   识',
   `resource_ids` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL
   COMMENT '接入资源列表',
   `client_secret` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL
   COMMENT '客户端秘钥',
   `scope` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
   `authorized_grant_types` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT
   NULL,
   `web_server_redirect_uri` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT
   NULL,
   `authorities` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
   `access_token_validity` int(11) NULL DEFAULT NULL,
   `refresh_token_validity` int(11) NULL DEFAULT NULL,
   `additional_information` longtext CHARACTER SET utf8 COLLATE utf8_general_ci NULL,
   `create_time` timestamp(0) NOT NULL DEFAULT CURRENT_TIMESTAMP(0) ON UPDATE
   CURRENT_TIMESTAMP(0),
   `archived` tinyint(4) NULL DEFAULT NULL,
   `trusted` tinyint(4) NULL DEFAULT NULL,
   `autoapprove` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
   PRIMARY KEY (`client_id`) USING BTREE
   ) ENGINE = InnoDB CHARACTER SET = utf8 COLLATE = utf8_general_ci COMMENT = '接入客户端信息'
   ROW_FORMAT = Dynamic;
   
   INSERT INTO `oauth_client_details` VALUES ('c1', 'res1',
   '$2a$10$tu6m93hjbbQhkVqNAzwqge8WECR.RnC4.TFRrKyF8LgFX/OCh8L6e', 'ROLE_ADMIN,ROLE_USER,ROLE_API',
   'client_credentials,password,authorization_code,implicit,refresh_token', 'http://www.baidu.com',
   NULL, 7200, 259200, NULL, DEFAULT , 0, 0, 'false');
   
   ```

   oauth_code 表

   ```sql
   DROP TABLE IF EXISTS `oauth_code`;
   CREATE TABLE `oauth_code`
    (
   `create_time` timestamp(0) NOT NULL DEFAULT CURRENT_TIMESTAMP,
   `code` varchar(255) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL,
   `authentication` blob NULL,
   INDEX `code_index`(`code`) USING BTREE
   ) ENGINE = InnoDB CHARACTER SET = utf8 COLLATE = utf8_general_ci ROW_FORMAT = Compact;
   
   ```

2. **配置授权器**

   配置授权服务器config -> AuthorizationServer

   三个地方

   ​			1）、authorizationCodeServices(DataSource dataSource) 方法被替换

   ​			2）、configure(ClientDetailsServiceConfigurer clients) 方法被修改

   ​	        3）、加入了新的方法 clientDetailsService(DataSource dataSource)

   ​           4）、导入Bean    @Autowired    

   ​										  PasswordEncoder passwordEncoder;

   

   ​		

   ```java
   package org.springframework.security.oauth2.provider.code;
   
   import java.sql.ResultSet;
   import java.sql.SQLException;
   import java.sql.Types;
   
   import javax.sql.DataSource;
   
   import org.springframework.dao.EmptyResultDataAccessException;
   import org.springframework.jdbc.core.JdbcTemplate;
   import org.springframework.jdbc.core.RowMapper;
   import org.springframework.jdbc.core.support.SqlLobValue;
   import org.springframework.security.oauth2.common.util.SerializationUtils;
   import org.springframework.security.oauth2.provider.OAuth2Authentication;
   import org.springframework.util.Assert;
   
   /**
    * Implementation of authorization code services that stores the codes and authentication in a database.
    * 
    * @author Ken Dombeck
    * @author Dave Syer
    */
   public class JdbcAuthorizationCodeServices extends RandomValueAuthorizationCodeServices {
   
   	private static final String DEFAULT_SELECT_STATEMENT = "select code, authentication from oauth_code where code = ?";
   	private static final String DEFAULT_INSERT_STATEMENT = "insert into oauth_code (code, authentication) values (?, ?)";
   	private static final String DEFAULT_DELETE_STATEMENT = "delete from oauth_code where code = ?";
   
   	private String selectAuthenticationSql = DEFAULT_SELECT_STATEMENT;
   	private String insertAuthenticationSql = DEFAULT_INSERT_STATEMENT;
   	private String deleteAuthenticationSql = DEFAULT_DELETE_STATEMENT;
   
   	private final JdbcTemplate jdbcTemplate;
   
   	public JdbcAuthorizationCodeServices(DataSource dataSource) {
   		Assert.notNull(dataSource, "DataSource required");
   		this.jdbcTemplate = new JdbcTemplate(dataSource);
   	}
   
   	@Override
   	protected void store(String code, OAuth2Authentication authentication) {
   		jdbcTemplate.update(insertAuthenticationSql,
   				new Object[] { code, new SqlLobValue(SerializationUtils.serialize(authentication)) }, new int[] {
   						Types.VARCHAR, Types.BLOB });
   	}
   
   	public OAuth2Authentication remove(String code) {
   		OAuth2Authentication authentication;
   
   		try {
   			authentication = jdbcTemplate.queryForObject(selectAuthenticationSql,
   					new RowMapper<OAuth2Authentication>() {
   						public OAuth2Authentication mapRow(ResultSet rs, int rowNum)
   								throws SQLException {
   							return SerializationUtils.deserialize(rs.getBytes("authentication"));
   						}
   					}, code);
   		} catch (EmptyResultDataAccessException e) {
   			return null;
   		}
   
   		if (authentication != null) {
   			jdbcTemplate.update(deleteAuthenticationSql, code);
   		}
   
   		return authentication;
   	}
   
   	public void setSelectAuthenticationSql(String selectAuthenticationSql) {
   		this.selectAuthenticationSql = selectAuthenticationSql;
   	}
   
   	public void setInsertAuthenticationSql(String insertAuthenticationSql) {
   		this.insertAuthenticationSql = insertAuthenticationSql;
   	}
   
   	public void setDeleteAuthenticationSql(String deleteAuthenticationSql) {
   		this.deleteAuthenticationSql = deleteAuthenticationSql;
   	}
   }
   
   ```

3. **测试**

   **1)   获取toekn**

   下面我们使用postman 来测试获取令牌，注意这次使用的是客户端加密码的形式，还有特别要注意，我们使用的客户端密码经BCrypt 编码  ==  存储在数据库client_secret的值。

   ![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1623148755861-1623148755856.png)

   

   具体测试：

   http://127.0.0.1:53020/uaa/oauth/token?client_id=c1&client_secret=secret&grant_type=password&username=root&password=3333

   ![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1623148423091-1623148423071.png)

   就得到了token。

   

   **2) 获取授权码，查看数据库** 

   接着我们测试获取授权码，在浏览器上访问：（注意scope参数是我们存储在数据库上oauth_client_details表上scope字段上的某个值，比如ROLE_ADMIN）

   ![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1623149208660-1623149208654.png)

   http://127.0.0.1:53020/uaa/oauth/authorize?client_id=c1&response_type=code&scope=ROLE_ADMIN&redirect_uri=http://www.baidu.com

   得到 https://www.baidu.com/?code=zx7pxE  授权码：zx7pxE

   查看数据库:  发现 授权码 存储到了数据库。

   ![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1623149359540-1623149359537.png)

   TEST END !





### 加入网关加入注册中心（最终版）

代码：<a href="https://github.com/18476305640/SpringSecurity/tree/ds"> GITHUB</a>

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1623395090601-1623395090596.png)

这是最终的全部模块，实现了：

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1623395412806-1623395412781.png)

测试：

获取令牌测试

POST  http://127.0.0.1:53010/uaa/oauth/token?client_id=c1&client_secret=secret&grant_type=password&username=root&password=3333

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1623395895739-1623395895715.png)



检验令牌

POST  http://localhost:53020/uaa/oauth/check_token

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1623396076308-1623396076300.png)

访问资源

GET http://localhost:53010/order/r1

![](https://cdn.jsdelivr.net/gh/18476305640/typora@master/img/1623396117443-1623396117437.png)