# License capacity

Every @@erpnet instance has a **license capacity**. This is the amount of processing power that the license entitles the instance to. It is a general measure, which covers all the server resources that the instance uses.

The capacity is expressed as a percentage of one **core**. In licensing, a core is a unit of server capacity, and not a specific processor. **100%** is the capacity of one full core.

The capacity does not limit what users can do or how much data they can store. The system compares it with the actual load of the instance. When the load stays too high for a longer time, the instance can be slowed down, as described in [Throttling](./throttling.md).

## Why the capacity depends on the license

Instances of the Express and Small Business editions share server resources with other instances. Without a limit, a single heavy report or a badly planned integration in one company could slow down everyone else on the same servers.

The number of licensed sessions shows how many people the instance is meant to serve, and therefore how much work is normal for it. An instance with more sessions is expected to do more work, so it is entitled to a larger part of the core.

## How the capacity is calculated

The capacity is the sum of two parts:

- **System reserve** - a fixed part that does not depend on the number of sessions. It provides for the work that the system does on its own, such as jobs, sending and receiving mail, and other background tasks. This work does not take a license, but it still uses the capacity of the instance.
- **Session share** - a part that grows with every licensed session, until the total reaches 100%.

| Edition | System reserve | Added by each licensed session | Reaches 100% at |
| --- | --- | --- | --- |
| Express | 5% | about 1.6% | 60 sessions |
| Small Business | 10% | 3% | 30 sessions |
| Enterprise | - | - | Always 100% |

For example, a Small Business instance with 10 licensed sessions has a capacity of 10% + 10 x 3% = **40%**.

The following table shows the capacity for some typical numbers of sessions:

| Licensed sessions | Express | Small Business |
| --- | --- | --- |
| 5 | 13% | 25% |
| 10 | 21% | 40% |
| 20 | 37% | 70% |
| 30 | 52% | 100% |
| 60 | 100% | 100% |

When the capacity reaches 100%, additional sessions allow more people to work at the same time, but do not increase the capacity. An instance with a capacity of 100% is not slowed down by throttling.

## What to keep in mind

- **Licensed sessions count, not active ones.** An instance with 10 licensed sessions has a capacity of 40% even when only two people are working, and those two people can use all of it.
- **The capacity is shared by the whole instance.** Users, jobs, web sites and integrations all draw from it. It is not divided between the users, so one heavy operation can use up the capacity for everyone.
- **The system reserve is not kept aside.** It only increases the total. The users and the background tasks share the whole capacity, and neither of them has a guaranteed part of it.
- **License reservations do not change the capacity.** [Reserving licenses](../security/sessions-and-licenses.md#reserved-licenses) for named accounts guarantees that these users can always sign in. It does not give them a part of the capacity, and it does not protect them from throttling.
- **A changed license is applied when the instance starts.** The capacity is calculated once, when the instance is started on the application server. If sessions are added while it is running, the new capacity applies after the next restart of the instance.

## Enterprise editions

The Enterprise editions are licensed by cores, not by sessions. Their capacity is always 100%, and they are not slowed down by throttling.

When the instance is licensed for a single core, the system still measures the load and shows it. The percentages then help to judge whether one core is enough. With more than one core, the load is not measured.

## When the capacity is not enough

First check what creates the load. A single report, job or integration can be responsible for most of it. See [What to do when the instance is throttled](./throttling.md#what-to-do-when-the-instance-is-throttled).

If the load comes from normal work, the instance needs a higher capacity:

- **More licensed sessions** raise the capacity of the Express and Small Business editions, until it reaches 100%. For example, going from 10 to 15 sessions in Small Business raises it from 40% to 55%.
- **An Enterprise edition** is the next step when the capacity has already reached 100%. It is licensed by cores, and can have more than one.
