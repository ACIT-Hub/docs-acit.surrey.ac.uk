# Visualising Metrics

Making system metrics readily accessible through a well-considered set of dashboards is an effective way to streamline both routine analysis and responses to faults. The key is to have appropriate dashboards prepared in advance, rather than creating them only when a problem occurs. Dashboards can, of course, be refined and expanded over time as their use reveals overlooked edge cases or additional monitoring requirements. However, having a useful set of dashboards already in place means that investigating an issue can begin immediately, without valuable time being lost assembling the necessary views in response to an incident.

## Deciding Which Dashboards to Create

In [Section 2](approaches-and-tools.md) (Monitoring Approaches & Tools), we briefly introduced the three groups with an interest in dashboards: users, RIEs and stakeholders. But what dashboards might each group require, and what questions should their dashboards help answer?

<!-- These might be adjusted slightly as we receive examples from RIEs. -->

- **Users/Jobs**: Typical HPC users are unlikely to explicitly request dashboards, although HPC centres are increasingly making them available to help researchers understand how their individual jobs are performing. With research funders paying greater attention to the carbon cost of research, users are also beginning to seek greater awareness of the energy consumed by their workloads. Other comparisons, such as requested versus actual resource usage, can help users understand whether their job submissions are appropriately configured and encourage more efficient resource requests.
    - **Groups/Grants**: Institutions that operate project or research-group-based compute allocations may also provide group-level dashboards. These allow group owners to quickly assess how their allocated resources are being used across their teams. Rather than focusing on individual jobs, these dashboards are likely to aggregate job-level metrics by grant or project, potentially allowing further breakdowns by individual user.
- **RIEs**: RIEs are likely to require the largest collection of dashboards. They are responsible for monitoring the operational environment, identifying incidents and investigating their causes. This often involves correlating live metrics and logs from multiple components to narrow down the source of an active problem. The aim should be to provide dashboards organised around specific areas of concern, highlighting the most significant metrics and making it easy to identify anything behaving abnormally.
    - **Compute Nodes**: Are any nodes behaving abnormally? Are CPU, memory or GPU resources under pressure?
    - **Storage**: Are filesystems approaching capacity? Is I/O performance degrading?
    - **Network**: Are there signs of congestion, packet loss or unusual traffic?
    - **Job Scheduling**: Are jobs spending unusually long in the queue? Are jobs failing or being held?
    - **Power & Cooling**:Are temperatures, power consumption or cooling demands outside expected ranges?
    - **Infrastructure**: Are services, hardware components or management systems unavailable?
- **Stakeholders**: Stakeholders are generally more interested in strategic concerns such as costs, resource efficiency and demonstrating value for money. They may not necessarily access dashboards themselves, instead relying on RIEs to provide the information needed to justify expenditure, demonstrate demand or support purchasing decisions.
    - **Energy**: Energy is one of the largest ongoing costs for many HPC centres. With energy prices subject to considerable volatility, stakeholders may want to understand why consumption has increased over a particular period. A dashboard showing increased hardware utilisation alongside corresponding changes in user activity can help explain the increase and demonstrate that additional energy consumption is associated with greater use of the facility.
    - **Utilisation**: When funding becomes available to purchase additional hardware, the window for making purchasing decisions can be very short. Having dashboards that demonstrate long-term utilisation trends can help establish demand, complement explicit user requests for hardware and provide evidence to support purchasing decisions. This can also help ensure that new hardware, and replacement systems, are appropriately sized to meet future requirements.

## Creating Dashboards with Grafana

It's possible to create and edit Grafana dashboards directly within the website. This is useful if you want to make small changes to an existing dashboard, however modern AI tools can greatly streamline the process of creating new dashboards if you're starting from scratch. If you don't have access to AI tools, you can also copy components from dashboards that users have uploaded to Grafana's website.

This sub-section introduces each of those approaches.

