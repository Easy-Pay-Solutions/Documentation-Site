# ACH Consents

<mark style="color:orange;">post:</mark> [https://easypay5.com/APIcardProcNumber/v1.0.0/Query/ACHConsent](https://easypay5.com/APIcardProcNumber/v1.0.0/Query/ACHConsent)



{% tabs %}
{% tab title="Sample Request" %}
```clike
{
  "Query": "(Z=3590)"
}
```
{% endtab %}

{% tab title="Sample Response" %}
```clike
{
    "ACHConsent_QueryResult": {
        "Consents": [
            {
                "AcctHolderFirstName": "Sally",
                "AcctHolderID": 2818,
                "AcctHolderLastName": "APIACH",
                "AcctNo": "0277",
                "CardNumType": null,
                "CreatedOn": "/Date(1797447032713-0500)/",
                "CustID": 15949,
                "CustomerRefID": "12456AA",
                "EndDate": "/Date(1828501200000-0500)/",
                "ID": 2390,
                "IsEnabled": true,
                "LimitLifeTime": 100000.0000,
                "LimitPerCharge": 10000.0000,
                "MerchID": 1,
                "NumDays": 360,
                "ProcessOneTime": false,
                "RPGUID": "3d3424a6-c5f3-4c28",
                "ServiceDescrip": "",
                "StartDate": "/Date(1797397200000-0500)/"
            }
        ],
        "ErrCode": 0,
        "ErrMsg": null,
        "FunctionOk": true,
        "NumRecords": 1,
        "RespMsg": "Successfully Returned Consent Records : 1"
    }
}
```
{% endtab %}

{% tab title="Header Parameters" %}
**SessKey** string <mark style="color:orange;">required</mark>

A unique session key used for authentication in API calls. This key is generated upon successful authentication and must be included in all subsequent requests.

Example: `A1842D663E9A4A72XXXXXXXX303541303234373138`

***

**Content-Type** string <mark style="color:orange;">required</mark>

Example: `application/json`

***

**Accept** string <mark style="color:orange;">required</mark>

Example: `application/json`
{% endtab %}
{% endtabs %}
