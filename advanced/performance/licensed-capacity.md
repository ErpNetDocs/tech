# Licensed capacity

Every @@erpnet instance has a **licensed capacity**, which determines the amount of server resources the instance is entitled to use under its license.

Licensed capacity is a unified measure of server capacity that accounts for the various resources consumed by the instance.

Capacity is expressed in **cores**, including fractions and multiples of a core. For licensing purposes, a core is a standardized unit of server capacity rather than a specific physical or logical processor core. A capacity of **100%** represents one full core.

Licensed capacity is not a hard limit on resource usage, application functionality, or data volume. An instance can temporarily exceed its licensed capacity. However, sustained excessive load may result in reduced processing speed, as described in [Throttling](./throttling.md).

## Why capacity depends on the license

Instances of the Express and Small Business editions share server resources with other instances. Licensed capacity ensures fair resource sharing and reduces the impact that resource-intensive operations in one instance may have on others.

The number of licensed sessions reflects the expected scale of operation of an instance. An instance with more licensed sessions is expected to handle a larger workload and is therefore entitled to greater capacity.

## How licensed capacity is calculated

For the Express and Small Business editions, licensed capacity consists of two components:

- **Base capacity** – A fixed amount of capacity, independent of the number of licensed sessions. It accounts for system activities such as scheduled jobs, email processing, and other background operations that do not consume licensed sessions.

- **Session-based capacity** – Additional capacity provided by each licensed session, up to the maximum capacity of the edition.

| Edition | Base capacity | Additional capacity per licensed session | Sessions required for 100% |
| - | - | - | - |
| Express | 5% | Approx. 1.6% | 60 |
| Small Business | 10% | 3% | 30 |

Both editions have a maximum licensed capacity of 100%, equivalent to one full core.

For example, a Small Business instance with 10 licensed sessions has a licensed capacity of 10% + 10 × 3% = **40%**.

The following table illustrates the licensed capacity for different numbers of licensed sessions:

| Licensed sessions | Express | Small Business |
| - | - | - |
| 5 | 13% | 25% |
| 10 | 21% | 40% |
| 20 | 37% | 70% |
| 30 | 52% | 100% |
| 60 | 100% | 100% |

Once the maximum capacity is reached, additional licensed sessions allow more concurrent sessions but do not increase the licensed capacity. The same [throttling](./throttling.md) rules continue to apply.

## How capacity is shared

The following principles apply to licensed capacity:

- **Licensed sessions determine capacity, not active sessions.** The licensed capacity remains the same regardless of how many sessions are active at any given time.

- **Capacity is shared across the entire instance.** All activities, including user operations, background jobs, websites, and integrations, consume the same capacity. There are no individual capacity allocations per user or session.

- **Base capacity is not reserved.** Although it accounts for background operations, it is available to all activities within the instance.

- **License reservations do not affect capacity.** [Reserving licenses](../security/sessions-and-licenses.md#reserved-licenses) for specific user accounts does not change the licensed capacity or how it is shared.

- **Capacity is calculated at instance startup.** Changes to the license, such as an increase in the number of licensed sessions, take effect the next time the instance starts.

## Enterprise editions

Enterprise editions are licensed by cores rather than by sessions and are not subject to throttling.

For Enterprise instances licensed for a single core, the system continues to measure the actual load relative to the capacity of one core. This information can be used to assess whether the licensed capacity is sufficient for the workload.

For information about interpreting these measurements, see [How to read the values](./throttling.md#how-to-read-the-values).

For instances licensed for multiple cores, this load measurement mechanism is not used.

## When licensed capacity is insufficient

Before increasing the licensed capacity, identify the source of the load. A single resource-intensive report, background job, or integration may account for a significant portion of the workload. Optimizing such operations may reduce the need for additional capacity.

For more information, see [What to do when the instance is throttled](./throttling.md#what-to-do-when-the-instance-is-throttled).

If the load results from normal business operations, licensed capacity can be increased in one of the following ways:

- **Increase the number of licensed sessions.** For the Express and Small Business editions, additional licensed sessions increase the licensed capacity up to 100%. For example, increasing the number of licensed sessions from 10 to 15 in the Small Business edition raises the licensed capacity from 40% to 55%.

- **Upgrade to an Enterprise edition.** If the workload requires more than one core, Enterprise editions allow licensing multiple cores to accommodate larger workloads.
