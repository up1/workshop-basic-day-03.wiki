## Step 1 :: Create RestTemplate bean
```
@Bean
public RestTemplate restTemplate() {
   return new RestTemplateBuilder().build();
}
```

## Step 2 :: Create gateway layer to call a External API
* Using [JSONPlaceholder API](https://jsonplaceholder.typicode.com)

Configure URL of External API in file application.properties
```
post.api.url=https://jsonplaceholder.typicode.com
```

Create Gateway Class
```
@Component
public class PostGateway {

    private final RestTemplate restTemplate;
    private final String postApiUrl;

    @Autowired
    public PostGateway(final RestTemplate restTemplate,
                       @Value("${post.api.url}") final String postApiUrl) {
        this.restTemplate = restTemplate;
        this.postApiUrl = postApiUrl;
    }

    public Optional<PostResponse> getPostById(int id) {
        String url = String.format("%s/posts/%d", postApiUrl, id);

        try {
            return Optional.ofNullable(restTemplate.getForObject(url, PostResponse.class));
        } catch (RestClientException e) {
            return Optional.empty();
        }
    }

}
```

Response class of API
```
public class PostResponse {
    private int id;
    private int userId;
    private String title;
    private String body;
...
}
```