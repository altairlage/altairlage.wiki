# Thoughts
That is the question - whether 'tis nobler in the mind to suffer the clicks and waits, or to take fingers to the keyboard against the interwebs, and by opposing, upgrade them.


## Questions for determining need / value / script vs program
Is there a root cause that needs to be resolved which would eliminate the task entirely?
(Don't write something when you could fix the underlying issue)
What's the effort required to automate?  ~&~  How often is the task being performed?
(Ideal items are quick to write and return a lot of value - Low Effort / High Impact)
What's the risk of the resulting code?
(risk being adverse impact to teams/systems if something goes wrong and the ability to easily recover from a failed "automation" run)

![](https://www.productplan.com/uploads/action-priority-matrix-1.png)


## After determining if the task is "worth" it, do you use a quick script or something more complex?

**Quick scripts are:**

* Short (we're talking <100 lines and probably more like <50 lines)
* Low risk (they are only able to be run in Dev and/or QA so they limit potential impact)
* Purpose built (not really meant to be maintained long term or expanded in the future)
* Typically executed manually by an authorized engineer (person knows what they're doing and how to quickly fix)


**The case for a quick script looks something like this...**
-If the normal process to do task XYZ five times a month is click 5 buttons, type in a couple things, wait for 5 min, click 3 more buttons, wait 10 min, then verify completion (total time spent = 17min, maybe 25min including context switching)… do we really need to spend 8+ hours on writing code, extensive documentation, review cycles, thorough testing, etc to create it? This is a script that saves just over 2 hours a month.

-Instead (1) write it in an hour (with most documentation in the code... if it even needs that much as it should be a pretty simple script), (2) pop a couple notes on it in confluence for usage and gotchas, (3) have someone do a quick review (a sanity check) to make sure it won’t blow up stuff, and then (4) call it good with a total investment of 2 hours.

-Idea is to save a lot of time with minimal effort and hopefully reduce the risk using guidelines and checklists.


**When does a quick script need to become something more complex?**

As soon as you have to touch it again to add a new feature or handle different use cases. If you have to touch it a second time for anything more than a minor tweak, it ought to be re-written (or just scrapped and written from scratch) into more thorough, easily maintainable, PROD capable and PROD ready code.


**“What if someone decides to use in production environments?”**

This is where guidelines come into play about what the purpose of the code is. The script shouldn’t even be able to run in PROD because it wasn’t meant for PROD. If in 6 months, we decide it serves a lot of value in PROD, then we eat the 2 hours spent working on it and write something for PROD. We still saved a net 10 hours and didn’t spend a bunch of time on something with the thought that we might possibly use it differently in the future. As long as we got a couple of months out of it, the work was probably worth it.


**Quick Scripts are NOT...**

Massive chunks of code that are used everywhere, by anyone, or in PROD without having gone through proper checks. The idea behind them is enabling people to raise efficiency quickly and without significant risk.



# Refs:
https://www.productplan.com/glossary/action-priority-matrix/