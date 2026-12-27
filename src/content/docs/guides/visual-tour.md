---
title: From device to graph
description: Follow a measurement through Kadupul, compare devices in Graph Preview and see why a short peak can disappear.
sidebar:
  order: 1
banner:
  content: Kadupul is pre-alpha. Use an isolated installation to try these steps.
---

A graph can look quiet even when a link reached capacity. Follow a sample from
the poller to the screen, then check what the graph kept. Select any image to
open it at full size.

## Check the device

In **Devices**, select the device and choose **Change device options**.
Check the name and hostname before making a change. A device can be
enabled even when its collector cannot reach it.

[![Change device options for the example Edge Router. Update Location is checked with Rack 12 entered. Update Device threads is unchecked.](/images/device-options.png)](/images/device-options.png)

*The test form shows a proposed location change for one simulated router.
Only checked fields will change. No update was submitted.*

If you are setting up your first device, [verify collection](/start/first-device/)
before looking for a graph.

## Follow the measurement

[![The upper diagram follows a site edit through Symfony, the application and the domain. Below it, a collector queues samples for RRD storage and a separate request draws the graph.](/images/architecture.svg)](/images/architecture.svg)

The top half shows a configuration change on the development branch. Symfony
routes a site edit to a controller. The application checks permissions, and the
domain rejects an outdated revision before the database adapter saves the edit.

For a missing measurement, follow the lower path. The collector puts results in
a database queue. Kadupul writes them to round-robin database (RRD) files
directly or in batches through Boost. A later graph request can read those files
through RRDtool. A successful edit alone tells you nothing about the last poll.

See [Architecture](/concepts/architecture/) for the boundaries between these
steps, including caching and deferred writes.

## Compare devices over the same period

[![Graph Preview shows seven simulated devices in three columns, with a Last Day filter and a separate latency scale on each graph.](/images/graph-preview.png)](/images/graph-preview.png)

*Graph Preview on the development branch, using simulated devices and data.*

1. Open **Graphs** and select **Preview Mode**. Choose one graph template so
   each panel measures the same thing.
2. Set the time preset to **Last Day**. In the example, all seven panels cover
   the same day.
3. Compare **Maximum** below the plots for `ap-ctrl-01` and `app-01`.
   Both have tall spikes, but the first reaches about 93 ms and the second
   about 44 ms. Check the vertical scale before comparing heights.

## Find a peak that disappears

[![A link runs at capacity for one five-minute interval and is idle for eleven. Its hourly maximum is 100 percent and its hourly average is 8.3 percent.](/images/hourly-peak.svg)](/images/hourly-peak.svg)

*Illustrative link utilization with twelve complete, equally spaced intervals.*

One interval at 100% and eleven at zero give an hourly average of 100% divided
by 12. If a wider time window selects an archive of hourly averages, that
hour contributes just 8.3%. A maximum computed from those averages cannot
recover the five-minute peak.

[Read your first graph](/start/first-graph/) explains how to check the archive
and legend. If the chart has a gap, [trace the missing data](/guides/troubleshoot-missing-data/)
before treating it as zero traffic.
