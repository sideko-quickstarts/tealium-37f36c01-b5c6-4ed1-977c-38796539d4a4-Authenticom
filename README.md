# Authenticom DealerVault Delivery API - Java

# Overview

The Authenticom DealerVault Delivery API is a REST service that provides dealer data feeds as well as information about those feeds. With this API, a subscriber can learn which dealerships' data has been updated in DealerVault, initiate a data feed, check the status of that feed, and finally retrieve the paged dataset.

Data Types include:

- Sales (SL)
- Inventory (INV)
- Open Repair Orders (OPENRO)
- Service Appointments (SV_APPT)
- Parts Inventory (PTINV)
- Service (SV)
- Special Order Parts (SOP)


<blockquote style="background-color: #EEF2FA; padding: 10px;">
Note: The subscriber must have an active Authenticom contract and be set up in DealerVault for the specified data type to access the data in Production.
</blockquote>

Certification consists of Phase 1 test cases, available in the Testing Toolkit of Certify.  Once you've completed the test phase, please reach out to your Authenticom Sales Executive to finalize the API onboarding process.


# Usage


| Use Case | Name     | Method/Endpoint | Description |
|----------|----------|-----------------|-------------|
|GDV-01|Retrieve Data Feed Information|GET /vendor/{programId}/feeds/updated-data|This request will return all dealer codes available for the vendor with a date of the last time their data was updated, allowing the subscriber to determine which dealerships have new data available to request.|
|PDV-01|Initiate Delivery Job| POST /delivery|This request will initiate the delivery job for the specified datatype and dealer.|
|GDV-02|Retrieve Delivery Job Status|GET /delivery/{requestId}|This request will return the status of a delivery job to determine if it's ready pull.|
|GDV-03|Retrieve Paged Dataset|GET /delivery |This request will return the paged dataset.|



# Communication
The DeliveryVault Delivery API uses JSON Web Token (JWT) Authentication.  The DSP will need to retrieve a token and pass it back within each subsequent method.  The JWT is valid for 30 minutes. 

## Authorization Request Requirements
|  <span style="color:#ababab">HTTP Header</span>  |  <span style="color:#ababab">Description</span>  |
|:--|:---|
|Ocp-Apim-Subscription-Key   |(Required) The subscription key associated with the user. You can retrieve this in the Authenticom Developers API portal in Production. Use any set of characters for testing purposes.   |
|X-User   |(Required) The email address registered with the API in the Authenticom Developers API portal in Production. Use any email address for testing purposes.  |
<blockquote style="background-color: #EEF2FA; padding: 10px;">
Note: The Mock Services will validate the presence of Ocp-Apim-Subscription-Key and X-User but will not validate the value.</blockquote>

## Authorization Request URLs
|  <span style="color:#ababab">Environment</span>  |  <span style="color:#ababab">URL</span>  |
|:--|:---|
|Developer MI Mock Service    | https://exchange-staging.motiveintegrator.com/mockservice/acom/token  |
|Authenticom Production Environment   | https://authenticom.azure-api.net/dv-delivery/v1/token    |    |

<blockquote style="background-color: #EEF2FA; padding: 10px;">
Note: The Mock Services will return a generic JWT for testing purposes and only be evaluating the presence of the token in the other requests.
</blockquote>

