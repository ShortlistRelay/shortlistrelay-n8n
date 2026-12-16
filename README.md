# Sales planning workflows for n8n

Estimate an outbound budget or screen agencies with two independent, manual workflows. Each uses built-in n8n nodes and one HTTPS request to the [ShortlistRelay public MCP endpoint](https://shortlistrelay.com/developers). No API key, AI model, spreadsheet or paid subscription to ShortlistRelay is required.

## Import a workflow

1. Download [Sales budget](https://raw.githubusercontent.com/ShortlistRelay/shortlistrelay-n8n/main/workflows/sales-budget.json) or [Agency shortlist](https://raw.githubusercontent.com/ShortlistRelay/shortlistrelay-n8n/main/workflows/agency-shortlist.json) as JSON.
2. Create a workflow in n8n. Open the workflow menu, choose **Import from File**, and select the JSON. You can also use **Import from URL** with either raw link above.
3. Inspect **Edit scenario**. Use the example first or change the values. Keep numbers as whole numbers.
4. Select **Execute workflow** and open the final node in Table view. Each run is independent. Neither workflow sends messages or writes to a CRM.

## Compare the cost of an SDR, agency and AI

[View sales-budget.json](workflows/sales-budget.json)

Set the SDR hiring country, monthly USD budget, duration, value of management time, weekly hours and agency and AI benchmarks. The output has one row per route. Compare the period cost, management component, budget balance, sources and dates. A negative balance signals an overrun. The extra monthly amount rounds up to the next whole dollar.

A three-month test at USD 3,000 per month with a Philippines hire and USD 50 per management hour returned these estimates on 2026-12-17.

| Route | Period cost (USD) | Budget balance (USD) | Extra needed per month (USD) |
| --- | ---: | ---: | ---: |
| Hire | 12,846.35 | −3,846.35 | 1,283 |
| Agency | 6,650 | 2,350 | 0 |
| AI | 4,350 | 4,650 | 0 |

The examples allow two, one and three hours of weekly management respectively. Compare scope and capacity before deciding. A lower modeled cost does not predict more sales.

## Screen agencies for a target market

[View agency-shortlist.json](workflows/agency-shortlist.json)

Enter the buyer and target countries, scope, monthly USD and term. The US-to-Canada example uses a dedicated SDR and USD 2,000 per month for three months. It returned nine preliminary matches on 2026-12-17. One had a published period base of USD 6,000 before management. Eight needed quotes.

- **published_base** shows a period base. Check excluded fees with the suggested question.
- **quote_required** leaves the amount null. A quote could exceed your budget.
- **no_matches** means no catalog entry matched the filters. Check territory and contract length.

## Data handling and troubleshooting

Only the listed fields pass through the validation node. Never enter names, contacts or customer records. Your n8n instance may retain execution data. See the [service privacy policy](https://shortlistrelay.com/privacy). ShortlistRelay may earn referral fees.

Both JSON files were imported and executed on n8n 2.49.9. Enable JavaScript Code nodes and HTTPS access to shortlistrelay.com. If validation stops, follow the field error. For timeouts or service errors, check connectivity and rerun later. Review the linked vendor sources before purchasing. Results may change as prices and coverage are updated.

[MIT](LICENSE) covers the workflow files and guide. Third-party services and underlying data retain their own terms.
