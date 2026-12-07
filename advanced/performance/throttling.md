# Throttling

Throttling slows down an instance that has used more than its [license capacity](./license-capacity.md) for a longer time. The system does this by adding a wait after each database operation.

Throttling never refuses or cancels an operation, and no data is lost. The result is the same, it only arrives later.

> [!NOTE]
> Throttling is not the same as the [rate limits](../web-sites/rate-limits.md) of the web sites. The rate limits count requests, and refuse the ones above the limit with `429 - Too Many Requests`. Throttling measures database work, applies to the whole instance, and only slows it down.

## How the load is measured

The license capacity is a general measure of the server resources. To estimate how much of it is used, throttling looks at the database work of the instance.

The application server measures how long the database operations take, for example when a document is opened or saved, or when a report is run. It then adds these times together.

- **Simultaneous operations are added up.** If four users each run a report that takes 5 seconds, this is 20 seconds of database work, even if all four reports run at the same moment. This is why the utilization can be higher than 100%.
- **Waiting inside the database also counts.** If an operation has to wait for another one, for example because a record is locked, the waiting is part of its time.
- **Time outside the database does not count.** This includes the time in which the browser or the client application shows the data, and the waits added by throttling itself.

The total is compared with the capacity over the **last 30 minutes**. A short peak is therefore not a problem, as long as the instance is not heavily loaded during the rest of the period.

For example, with a capacity of 40%, the utilization reaches 100% at 12 minutes of database work in 30 minutes:

| Database work in the last 30 minutes | Utilization |
| --- | --- |
| 6 minutes | 50% |
| 12 minutes | 100% |
| 18 minutes | 150% |

## When throttling starts and stops

While the instance is working, the system checks the load of the last 30 minutes **every 5 minutes**:

- If the utilization is **above 120%**, the throttling level goes up by one.
- If it is 120% or less, the level goes down by one, until it reaches Level 0.

| Level | What happens |
| --- | --- |
| **Level 0 - None** | The instance works at full speed. |
| **Level 1 - HalfPadding** | A wait is added after each database operation. |
| **Level 2 - FullPadding** | A longer wait is added after each database operation. |
| **Disabled** | Throttling is turned off for this instance. The percentages are not updated. |

*Padding* is the name of the added wait.

This has several practical consequences:

- **There is a tolerance of 20%.** An instance that stays between 100% and 120% is not slowed down.
- **The slowdown comes gradually.** Level 2 is reached at least 5 minutes after Level 1, and only if the load is still too high.
- **The slowdown does not stop together with the heavy operation.** The time of a heavy report stays in the calculation for 30 minutes. Work can still be slower for a while after the report has finished.
- **The level can go up and down.** The added waits reduce the load, the level drops, the load grows again, and the level rises. This is normal for an instance that works around its limit.

## How the slowdown works

When a database operation finishes, the server waits before it continues. The wait depends on two things:

- **The duration of the operation.** A long operation is followed by a long wait, while the wait after a very short one is hardly noticeable.
- **The capacity of the instance.** The lower the capacity, the longer the wait.

| Capacity | Wait at Level 1 | Wait at Level 2 |
| --- | --- | --- |
| 25% | 1.37 x the duration | 1.75 x the duration |
| 40% | 1.3 x the duration | 1.6 x the duration |
| 70% | 1.15 x the duration | 1.3 x the duration |
| 100% | No wait | No wait |

For example, a report needs 2 seconds of database work, in an instance with a capacity of 40%:

| Level | Database work | Added wait | Total |
| --- | --- | --- | --- |
| Level 0 | 2 s | - | 2 s |
| Level 1 | 2 s | 2.6 s | 4.6 s |
| Level 2 | 2 s | 3.2 s | 5.2 s |

During the wait, the instance uses fewer server resources, and they are free for the other instances. This is the purpose of throttling: the overloaded instance continues to work, but at a pace closer to its capacity.

The wait applies to **everyone in the instance**: users, jobs, web sites and integrations. It does not matter who created the load.

> [!NOTE]
> An instance with a capacity of 100% is not slowed down. Its level may still rise to show that the load is high, but no wait is added.

## How to read the values

The values are shown in the **Throttling** tile on the home page of **Instance Manager**. The same values are available in the **Instance Parameters** system monitoring view, where their names start with `DB Throttling/`.

If the values are missing, the load of the instance is not measured, and the instance is not throttled.

| Value | Meaning |
| --- | --- |
| **Current utilization** | The load in the last completed 5-second interval. It changes quickly and shows what is happening at the moment. It does not affect the throttling level. |
| **Historic utilization (30 min)** | The load in the last 30 minutes, updated every 5 minutes. The throttling level is determined by this value. |
| **Throttling level** | The level that is applied now. |

Both percentages show the part of the **license capacity** that is used, and not the load of the server. 100% means that the instance uses exactly as much as its license allows. For example, a historic utilization of 150% means that in the last 30 minutes the instance has used one and a half times its capacity.

The values are best read together:

| What you see | What it means |
| --- | --- |
| Current is high, Historic is low | A short peak. This is normal and has no consequences. |
| Historic is between 100% and 120%, Level 0 | The instance has reached its capacity, but is still within the tolerance. It is a good time to check what creates the load. |
| Historic is above 120%, Level 1 or 2 | The instance has been overloaded for a longer time and is slowed down. |
| Historic is 120% or less, Level 1 | The load is already going down after Level 2. If it stays low, the slowdown stops at the next check. |

> [!NOTE]
> - The measurement starts from zero when the instance is restarted. During the first 30 minutes the historic utilization is lower than usual, because the period is not yet full.
> - If there is no database work, the values are not updated, and the last ones remain visible.

## What to do when the instance is throttled

Start by finding what creates the load. The following pages are in the **Monitoring** section of Instance Manager:

- **Apps** shows how much each application loads the server.
- **Exec Stats** shows the individual operations. The ones with the highest **Total Time Ms** are the first to check. An operation that is fast, but runs thousands of times, can be heavier than a single slow report.
- **Wait Stats** shows how much the instance has been slowed down. The row **DB Throttling - Padding** contains the total added wait in the column **Total Hold Lock Time Ms**, accumulated since the moment in **Statistics Since**.

Then reduce the load, or spread it over time:

- Run heavy reports, imports and recalculations outside of the busiest hours.
- Let the integrations read only the data that has changed, and not everything every time.
- Use filters in the navigators and reports, and show only the columns that are needed. [Calculated attributes](../calculated-attributes/QA/How-to-create-an-optimally-fast-calculated-attribute.md) deserve special attention, because they can make a list much slower.

If the load comes from normal work and cannot be reduced, the instance needs a higher [license capacity](./license-capacity.md#when-the-capacity-is-not-enough).