# Development Testing
Please refer to the [Testing Toolkit](https://motiveretail.atlassian.net/servicedesk/customer/portal/4/article/2183036948) how-to for detailed information on using Motive Retail's Mock Services for Development Testing.  Note that the DealerVault Delivery API does not require have Phase 2 Certification Testing, so that section is not relavent to this project.

<table>
	<thead>
		<tr>
			<td colspan="3">
			<h4>Basic Testing</h4>
			</td>
		</tr>
		<tr>
			<td>
			<h4>Method</h4>
			</td>
			<td>
			<h4>Trigger Code</h4>
			</td>
			<td>
			<h4>Expected Response</h4>
			</td>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td rowspan="2">GET /vendor/{programId}/feeds/updated-data</td>
			<td>BM01</td>
			<td>Success: 200 - Latest updated data</td>
		<tr>
			<td>BM02</td>
			<td>Error: 500 - Internal Server Error</td>
		</tr>
		</tr>
		<tr>
			<td rowspan="7">POST /delivery</td>
			<td>BM01</td>
			<td>Success: 200</td>
		</tr>
		<tr>
			<td>BM02</td>
			<td>Error: 401 - Unauthorized - Authentication Failed</td>
		</tr>
		<tr>
			<td>BM03</td>
			<td>Error: 401 - Access Denied - Subscription Key Missing or Invalid </td>
		</tr>
		<tr>
			<td>BM04</td>
			<td>Error: 400 - Bad Request - Invalid Program</td>
		</tr>
		<tr>
			<td>BM05</td>
			<td>Error: 400 - Bad Request - Invalid File Type</td>
		</tr>
				<tr>
			<td>BM06</td>
			<td>Error: 400 - Bad Request - Invalid Request Body Type</td>
		</tr>
						<tr>
			<td>BM07</td>
			<td>Error: 500 - Internal Server Error</td>
		</tr>
        		<tr>
			<td rowspan="7">GET /delivery/{requestId}</td>
			<td>BM01</td>
			<td>Success: 200 - Delivery Status: Queued</td>
		</tr>
		<tr>
			<td>BM02</td>
			<td>Success: 200 - Delivery Status: In Progress</td>
		</tr>
		<tr>
			<td>BM03</td>
			<td>Success: 200 - Delivery Status: Ready</td>
		</tr>
		<tr>
			<td>BM04</td>
			<td>Success: 200 - Delivery Status: Error</td>
		</tr>
		<tr>
			<td>BM05</td>
			<td>Error: 400- Bad Request: Delivery status Purge</td>
		</tr>
								<tr>
			<td>BM06</td>
			<td>Error: 400 - Bad Request - Invalid Request Id</td>
		</tr>
						<tr>
			<td>BM07</td>
			<td>Error: 500 - Internal Server Error</td>
		</tr>
        <tr>
			<td rowspan="7">GET /delivery</td>
			<td>BM01</td>
			<td>Success: 200 </td>
		</tr>
		<tr>
			<td>BM02</td>
			<td>Error: 400- Bad Request: Invalid Request Id</td>
		</tr>
		<tr>
			<td>BM03</td>
			<td>Error: 404- Resource Not Found: Page Size Missing</td>
		</tr>
		<tr>
			<td>BM04</td>
			<td>Error: 500 - Internal Server Error</td>
		</tr>
		<tr>
			<td>BM05</td>
			<td>Error: 400- Bad Request: Delivery Not Ready</td>
		</tr>
				<tr>
			<td>BM06</td>
			<td>Error: 422- Unprocessable Content: Delivery Error</td>
		</tr>
								<tr>
			<td>BM07</td>
			<td>Error: 400 - Bad Request - Invalid Page Size</td>
		</tr>
	</tbody>
</table>

# Error Handling 

The DealerVault Delivery API will respond with Technical and Security Faults as well as Business Errors by returning an HTTP fault code when applicable. An error message with details related to the error will be returned whenever possible.

|Resource | HTTP Status Code / Name |  Description / Example       |   Resolution     |
|----------|----------|---------|---------|
|Any| <span style="color:#ff73c3">400</span><br/>Bad Request   | A request ID is required, delivery is not ready to be retrieved, or page size exceeds the max.<br/><span style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">{<br />"httpStatusCode": 400,<br />			<span style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">&nbsp;&nbsp; &nbsp;"errorCode": "INVALID_PROGRAM",<br />&nbsp;&nbsp; &nbsp;<span lang="DE" style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">"message": "Vendor program DVV0169 does not exist."<br /><span lang="DE" style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">}</span></span></span>  | Other Error Codes: "INVALID_PROGRAM", "INVALID_FILE_TYPE", "REQUEST_DATA_INVALID", "INVALID_REQUEST_ID", "INVALID_PAGE_SIZE", "DELIVERY_NOT_READY" .  Review the request and correct the missing/invalid data if applicable.  For the Delivery Not Ready, use the GET /delivery/{requestId} API to check the status and resubmit the GET /delivery request when the status is "Ready."|
|Any| <span style="color:#ff73c3">401</span><br/>Access Denied   | <span style="font-size:11pt"><span style="line-height:107%"><span style="font-family:Calibri,sans-serif"><span style="font-size:10.5pt"><span style="line-height:107%">Error from Authorization<br /><span style="color:green">{<br />			<span style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">&nbsp;&nbsp; &nbsp;"statusCode": 401,<br />			<span style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">"message": "Access denied due to missing subscription key. Make sure to include subscription key when making requests to an API."<br /><span lang="DE" style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">}</span></span></span>  | Include the valid subscription key in the 'Ocp-Apim-Subscription-Key' in the request Header.<br/>  |
|Any| <span style="color:#ff73c3">401</span><br/>Unauthorized   | <span style="font-size:11pt"><span style="line-height:107%"><span style="font-family:Calibri,sans-serif"><span style="font-size:10.5pt"><span style="line-height:107%">Error from Authorization<br /><span style="color:green">{<br />			<span style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">&nbsp;&nbsp; &nbsp;"httpStatusCode": 401,<br />			<span style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">&nbsp;&nbsp; &nbsp;"errorCode": "UNAUTHORIZED",<br />&nbsp;&nbsp; &nbsp;<span lang="DE" style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">"message": "You are unauthorized"<br /><span lang="DE" style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">}</span></span></span>  | Confirm valid authentication is configured and retry. Note that Tokens expire.<br/>  |
|GET /delivery| <span style="color:#ff73c3">404</span><br/>Resource Not Found   | The specified resource was not found.<br />			<span style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">{<br />&nbsp;&nbsp; &nbsp;"statusCode": 404,<br />			<span style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">"message": "Resource not found"</span></span></span></span></span><span lang="DE" style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green"><br/>}</span></span></span>  </span></span></span></span></span></span>  | The requested delivery has likely expired. |
|GET /delivery| <span style="color:#ff73c3">422</span><br/>Unprocessable Content  | Error with the delivery.<span style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green"><br/>{<br />&nbsp;&nbsp; &nbsp;"statusCode": 422,<br />			<span style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">"message": "An error occurred with the delivery request"<br /><span lang="DE" style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">}</span></span></span><span lang="DE" style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:#272833"></span></span></span></span></span> </span></span></span></span></span>  | The requested delivery has encountered an error. Please try again. Escalate to Authenticom Support if the error continues |
|Any| <span style="color:#ff73c3">500</span><br/>Internal Error   | Internal server error.<br/><span style="font-size:9.0pt"><span style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">{<br />&nbsp;&nbsp; &nbsp;"httpStatusCode": 500,<br />			<span style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">&nbsp;&nbsp; &nbsp;"errorCode": "INTERNAL_SERVER_ERROR",<br />&nbsp;&nbsp; &nbsp;<span lang="DE" style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">"message": "An internal server error occurred."<br /><span lang="DE" style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:green">}</span></span></span><span lang="DE" style="font-size:9.0pt"><span style="font-family:Consolas"><span style="color:#272833"></span></span></span></span></span>  | Confirm parameters are correct. Retry. Escalate to Authenticom Support if the error continues |




