# Room: Splunk: The Basics (2026-11-12)

## Objective

To learn how to add a data log in Splunk, and some basic ways of filtering the data.

## Key concepts

- Splunk stores events in indexes, you query them from the Search & Reporting app.
- Events carry fields that Splunk extracts automatically
- Basic pipeline: search | stats <function> — filtering happens in the search, aggregation in stats.

## Tools / commands used

index=<index> | stats count by <UserName|Source_IP|Source_Country>

## What was hard

I tried myself to make the filtering command in the way I thought it would work and i failed.
My command was an error itself, I had all the functions wrong, so it did nothing.

## MITRE ATT&CK mapping (if any)

N/A

## What I concluded / Assumption I got wrong / What I still don't understand

**Concluded:** Knowing the software and managing the data well makes you a lot more capable.
**Assumption I got wrong:** I thought this room would be almost useless.
**Still don't understand:** How to structure the SPL commands, and how to make the logs easy to scrape.
