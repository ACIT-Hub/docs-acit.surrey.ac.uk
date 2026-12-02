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


### Creation with AI and MCP (Model Context Protocol)


### Manual Changes


### Using Grafana's Gallery

Grafana hosts a [collection of several thousand dashboards](https://grafana.com/grafana/dashboards/) on their website which can be added and used on your local Grafana instance. Sadly however most of these dashboards are not operationally useful, visualising most if/not all metrics reported by a given exporter or not related to HPC. So you're unlikely to use these shared dashboards directly, but they can provide a quick way to copy dashboard components that are relevant to one you are building.

To copy a component from an example dashboard, first you need to add that dashboard to your Grafana instance.

1. Locate a relevant dashboard on [Grafana's website](https://grafana.com/grafana/dashboards/), and open it's page
2. Select "Copy ID to clipboard" from the right-hand menu. (Figure 5)


<!-- @todo High chance this breaks the numbering -->
<div class="img-box" markdown>
![A screenshot of the page Better NVIDIA DGXM Dashboard on Grafana's website. https://grafana.com/grafana/dashboards/22515-nvidia-dcgm-dashboard/](../../assets/images/monitoring/grafana-market-download.png)
An example dashboard that can be downloaded from Grafana's website. The Copy ID to clipboard button has been marked with a red circle.
</div>
*Figure 5*

3. Inside Grafana, open the dashboards menu and select "Import Dashboard" in the drop down menu from "New".
    - On the training docker, this should open at [http://127.0.0.1:3000/dashboard/import](http://127.0.0.1:3000/dashboard/import)
4. Paste the copied dashboard's id into the Dashboard URL field and click "Load"
    - This will reload the form, automatically filled in from Grafana's website.
5. Select the Prometheus data source
    - This may not be filled by default if you have multiple Prometheus instances configured.
6. (Optional) Change the dashboard's name and/or folder, so that it is clearly marked as not in use.
7. Click "Import" at the bottom of the form.
    - This will then open the copied dashboard.

With the imported dashboard open, it's now possible to copy components to a different dashboard.

8. Hover the selected component, and a triple colon(?) will appear in the top right corner. Clicking this opens a context menu, select "More..." and "Copy". (Figure 6)

<!-- @todo High chance this breaks the numbering -->
<div class="img-box" markdown>
![A screenshot of the context menus of a dashboard component, leading to the copy option.](../../assets/images/monitoring/grafana-copy-component.png)
The copy option, within a dashboard component's context menu.
</div>
*Figure 6*

9. Open the dashboard you wish to add the component to, and select "Edit" in the top right corner
10. Select the "+" button to add a new element. (Figure 7)

<!-- @todo High chance this breaks the numbering -->
<div class="img-box" markdown>
![A screenshot of the right-hand sidebar menu when editing a dashboard, with the plus icon button hovered to display the "add new element" tooltip.](../../assets/images/monitoring/grafana-add-new-element.png)
The add new element option, from the edit-dashboard page.
</div>
*Figure 7*

11. Select "Paste Panel" under the Panel heading.
12. (optional) Edits can now be made to the panel such as updating the name, description or visualisation.


<!--
    - Brief Intro to manual approaches
    - AI MCP efficiency
-->

## Real-world Accelerated Compute Dashboards

<!--
    - What does a good dashboard look like?
    - Gallery?
-->