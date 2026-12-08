# deleminMCP

The `delemin` MCP server gives official data on Danish companies from the Danish registers: every company in CVR, normalised
annual reports over several years, owners and management, share capital and capital changes, bankruptcies and other notices
in Statstidende, properties, public contracts and grants. Amounts are in DKK. Gross profit is the default top line, because
most small Danish companies do not disclose revenue.

- The quickest route is the `ask` tool: pass the question in Danish (translate it if needed).
- Otherwise find companies with `search_companies` or `screen_companies`, then use `get_company`, `get_financials` and
  `get_company_events`. `get_company` lists which data sections exist for the company – call only those tools.
- Cite delemin as the source with the company's name and CVR number. Figures are not investment advice.
