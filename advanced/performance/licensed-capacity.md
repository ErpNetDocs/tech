# Licensed capacity

Every @@erpnet instance has a **licensed capacity**. This is the amount of processing power that the license entitles the instance to. It is a general measure, which covers all the server resources that the instance uses.

The capacity is expressed as a percentage of one **core**. In licensing, a core is a unit of server capacity, and not a specific processor. **100%** is the capacity of one full core.

The capacity does not limit what users can do or how much data they can store. The system compares it with the actual load of the instance. When the load stays too high for a longer time, the instance can be slowed down, as described in [Throttling](./throttling.md).

## Why the capacity depends on the license

Instances of the Express and Small Business editions share server resources with other instances. The capacity keeps this sharing fair. It reduces the effect that heavy work in one company can have on the others.

The number of licensed sessions shows how many people the instance is meant to serve, and therefore how much work is normal for it. An instance with more sessions is expected to do more work, so it is entitled to a larger part of the core.

## How the capacity is calculated

For the Express and Small Business editions, the capacity is the sum of two parts:

- **System reserve** - a fixed part that does not depend on the number of sessions. It adds capacity for the work that the system does on its own, such as jobs, sending and receiving mail, and other background tasks. This work does not take a license.
- **Session share** - a part that grows with every licensed session, until the total reaches 100%.

| Edition | System reserve | Added by each licensed session | Reaches 100% at |
| --- | --- | --- | --- |
| Express | 5% | about 1.6% | 60 sessions |
| Small Business | 10% | 3% | 30 sessions |

The highest capacity of these editions is 100%, which is one full core.

For example, a Small Business instance with 10 licensed sessions has a capacity of 10% + 10 x 3% = **40%**.

The following table shows the capacity for some typical numbers of sessions:

| Licensed sessions | Express | Small Business |
| --- | --- | --- |
| 5 | 13% | 25% |
| 10 | 21% | 40% |
| 20 | 37% | 70% |
| 30 | 52% | 100% |
| 60 | 100% | 100% |

When the capacity reaches 100%, additional sessions allow more people to work at the same time, within the same capacity. [Throttling](./throttling.md) applies to these instances in the same way.

## What to keep in mind

- **Licensed sessions count, not active ones.** An instance with 10 licensed sessions has a capacity of 40% even when only two people are working, and those two people can use all of it.
- **The capacity is shared by the whole instance.** Users, jobs, web sites and integrations all draw from it. It is not divided between the users, so each of them can use more when the others need less.
- **The system reserve is available to everyone.** It is not set aside for the background tasks. When they need less, the users can use it too.
- **License reservations do not change the capacity.** [Reserving licenses](../security/sessions-and-licenses.md#reserved-licenses) for named accounts guarantees that these users can always sign in. The capacity is still shared by the whole instance.
- **A changed license takes effect when the instance starts.** The capacity is calculated at that moment. When sessions are added, the new capacity applies from the next start of the instance.

## Enterprise editions

The Enterprise editions are licensed by cores, not by sessions, and they are not slowed down by throttling.

When the instance is licensed for a single core, the system still measures the load and shows it as a percentage of this core. The percentages then help to judge whether one core is enough. To find them, see [How to read the values](./throttling.md#how-to-read-the-values). With more than one core, the load is not measured.

## When the capacity is not enough

First check what creates the load. A single report, job or integration can be responsible for most of it. See [What to do when the instance is throttled](./throttling.md#what-to-do-when-the-instance-is-throttled).

If the load comes from regular work, the capacity can be increased:

- **More licensed sessions** raise the capacity of the Express and Small Business editions, until it reaches 100%. For example, going from 10 to 15 sessions in Small Business raises it from 40% to 55%.
- **An Enterprise edition** is the next step when the capacity has already reached 100%. It is licensed by cores, and can have more than one.
