# Throttling

Throttling keeps the shared server resources fairly distributed between the instances. When the load of an instance stays above its [licensed capacity](./licensed-capacity.md) for a longer time, the system slows the instance down by adding waits to its work. When the load goes down, the instance returns to full speed.

Throttling applies to the Express and Small Business editions. The Enterprise editions are not slowed down.

Throttling never refuses or cancels an operation, and no data is lost. The result is the same, it only arrives later.

> [!NOTE]
> Throttling is not the same as the [rate limits](../web-sites/rate-limits.md) of the web sites. The rate limits restrict the number of requests, and refuse the ones above the limit with `429 - Too Many Requests`. Throttling looks at the overall load of the instance. When the load is too high for a longer time, it slows the whole instance down, but does not refuse any requests.

## How the load is measured

The load of an instance comes from the **operations** that it sends to the server, such as opening a document, saving it, or running a report. It does not matter whether they come from users, jobs, web sites or integrations. The system measures how long the server takes to process the operations, and adds these times together.

- **Each operation is measured separately.** If four users run a report at the same moment, the times of all four reports are added together. This is why the utilization can be higher than 100%.
- **The time on the side of the user does not count.** The time in which the browser or the client application shows the data is not included. The waits added by throttling are not included either.

The total is compared with the capacity over the **last 30 minutes**. The result is the **utilization**. A short peak is usually not a problem, because it is averaged with the rest of the period.

For example, a capacity of 40% corresponds to 12 minutes of work in 30 minutes:

| Work in the last 30 minutes | Utilization |
| --- | --- |
| 6 minutes | 50% |
| 12 minutes | 100% |
| 18 minutes | 150% |

## When throttling starts and stops

While the instance is working, the system checks the utilization for the last 30 minutes **every 5 minutes**:

- If it is **above 120%**, the throttling level goes up by one, to Level 2 at most.
- If it is 120% or less, the level goes down by one, to Level 0 at least.

| Level | What happens |
| --- | --- |
| **Level 0 - None** | The instance works at full speed. |
| **Level 1 - HalfPadding** | A wait is added after each operation. |
| **Level 2 - FullPadding** | A longer wait is added after each operation. At a capacity of 100%, the wait is the same as at Level 1. |
| **Disabled** | Throttling is turned off for this instance. The percentages are not updated. |

*Padding* is the name of the added wait.

In practice, this means the following:

- **There is a tolerance of 20%.** Throttling does not start while the utilization is between 100% and 120%.
- **The slowdown comes gradually.** Level 2 is reached at least 5 minutes after Level 1, and only if the utilization is still above 120%.
- **The slowdown also ends gradually.** The calculation covers the last 30 minutes, so after a period of heavy work the instance returns to full speed step by step.
- **The level can go up and down.** The added waits reduce the load and the level drops. Then the load grows again and the level rises. This is normal for an instance that works close to its capacity.

## How the slowdown works

When an operation finishes, the server waits before it continues. The length of the wait depends on two things:

- **The duration of the operation.** A long operation is followed by a long wait, while the wait after a very short one is hardly noticeable.
- **The capacity of the instance.** The higher the capacity, the shorter the wait.

| Capacity | Wait at Level 1 | Wait at Level 2 |
| --- | --- | --- |
| 25% | 1.37 x the duration | 1.75 x the duration |
| 40% | 1.3 x the duration | 1.6 x the duration |
| 70% | 1.15 x the duration | 1.3 x the duration |
| 100% | 1 x the duration | 1 x the duration |

The purpose of throttling is to bring the load of the instance closer to its capacity, while all of its work continues. This keeps the shared server resources available to all instances, and helps each of them when another one is overloaded.

Throttling is not a hard limit. The instance can continue to use more than its capacity, only at a slower pace. This is why the utilization can stay above 100% even at Level 2.

The waits apply to the **whole instance**: users, jobs, web sites and integrations.

> [!NOTE]
> When an Enterprise instance is licensed for a single core, its level may still rise to show that the load is high, but no wait is added.

## How to read the values

You can see the values in two places:

- **In Instance Manager.** This is the web site for monitoring and managing the instance. Its address is usually `https://<your-erpnet-instance>.my.erp.net/manage`. The values are on the **Home** page, in the tile named **Throttling**. To open Instance Manager, you need the **Server Control** [system permission](../../reference/system-permissions.md).
- **In the web client.** Open **System** > **Monitoring** > **Instance Parameters**. The names of the values start with `DB Throttling/`.

If the values are missing, the load of the instance is not measured, and the instance is not throttled.

