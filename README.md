![DashQ](assets/dashq.svg)

# DashQ Analytics

DashQ Analytics helps authorized DashQ customers explore leasing activity using their own
account's governed reports. Discover available reporting views, understand metric
definitions, and ask bounded questions about leads, tours, applications and leases.
Availability depends on your provisioned access and the reports enabled for you.

In Claude, install the plugin for its external reporting skill, then connect DashQ Analytics
on its Connectors tab and complete DashQ OAuth sign-in. No API key
or credential pasted into chat is required. An existing DashQ account with external
MCP access is required; installation does not create an account or grant data access.

Try: “Which reports can I access?”, “Explain leads in period versus new leads”, or
“Summarize leasing activity for the last 30 days.” Inspect the returned period and
definitions before making business decisions. Missing data is reported as unavailable.

Reporting tools are read-only. If you explicitly ask to send feedback, DashQ Analytics stores
that message and your authenticated reporter identity for DashQ maintainers. Optional
conversation tools can create persistent analysis runs. CSV export, employee tools,
account administration and changes to your source business records are not included.
Disconnect through your host's connector settings; contact DashQ for account access
or data-handling requests. Reconnect after a sign-in error; do not attempt to bypass
an access denial or paste credentials into a prompt.

[Setup and troubleshooting](https://docs.dashnet.ai/docs/dashq-data-mcp) ·
[Privacy](https://dashq.io/privacy-policy) ·
[Terms](https://dashq.io/terms-of-service) ·
[Support](mailto:info@dashq.io)

This is a review candidate, not an approved public listing. The [proprietary license](LICENSE)
permits authorized use of the unmodified plugin; no open-source rights are granted.