Grafana updates may cause the interface to diverge from this guide, if so check the [latest Grafana documentation](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/create-dashboard).


### Creation with AI and MCP (Model Context Protocol)
<!-- https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/create-dashboard/ -->

### Using Grafana's Gallery

Grafana hosts a [collection of several thousand dashboards](https://grafana.com/grafana/dashboards/) on its website, which can be imported into your local Grafana instance. Unfortunately, many of these dashboards are not directly useful for HPC monitoring. Some attempt to visualise almost every metric reported by a particular exporter, while others focus on services or infrastructure unrelated to HPC.

As a result, you are unlikely to use most shared dashboards directly. However, they can be a valuable resource when building your own, providing ready-made examples of panels, queries and visualisations that can be copied and adapted to suit your requirements.

To copy a component from an example dashboard, you first need to import that dashboard into your Grafana instance.

1. Locate a relevant dashboard on [Grafana's website](https://grafana.com/grafana/dashboards/) and open it's page
2. Select **Copy ID to clipboard** from the menu on the right-hand side. (Figure 5)


<!-- @todo High chance this breaks the numbering -->
<div class="img-box" markdown>
![A screenshot of the page Better NVIDIA DGXM Dashboard on Grafana's website. https://grafana.com/grafana/dashboards/22515-nvidia-dcgm-dashboard/](../../assets/images/monitoring/grafana-market-download.png)
An example dashboard available from Grafana's website. The Copy ID to clipboard button has been highlighted with a red circle.
</div>
*Figure 5*

3. Inside Grafana, open the **Dashboards** menu and select **New**, then **Import Dashboard**.
    - On the training Docker instance, this should open directly at [http://127.0.0.1:3000/dashboard/import](http://127.0.0.1:3000/dashboard/import)
4. Paste the copied dashboard ID into the **Dashboard URL** or **ID** field and click **Load**.
    - Grafana will retrieve the dashboard definition and populate the import form.
5. Select the **Prometheus data source**.
    - This may not be selected automatically, particularly if you have multiple Prometheus instances configured.
6. (Optional) Change the dashboard's name and/or folder so that it is clearly identifiable as an imported example rather than one intended for operational use.
7. Click **Import** at the bottom of the form.
    - Grafana will import the dashboard and open it.

With the example dashboard imported and open, you can now copy individual panels into your own dashboards.

8. Hover over the panel you wish to copy. A three-dot menu icon will appear in its top-right corner. Open this menu, select **More...**, then **Copy**. (Figure 6)

<!-- @todo High chance this breaks the numbering -->
<div class="img-box" markdown>
![A screenshot of the context menus of a dashboard component, leading to the copy option.](../../assets/images/monitoring/grafana-copy-component.png)
The Copy option within a panel's context menu.
</div>
*Figure 6*

9. Open the dashboard you wish to add the panel to, and select **Edit** in the top-right corner.
10. Select the **+** button to add a new element. (Figure 7)

<!-- @todo High chance this breaks the numbering -->
<div class="img-box" markdown>
![A screenshot of the right-hand sidebar menu when editing a dashboard, with the plus icon button hovered to display the "add new element" tooltip.](../../assets/images/monitoring/grafana-add-new-element.png)
The Add new element option when editing a dashboard.
</div>
*Figure 7*

11. Under the **Panel** heading, select **Paste panel**.
12. The copied panel will now appear on your dashboard. You can edit it as required, including changing its title, description, query or visualisation.

**Important:** A copied panel may not work immediately. Its queries, metric names, labels and data source configuration may have been written for a different environment or exporter version. Check that the queries return the expected data and adapt them to your own metrics before relying on the panel. Once you're happy with the result, save your dashboard.

<!--
    - Brief Intro to manual approaches
    - AI MCP efficiency
-->

### Manual Changes

Although Grafana's Gallery provides a useful starting point, you will often need to create or modify panels to suit your own monitoring requirements. This might involve visualising a metric that isn't covered by an existing dashboard, adapting a query to use metrics from your own exporters, or changing how existing information is presented.

Grafana makes this relatively straightforward through its built-in panel editor. Each panel combines a data query, which determines what information is retrieved, with a visualisation, which determines how that information is displayed.

**Creating a New Panel**

To create a new panel, open the dashboard you wish to modify and enter edit mode.

1. Select **Edit** in the top-right corner of the dashboard.
2. Select the + button and choose **Add** visualization.
3. Select the Prometheus data source that contains the metrics you wish to visualise.
4. Grafana will open the panel editor, where you can configure the query and visualisation.

The panel editor is split into several areas:

* **Query editor**: Defines which metrics to retrieve and how they should be processed. When using Prometheus, this is where PromQL expressions are entered.
* **Visualisation**: Determines how the returned data is presented, for example as a time series graph, gauge, stat or table.
* **Panel options**: Controls the panel's title, description, units, thresholds and other display settings.

Once configured, the panel can be previewed to check that it displays the expected information. Select **Apply** to add it to the dashboard, then save the dashboard to retain your changes.

**Choosing a Suitable Visualisation**

The choice of visualisation should be guided by the question the panel is intended to answer. Different visualisations are better suited to different types of information.

Some commonly useful visualisations for HPC monitoring include:

- **Time series**: Useful for understanding how a metric changes over time. Particularly useful for CPU utilisation, memory consumption, network traffic and storage throughput.
- **Stat**: Displays a single value, often with an optional comparison or colour indicator. Useful for showing the current number of available nodes, running jobs or total cluster utilisation.
- **Gauge**: Displays a value relative to a defined range. Useful for showing resource utilisation or filesystem capacity.
- **Bar Chart**: Useful for comparing values across different categories, such as resource consumption between compute nodes or job queues.
- **Table**: Presents multiple metrics and their associated labels in rows and columns. Particularly useful when comparing individual nodes or identifying which systems are reporting unusual values.

The aim is not to use as many different visualisations as possible, but to choose the format that makes the information easiest to interpret. For example, a time series graph is generally more useful than a gauge when investigating whether a node has been experiencing intermittent periods of high CPU utilisation. Whereas a gauge can be used to provide a fast view of the instantaneous value or a calculated average over the past few minutes.

!!! tip "A note on PromQL"
    When creating or updating panels using Prometheus, the query is often the most important part of the configuration. Grafana provides a query editor, but it does not automatically know which metrics are relevant to your monitoring requirements.

    You will therefore need some familiarity with the metrics exposed by your exporters and the PromQL language used to retrieve and manipulate them.

    For example, consider the `node_cpu_seconds_total` metric exposed by the Node Exporter. This is a counter that records the cumulative amount of time each CPU core has spent in different operating modes, such as idle, user and system.

    Simply plotting this metric would not be particularly useful, as its value continually increases. Instead, we can use PromQL's `rate()` function to calculate how quickly the counter is increasing over a given period.

    To calculate CPU utilisation, we can look specifically at the time spent idle and subtract this from 1:

    ```promql
    100 * (1 - avg by (instance) (
      rate(node_cpu_seconds_total{mode="idle"}[5m])
    ))
    ```

    This query calculates the average CPU utilisation across all cores on each node, expressed as a percentage. The `avg by (instance)` aggregation combines the results from individual CPU cores, while `[5m]` specifies that the rate should be calculated over a five-minute window.

    The resulting time series can be displayed in Grafana as a percentage, providing a useful high-level overview of CPU utilisation across the cluster.

    *This is an important distinction: Grafana is responsible for retrieving and presenting the data, while PromQL determines how much of that data is selected and how it is interpreted.*

    *As you become more familiar with the available metrics and PromQL, you can build increasingly useful panels tailored to the specific questions your dashboards need to answer.*

## Real-world Accelerated Compute Dashboards

<!--
    - What does a good dashboard look like?
    - Gallery?
-->