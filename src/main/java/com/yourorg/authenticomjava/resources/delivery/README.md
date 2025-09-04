# delivery

## Module Functions
### Retrieves a paged data set. <a name="list"></a>

This interface allows the vendor to retrieve a paged dataset for the specified dealer using the request identifier associated with this delivery.  Paged datasets will contain up to 100 records per page.  

**API Endpoint**: `GET /delivery`

#### Parameters

| Parameter | Required | Description | Example |
|-----------|:--------:|-------------|--------|
| `pageSize` | ✓ | The number of records to retrieve per page. The max is 500. | `123` |
| `requestId` | ✓ | The request ID associated with this delivery. | `"string"` |
| `continuationToken` | ✗ | The continuation token to get the next set of result. | `"string"` |

#### Example Snippet

```java
import com.yourorg.authenticomjava.Client;
import com.yourorg.authenticomjava.model.DeliveryListResponse;
import com.yourorg.authenticomjava.resources.delivery.params.ListRequest;

Client client = Client
                .builder()
                .withAppId(System.getenv("API_KEY"))
                .withSecretKey(System.getenv("API_KEY"))
                .withUser(System.getenv("API_KEY"))
                .build();
DeliveryListResponse res = client.delivery().list(ListRequest
                           .builder()
                           .pageSize(123)
                           .requestId("string")
                           .build());
```

#### Response

##### Type
[DeliveryListResponse](/src/main/java/com/yourorg/authenticomjava/model/DeliveryListResponse.java)

##### Example
`DeliveryListResponse.of(RetrieveDataResult
.builder()
.build())`

### Gets information about a delivery status. <a name="get"></a>

This interface allows the vendor to check the status of a delivery job to determine if it is ready to retrieve. 

**API Endpoint**: `GET /delivery/{requestId}`

#### Parameters

| Parameter | Required | Description | Example |
|-----------|:--------:|-------------|--------|
| `requestId` | ✓ | The request ID associated with this delivery. | `"string"` |

#### Example Snippet

```java
import com.yourorg.authenticomjava.Client;
import com.yourorg.authenticomjava.model.DeliveryDetail;
import com.yourorg.authenticomjava.resources.delivery.params.GetRequest;

Client client = Client
                .builder()
                .withAppId(System.getenv("API_KEY"))
                .withSecretKey(System.getenv("API_KEY"))
                .withUser(System.getenv("API_KEY"))
                .build();
DeliveryDetail res = client.delivery().get(GetRequest
                     .builder()
                     .requestId("string")
                     .build());
```

#### Response

##### Type
[DeliveryDetail](/src/main/java/com/yourorg/authenticomjava/model/DeliveryDetail.java)

##### Example
`DeliveryDetail
.builder()
.build()`

### Initiate a dealer delivery <a name="create"></a>

This interface initiates the dealer delivery feed for a specific dealer, by specifying the file type and option.

The dealer must approve the vendor for this file type.


**API Endpoint**: `POST /delivery`

#### Parameters

| Parameter | Required | Description | Example |
|-----------|:--------:|-------------|--------|
| `fileType` | ✓ | File type to be delivered. Valid file types: INV, OPENRO, PTINV, SL, SOP, SV, SV_APPT. | `CreateDeliveryParamsFileTypeEnum.INV` |
| `options` | ✓ |  | `DeliveryOptions.builder().type(DeliveryOptionsTypeEnum.CATCHUP).build()` |
| `└─ catchupEndDate` | ✗ | Ending date for range of Catchup delivery. Required if type is "Catchup". | `"1970-01-01T00:00:00"` |
| `└─ catchupStartDate` | ✗ | Beginning date for range of Catchup delivery. Required if type is "Catchup". | `"1970-01-01T00:00:00"` |
| `└─ historicalMonths` | ✗ | Months backwards from initial feed activation date to run a Historical delivery for. Leave null for program max. Required if type is "Historical". | `123` |
| `└─ type` | ✓ | Type of delivery to be executed. Valid types: Sample, Daily, Historical, Catchup | `DeliveryOptionsTypeEnum.CATCHUP` |
| `programId` | ✓ | Id associated to vendor program in DealerVault: eg. 'DVV12345'. | `"string"` |
| `rooftopId` | ✓ | Id correlating dealer to vendor in DealerVault: eg. 'DVD12345'. | `"string"` |
| `additionalProperties` | ✗ |  | `new HashMap<String, Object>()` |

#### Example Snippet

```java
import com.yourorg.authenticomjava.Client;
import com.yourorg.authenticomjava.model.CreateDeliveryParamsFileTypeEnum;
import com.yourorg.authenticomjava.model.DeliveryDetail;
import com.yourorg.authenticomjava.model.DeliveryOptions;
import com.yourorg.authenticomjava.model.DeliveryOptionsTypeEnum;
import com.yourorg.authenticomjava.resources.delivery.params.CreateRequest;

Client client = Client
                .builder()
                .withAppId(System.getenv("API_KEY"))
                .withSecretKey(System.getenv("API_KEY"))
                .withUser(System.getenv("API_KEY"))
                .build();
DeliveryDetail res = client.delivery().create(CreateRequest
                     .builder()
                     .fileType(CreateDeliveryParamsFileTypeEnum.INV)
                     .options(DeliveryOptions
                              .builder()
                              .type(DeliveryOptionsTypeEnum.CATCHUP)
                              .build())
                     .programId("string")
                     .rooftopId("string")
                     .build());
```

#### Response

##### Type
[DeliveryDetail](/src/main/java/com/yourorg/authenticomjava/model/DeliveryDetail.java)

##### Example
`DeliveryDetail
.builder()
.build()`
<!-- CUSTOM DOCS START -->

<!-- CUSTOM DOCS END -->

