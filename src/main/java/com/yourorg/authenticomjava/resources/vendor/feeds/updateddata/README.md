# vendor.feeds.updateddata

## Module Functions
### Retrieve feeds which DealerVault received updated data since the provided compare date. <a name="list"></a>

This interface informs the vendor of the latest updates to identify feeds that DealerVault received updated data from since the provided comparison date.

**API Endpoint**: `GET /vendor/{programId}/feeds/updated-data`

#### Parameters

| Parameter | Required | Description | Example |
|-----------|:--------:|-------------|--------|
| `compareDate` | ✓ | The date to use as the last comparison date in YYYY-MM-DD format. | `"1970-01-01"` |
| `fileTypeCode` | ✓ | File Type Code | `VendorFeedsUpdatedDataListFileTypeCodeEnum.INV` |
| `programId` | ✓ | Vendor Program ID | `"string"` |

#### Example Snippet

```java
import com.yourorg.authenticomjava.Client;
import com.yourorg.authenticomjava.model.FeedWithUpdatedData;
import com.yourorg.authenticomjava.model.VendorFeedsUpdatedDataListFileTypeCodeEnum;
import com.yourorg.authenticomjava.resources.vendor.feeds.updateddata.params.ListRequest;

Client client = Client
                .builder()
                .withAppId(System.getenv("API_KEY"))
                .withSecretKey(System.getenv("API_KEY"))
                .withUser(System.getenv("API_KEY"))
                .build();
FeedWithUpdatedData res = client.vendor().feeds().updatedData().list(ListRequest
                          .builder()
                          .programId("string")
                          .compareDate("1970-01-01")
                          .fileTypeCode(VendorFeedsUpdatedDataListFileTypeCodeEnum.INV)
                          .build());
```

#### Response

##### Type
[FeedWithUpdatedData](/src/main/java/com/yourorg/authenticomjava/model/FeedWithUpdatedData.java)

##### Example
`FeedWithUpdatedData
.builder()
.build()`
<!-- CUSTOM DOCS START -->

<!-- CUSTOM DOCS END -->