# Reference Information
| Resource | Description/Link     |
|----------|----------|
|[DealerVaultDeliveryAPI_v1.yaml](/documents/306649/0/DealerVaultDeliveryAPI_v1.yaml)|Open Application Specification (OAS) document.|

# Version Log
| Version | Date     |Description
|----------|----------|----------|
|v1.0|01-September-2024| Initial publication of Authenticom DealerVault Deliver API speciciations
|v1.1|14-November-2024| Updated the order of interfaces
|v1.2|12-May-2025| Updated compareDate format


## Getting Started


#### Example Client Initialization

```java
import com.yourorg.authenticomjava.Client;

Client client = Client
                .builder()
                .withAppId(System.getenv("API_KEY"))
                .withSecretKey(System.getenv("API_KEY"))
                .withUser(System.getenv("API_KEY"))
                .build();
```


## Module Documentation and Snippets


### [delivery](src/main/java/com/yourorg/authenticomjava/resources/delivery/README.md)

* [create](src/main/java/com/yourorg/authenticomjava/resources/delivery/README.md#create) - Initiate a dealer delivery
* [get](src/main/java/com/yourorg/authenticomjava/resources/delivery/README.md#get) - Gets information about a delivery status.
* [list](src/main/java/com/yourorg/authenticomjava/resources/delivery/README.md#list) - Retrieves a paged data set.

### [token](src/main/java/com/yourorg/authenticomjava/resources/token/README.md)

* [list](src/main/java/com/yourorg/authenticomjava/resources/token/README.md#list) - Acquires a JWT token for authentication.
Token will be valid for 30 minutes.

### [vendor.feeds.updatedData](src/main/java/com/yourorg/authenticomjava/resources/vendor/feeds/updateddata/README.md)

* [list](src/main/java/com/yourorg/authenticomjava/resources/vendor/feeds/updateddata/README.md#list) - Retrieve feeds which DealerVault received updated data since the provided compare date.
<!-- MODULE DOCS END -->
