# token

## Module Functions
### Acquires a JWT token for authentication.
Token will be valid for 30 minutes. <a name="list"></a>

Token will be valid for 30 minutes.

**API Endpoint**: `GET /token`

#### Example Snippet

```java
import com.yourorg.authenticomjava.Client;
import com.yourorg.authenticomjava.model.JwtToken;

Client client = Client
                .builder()
                .withAppId(System.getenv("API_KEY"))
                .withSecretKey(System.getenv("API_KEY"))
                .withUser(System.getenv("API_KEY"))
                .build();
JwtToken res = client.token().list();
```

#### Response

##### Type
[JwtToken](/src/main/java/com/yourorg/authenticomjava/model/JwtToken.java)

##### Example
`JwtToken
.builder()
.build()`
<!-- CUSTOM DOCS START -->

<!-- CUSTOM DOCS END -->