| Value | Meaning |
| --- | --- |
| **Current utilization** | The utilization in the last completed 5-second interval. It changes quickly and shows what is happening at the moment. It does not affect the throttling level. |
| **Historic utilization (30 min)** | The utilization in the last 30 minutes, updated every 5 minutes. It determines the throttling level. |
| **Throttling level** | The level that is applied now. The levels are described in [When throttling starts and stops](#when-throttling-starts-and-stops). |

Both percentages show how much of the **licensed capacity** is used, and not how loaded the server is. 100% means that the instance uses exactly its whole capacity. For example, a historic utilization of 150% means that in the last 30 minutes the instance has used one and a half times its capacity.

The **Home** page of Instance Manager also has a tile named **App Server**, which is available in the Enterprise editions. It shows the processor load of the application server. This is a different measure, so do not compare it with the percentages for throttling.

The values are best read together:

| What you see | What it means |
| --- | --- |
| Current is high, Historic is low | A short peak. This is normal. |
| Historic is between 100% and 120%, Level 0 | The instance has reached its capacity, but is still within the tolerance. It is a good time to check what creates the load. |
| Historic is above 120%, Level 1 or 2 | The instance has been overloaded for a longer time, and throttling is applied. |
| Historic is 120% or less, Level 1 | The load is already going down after Level 2. If it stays low, throttling stops at the next check. |

> [!NOTE]
> - The measurement starts from zero when the instance is restarted. During the first 30 minutes the historic utilization is lower than usual, because the period is not yet full.
> - While the instance is idle, the values are not updated, and the last ones remain visible.

## How to see the load over time

The **Throttling** tile shows only the latest values. To see how the load changes during the day, go to the web client and open **System** > **Monitoring** > **Instance Statistics**. The system stores the values there every 30 minutes.

Instance Statistics are available in the Enterprise editions, and in the Premium and Max plans of Express and Small Business.

Set **Statistic Type** to *InstanceParameters* and choose a **Date**. Then look for the following names in the column **Object Name**. They are the same as in **Instance Parameters**.

| Object Name | Value |
| --- | --- |
| `DB Throttling/Current utilization` | A percentage, for example *29%* |
| `DB Throttling/Historic utilization (30 min)` | A percentage, for example *79%* |
| `DB Throttling/Throttling level` | *Level 0 - None*, *Level 1 - HalfPadding*, *Level 2 - FullPadding* or *Disabled* |

The levels are described in [When throttling starts and stops](#when-throttling-starts-and-stops).

To follow the load during the day, use the historic utilization. The current utilization is only a snapshot of the moment in which it was stored.

For example, these are the values of `DB Throttling/Historic utilization (30 min)` for a part of the day. The dates and times are in UTC.

| From Time | Value |
| --- | --- |
| 08:10 | 45% |
| 08:40 | 85% |
| 09:10 | 135% |
| 09:40 | 70% |

The load was highest in the half hour before 09:10. To see what was running, change **Statistic Type** to *ExecStats*. These rows cover periods of up to 4 hours. The operations with the highest value in the column **Total** are the first to check.

### Reading the values through the Domain API

If your plan includes the [Domain API](https://docs.erp.net/dev/domain-api/index.html), an external application can also read the values, for example to send an alert when the load is high.

| Entity | Contains | Key | Value |
| --- | --- | --- | --- |
| [Systems.Monitoring.InstanceParameters](xref:Systems.Monitoring.InstanceParameters) | The latest values | `ParameterName` | `ParameterValue` |
| [Systems.Monitoring.InstanceStatistics](xref:Systems.Monitoring.InstanceStatistics) | The history | `ObjectName` | `Value` |

The keys are the same in both entities:

- `DB Throttling/Current utilization`
- `DB Throttling/Historic utilization (30 min)`
- `DB Throttling/Throttling level`

The values are text, for example `79%`.

To get a value, read the rows and find its key in the result. In **InstanceStatistics**, filter the rows by `StatisticDate` (in UTC) and by `StatisticType` first. In the API, the statistic type *InstanceParameters* is called `Parameter`.

## What to do when the instance is throttled

Start by finding what creates the load. Open [Instance Manager](#how-to-read-the-values) and expand **Monitoring** in the menu. The following pages are useful:

- **Apps** shows how much each application loads the server.
- **Exec Stats** shows the individual operations. The ones with the highest **Total Time Ms** are the first to check. An operation that is fast, but runs thousands of times, can be heavier than a single slow report. The page covers the period since the moment shown above the table, next to **Statistics since**. For earlier periods, use [Instance Statistics](#how-to-see-the-load-over-time).

Then reduce the load, or spread it over time:

- Run heavy reports, imports and recalculations outside of the busiest hours.
- Let the integrations read only the data that has changed, and not everything every time.
- Use filters in the navigators and reports, and show only the columns that are needed. [Calculated attributes](../calculated-attributes/QA/How-to-create-an-optimally-fast-calculated-attribute.md) deserve special attention, because they can make a list much slower.

If the load comes from regular work and cannot be reduced, consider a higher [licensed capacity](./licensed-capacity.md#when-the-capacity-is-not-enough).
