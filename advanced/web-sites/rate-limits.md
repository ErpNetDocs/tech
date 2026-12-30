# Rate limits

The rate limits in @@erpnet are a set of limits, related to the requests **per each session** that can be made within a specified period. Rate limiting is used to prevent overloading and ensure fair usage for all users (i.e. sessions).

Exceeding any type of limit will result in an HTTP response `429 - Too Many Requests`.

The ID site applies separate limits to [password sign-in](../security/authentication/index.md#sign-in-rate-limits) and [account registration](../security/authentication/index.md#registration-rate-limits). The website settings below do not change these limits.

## Types

"@@erpnet introduces several types of rate limits, each targeting a specific use case. These rate limits are summarized in the following table and described in more detail below.

| Rate limit | Config key | Default value |
| ----------- | ----------- | ----------- |
| Requests per minute per session | `SessionRpm` | 600 |
| Concurrent requests per session | `SessionConcurrentRequests` | 1 |
| Concurrent transactions per session | `SessionConcurrentTransactions` | 10 from **27.1.1.96**; 1 before that version |
| Global concurrent requests | `GlobalConcurrentRequests` | 2 |

> [!NOTE]
> 
> Please note that the support for these rate limits may vary across different websites, so you should refer to the documentation of the specific site you are interested in for more information.
> 

### SessionRpm

A session requests per minute (RPM) rate limit restricts the number of API requests that can be made within a single session, measured over a one-minute period.

The default session RPM rate limit is set to 600, allowing up to 600 requests per minute. Exceeding this limit will result in an HTTP response of 429 - Too Many Requests.

### SessionConcurrentRequests

`SessionConcurrentRequests` sets how many HTTP requests each Domain API session can process at once. The default is **1**.

Starting with ERP.net **27.1.2.49**, each session has its own queue for **5 additional requests**. When the session reaches its running limit, new requests wait in the order they arrive. Once the queue is full, the next request receives **HTTP 429 (Too Many Requests)**. Earlier 27.1 builds returned HTTP 429 as soon as the running limit was reached.

With the default settings, 1 request runs, 5 wait, and the 7th receives HTTP 429. Setting `SessionConcurrentRequests` to 2 lets 2 requests run while 5 wait, so the 8th receives HTTP 429. The queue size is fixed.

### SessionConcurrentTransactions

`SessionConcurrentTransactions` limits the number of Domain API transactions a session can keep open between `BeginTransaction` and `EndTransaction` calls.

Starting with ERP.net version **27.1.1.96**, the default is **10 open transactions per session**. Earlier versions default to **1**. The limit is configurable in both version ranges: an explicit `RateLimits.SessionConcurrentTransactions` value in the website settings overrides the default and continues to apply after an upgrade.

When the limit is reached, another `BeginTransaction` call returns **429 (Too Many Requests)** with the message "Maximum allowed transactions for this session have been reached." Close an existing transaction with `EndTransaction` before retrying. Open transactions count toward the limit even between HTTP requests; `SessionConcurrentRequests` independently controls the number of simultaneous HTTP requests.

See [Domain API transactions](https://docs.erp.net/dev/domain-api/data-manipulation/transactions.html#concurrent-open-transactions) for transaction management and the versioned defaults.

### GlobalConcurrentRequests

`GlobalConcurrentRequests` is a rate limit that restricts the total number of concurrent API requests across all sessions. The default limit is set to 2, but it can be configured to allow up to the lesser of the number of processor cores or 4 concurrent requests.

If the concurrency limit is reached, an internal queue with a size of 5 is used to hold additional requests. If the queue is full, all further requests will immediately return a 429 - Too Many Requests response.

## Configuring rate limits

The limits above are the default ones. You may specify others in the related web site definition.

![Web-site-settings](./pictures/website-settings.png)


The rate limits settings are expressed by a JSON object in a specific format. Here's what it looks like as part of a complete web site configuration:

```JSON
{
  "RateLimits": {
    "SessionRpm": 600,
    "SessionConcurrentRequests": 1,
    "SessionConcurrentTransactions": 10
  }
}
```

This example lets each session process 1 request at a time and keep 10 transactions open, including on versions before 27.1.1.96. Use positive integers for both settings. Omit either setting to use the default for the installed ERP.net version.

> [!NOTE]
> 
> To apply the changes, a restart of the website is required.
>
> This task can be performed by your @@erpnet instance administrator or by accessing the website Instance Manager and navigate to the 'Web Sites' section.
> 
> Тypically, Instance Manager is located at the following address: `https://<your-erpnet-instance>.my.erp.net/manage`
> ![Web-site-restart](./pictures/instance-manager-restart-website.png)
