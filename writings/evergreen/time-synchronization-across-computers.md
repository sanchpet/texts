---
type: evergreen
timed: true
practice: P-003
aliases:
  - Time synchronization across computers
domain: engineering
channels:
announce:
drafts: []
sources:
  - "[[kleppmann-distributed-systems|Distributed Systems]]"
created: 2026-12-07
draft: true
timeEntries:
  - startTime: 2026-12-07T07:24:26.057Z
    description: Work session
    endTime: 2026-12-07T11:31:31.453+04:00
  - startTime: 2026-12-07T08:00:54.943Z
    description: Work session
    endTime: 2026-12-07T12:45:54.908+04:00
  - startTime: 2026-12-11T13:12:51.222Z
    description: Work session
    endTime: 2026-12-11T15:57:51.204+02:00
  - startTime: 2026-12-11T14:13:49.735Z
    description: Work session
    endTime: 2026-12-11T16:58:49.723+02:00
dateModified: 2026-12-11T16:58:49.826+02:00
description: What time synchronization protocols do and what they can not guarantee?
---

# Time synchronization across computers

```meta-bind-button
label: Publish
tooltip: "Runs the publish-note command: dates, draft off, push to the site; the button does not show on the site"
style: primary
actions:
  - type: command
    command: obsidian-shellcommands:shell-command-gardennote01
```

The measurement of time on our precious planet is subject to a number of subtle rules, which makes the engineering problem of timekeeping in applied systems far from trivial. The article *[[time-as-an-engineering-system|Time as an engineering system]]* explains that precise timekeeping rests on the stable quantum-mechanical properties of certain atoms, which serve as an _oscillating system_. The readings of hundreds of such atomic clocks in laboratories all around the world are averaged, and that is how humanity gets International Atomic Time (TAI).

But because the Earth's rotation speed is not as stable as these quantum-mechanical processes, atomic time can slightly diverge from the actual time it takes the Earth to rotate once. The solution is Coordinated Universal Time (UTC), which is based on atomic time but includes corrections to account for variations in the Earth's rotation. Some scientific fields do not find UTC continuous enough, so they keep using TAI, but practically all other systems in the world have to implement timekeeping based on UTC.

## The leap second: a UTC problem

> **A detective story:**
> In the night from 30 June to 1 July 2012 (UK time), many online services and systems around the world crashed simultaneously. 
> Servers locked up and stopped responding. 
> Some airlines could not process any reservations or check-ins for several hours. 
> 
> What happened?

A reader familiar with that article knows that a *leap second* may be applied on two dates a year, which makes UTC discontinuous, and that fact foreshadows most of the answer. As a result, on the UTC timescale a day can be 86,399 seconds, 86,400 seconds, or 86,401 seconds long. That allows the UTC to be kept in step with astronomical time[^1]. And since software cannot assume that an hour is 3,600 seconds long, and a day is 86,400 seconds long, the problem of representing time in UTC becomes a bit more complicated.

In computing, a *timestamp* is a representation of a particular point in time. Two representations are most common:
- *Unix time*: number of seconds since 1 January 1970  00:00:00 UTC (the “epoch”), **not counting leap seconds**
- *ISO 8601*: year, month, day, hour, minute, second, and  timezone offset relative to UTC

To be correct, software that works with timestamps needs to know about leap seconds. To compute the true number of seconds elapsed between two UTC timestamps it needs to consult the leap second table. For dates that are more than about six months into the future, the table does not exist yet, because the Earth’s rotation has not happened yet. The most common approach in software is simply to ignore leap seconds – this approach is taken by Unix timestamps and by the POSIX standard.

For systems that rely on high-resolution timestamps for accurate measurements of time, the difference of one second is very noticeable. A programatic method calls for timestamp twice around a leap second can compute an unexpected interval, even a negative one, as if the clock had run backwards. Poor handling of the leap second on 30 June 2012 (a bug in the Linux kernel) is what triggered livelock condintions in multithreaded processes[^2]. Still, there is no universal way of handling leap seconds. A pragmatic solution is to spread extra second out over several hours before and after the occurrence of a leap second deliberately slowing down or speeding up the clocks, rather than inserting it.

## Clock synchronization
Computers track physical time with a quartz clock[^3]. Since these clocks *drift*, they need adjustment from time to time. The solution is to  periodically get the current time from a server that has a more accurate time source – an atomic clock or a GPS receiver.

This time synchronization is provided by NTP (Network Time Protocol) and PTP (Precision Time Protocol). All mainstream operation systems have NTP clients built in.

### NTP
Sime synchronization over a network is made diffcult by unpredictable latency. 

### PTP

## The conclusion
```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```

[^1]: Which has it's own standard – UT1.

[^2]: Even a reboot was not the fix. The system clock had to be reset to solve the bad state in kernel.

[^3]: With a battery, so clock continues running when power is off.
