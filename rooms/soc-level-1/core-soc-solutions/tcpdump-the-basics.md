# Room: TCPDUMP: The Basics (2026-11-12)

## Objective

Learn how to capture, save and manage captured packets with tcpdump.
Learn the useful commands that let us control the app.

## Key concepts

How packets can be read and the numerous options available to find the pieces of information you need.
It is basically an introduction to terminal packet-reading tools.

## Tools / commands used

```bash
- wc -l(Counts the lines of another command's output)
- tcpdump   -nn(Don't resolve DNS and PORT, -n only skips DNS)
            -vvv(Make the response more verbose whit each "v" until three of them)
            -i INTERFACE(The app will listen on that interface; any captures all of them)
            -w FILE(Will save the packets heard in that file, usually a .pcap)
            -r FILE(Lets you read the packets from a file)
            -c COUNT(Tell the app how many packets you want to hear)
  FILTERS:  <src/dst>(To filter between source or destination in other filters)
            host IP(Filter by IP)
            port PORT(filter by PORT)
            PROTOCOL(filter by PROTOCOL)
  OTHER:    greater LENGTH(More than LENGTH bytes)
            less LENGTH(Less than LENGTH bytes)
            proto[expr:size](proto = PROTOCOL, expr=OFFSET, size=BYTES INTERESTING)
            tcp[tcpflags]
  LOGICAL:  <and/or/not>
  BINARY:   <&,|,!>

  DISPLAY:  -q(Quick display)
            -xx(Hexadecimal)
            -A(ascii)
            -e(Link level header info)
            -X(Hexadecimal and ascii)

tcpdump -r traffic.pcap "tcp[tcpflags] == tcp-rst"
```

## What was hard

I forgot to use the logical operators when building the filters.
I didn't know how to see the first DNS query, because I didn't think about where I should capture.
I tried to imagine myself how to filter by tcpflags and I got it wrong.

## MITRE ATT&CK mapping (if any)

N/A

## What I concluded / Assumption I got wrong / What I still don't understand

- tcpdump is an incredibly powerful app that might be really useful to see what happened in a communication between hosts or for troubleshooting in a network.
- I did not know this app existed, so I didn't assume anything.
- Doesn't this do the same as Wireshark?
