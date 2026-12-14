---
title: "Live trace"
sidebar_position: 4
---

# Live trace {#live_trace-section}

When a client can't reach a site or a service, Live trace tells what is blocking its traffic: a firewall rule, the default policy of a zone, [Threat Shield IP](../security/threat_shield_ip.md), the [DPI filter](../security/dpi_filter.md), the IPS, the DNS filter, the MAC binding or a missing route. It follows the traffic of one client for a limited time, so the problem can be found without shell access.

Live trace is available from NethSecurity 8.9.0, under `Monitoring` > `Live trace`. It's marked as beta.

## Start a session

1. In `Client IP address`, pick a client from the list or type its IP address. It must be the address of a client, not of the firewall.
2. Optionally, set a `Port` and a `Protocol` (`TCP` or `UDP`) to trace only that traffic. Ping is not traced when port or protocol are set.
3. Choose the `Duration`: 1, 2, 5 or 10 minutes.
4. Click **Start trace**, then ask the user to retry the connection.

While the session runs, the page shows the time remaining and updates the results every few seconds. The session ends by itself, or click **Stop trace** to end it earlier.

Only one session can run at a time on the firewall. After it ends, the page keeps the results of the last session.

## Results

The results are split into three tabs.

**Blocked traffic** lists the traffic that was dropped, with:

- `Last seen`, `Protocol`, `Source` and `Destination` of the blocked traffic
- `Blocked by`: the part of the firewall that blocked it, such as `Firewall rule`, `Threat Shield IP (banIP)`, `DPI`, `IPS (Snort)`, `DNS filter`, `MAC binding` or `Routing`, with the rule, list or application involved
- `Interfaces` and `Attempts`

For a firewall rule, click **Details** to see the rule and open the firewall rules page. For the other parts of the firewall, the row has a button to open their page.

The tab also reports traffic that the firewall cannot route (`No route to destination`), and warns when traffic for a private network leaves through the WAN. This usually means that a route or a VPN tunnel to that network is missing or down.

**Connections** lists the open connections of the client, with their application, rates and status. After the session ends, it keeps the connections that were allowed and the rule that accepted them.

**DNS queries** lists the DNS queries of the client with their result, including the ones blocked by the DNS filter.

Click **Copy results** to copy a text summary of the session, ready to be pasted in a support ticket.

:::note

A session traces at most a fixed number of connections, blocked items and DNS queries. When it reaches these limits the page shows `Some traffic was not traced`: set a port or a protocol to narrow the trace.

:::
