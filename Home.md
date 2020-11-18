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

## Step 2 :: Create AccountController with RESTful API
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

## Step 3 :: Create Account Repository

Entity class = Account
```
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;

@Entity
public class Account {
    @Id
    @GeneratedValue(strategy= GenerationType.AUTO)
    private Integer accountId;
    private String accountName;
    private Integer age;

    public Integer getAccountId() {
        return accountId;
    }

    public void setAccountId(Integer accountId) {
        this.accountId = accountId;
    }

    public String getAccountName() {
        return accountName;
    }

    public void setAccountName(String accountName) {
        this.accountName = accountName;
    }

    public Integer getAge() {
        return age;
    }

    public void setAge(Integer age) {
        this.age = age;
    }
}
```

Create AccountRepository interface with CrudRepository
```
import org.springframework.data.repository.CrudRepository;

public interface AccountRepository
        extends CrudRepository<Account, Integer> {
//    public void findByAccountNameAndAge(String name, int age);
}
```

Use from Controller
```
@Autowired
    private AccountRepository accountRepository;

    @GetMapping("/v1/account/{id}")
    public AccountResponse getById(@PathVariable int id) {
        Optional<Account> account =  accountRepository.findById(id);
        if(account.isPresent()) {
            AccountResponse accountResponse = new AccountResponse();
            accountResponse.setId(account.get().getAccountId());
            accountResponse.setName(account.get().getAccountName());
            accountResponse.setAge(account.get().getAge());
            return accountResponse;
        }
        throw new RuntimeException("Account not found with id="+ id);
    }
```

## Step 4 :: Error handling with RestControllerAdvice
```
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class AccountControllerHandler {
    @ExceptionHandler({RuntimeException.class})
    public ResponseEntity<DemoException> accountNotFound(
        RuntimeException exception
    ) {
        DemoException demoException = new DemoException();
        demoException.setCode(12345);
        demoException.setMessage(exception.getMessage());
        return new ResponseEntity<DemoException>(demoException, HttpStatus.OK);
    }
}

class DemoException {
    private int code;
    private String message;

    public int getCode() {
        return code;
    }

    public void setCode(int code) {
        this.code = code;
    }

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }
}
```
