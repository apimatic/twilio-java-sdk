
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](../doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| basicAuthCredentials | [`BasicAuthCredentials`](auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |

The API client can be initialized as follows:

```java
import com.twilio.accounts.TwilioAccountsClient;
import com.twilio.accounts.authentication.BasicAuthModel;
import com.twilio.accounts.exceptions.ApiException;
import com.twilio.accounts.http.response.ApiResponse;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        TwilioAccountsClient client = new TwilioAccountsClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .basicAuthCredentials(new BasicAuthModel.Builder(
                    "BasicAuthUserName",
                    "BasicAuthPassword"
                )
                .build())
            .build();

    }
}
```

## Twilio - AccountsClient Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Apis

| Name | Description | Return Type |
|  --- | --- | --- |
| `getAccountsV1AuthTokenPromotionApi()` | Provides access to AccountsV1AuthTokenPromotion controller. | `AccountsV1AuthTokenPromotionApi` |
| `getAccountsV1AwsApi()` | Provides access to AccountsV1Aws controller. | `AccountsV1AwsApi` |
| `getAccountsV1BulkConsentsApi()` | Provides access to AccountsV1BulkConsents controller. | `AccountsV1BulkConsentsApi` |
| `getAccountsV1BulkContactsApi()` | Provides access to AccountsV1BulkContacts controller. | `AccountsV1BulkContactsApi` |
| `getAccountsV1MessagingGeopermissionsApi()` | Provides access to AccountsV1MessagingGeopermissions controller. | `AccountsV1MessagingGeopermissionsApi` |
| `getAccountsV1PublicKeyApi()` | Provides access to AccountsV1PublicKey controller. | `AccountsV1PublicKeyApi` |
| `getAccountsV1SafelistApi()` | Provides access to AccountsV1Safelist controller. | `AccountsV1SafelistApi` |
| `getAccountsV1SecondaryAuthTokenApi()` | Provides access to AccountsV1SecondaryAuthToken controller. | `AccountsV1SecondaryAuthTokenApi` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getLoggingConfig()` | Logging Configuration instance. | [`ReadonlyLoggingConfiguration`](../doc/api-logging-configuration.md) |
| `getBasicAuthCredentials()` | The credentials to use with BasicAuth. | [`BasicAuthCredentials`](auth/basic-authentication.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

