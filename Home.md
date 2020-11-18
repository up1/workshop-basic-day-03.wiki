# Instruction of workshop

## Step 1 :: # of Bean in Spring Context
```
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ConfigurableApplicationContext;

@SpringBootApplication
public class DemoSpingApplication {

	public static void main(String[] args) {
		//gradlew bootRun
		ConfigurableApplicationContext ctx
				= SpringApplication.run(DemoSpingApplication.class, args);

		for (String bean : ctx.getBeanDefinitionNames()) {
			System.out.println(bean);
		}
		System.out.println(ctx.getBeanDefinitionCount());
	}

}
```

Run in command line
```
$gradlew bootRun
```

## Step 2 :: Create AccountController with RESTFul API
```
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class AccountController {

    @GetMapping("/v1/account/{id}")
    public String getById(@PathVariable int id) {
        return "Get acccount by id=" + id;
    }

}
```
Run in command line
```
$gradlew bootRun
```
