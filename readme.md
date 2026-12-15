# Sales Order Assistant (SAP CAP)

A small AI assistant for SAP S/4HANA sales orders, built with the SAP Cloud Application Programming Model (CAP) on Node.js.

You can ask it about any sales order (customer, items, prices, status) or ask it to create one. Anything outside sales orders is politely refused, and no order is created until the user approves it.

## How it works

- `srv/sales-order-service.cds` and `.js` expose a `SalesOrderService` that delegates reads to the S/4HANA sandbox (`API_SALES_ORDER_SRV`, `API_BUSINESS_PARTNER`, OData V2) and implements a validated `createSalesOrder` action.
- The service is marked as an agent with `@cap-js/agents`. The model gets two generic tools (`query`, `call`) and the create action is gated by human approval.
- `srv/agent/AGENTS.md` holds the system prompt: scope, status codes, data model and tool usage rules.
- `srv/llm` is a small adapter that talks to an OpenAI compatible endpoint (Cloudflare Workers AI by default).
- `app/salesorders` is a SAPUI5 app with an orders list and a chat tab with an approval card.

## Run it

```
npm install
```

Create a `.env` file from `.env.example` and set `OPENAI_API_KEY` to your Cloudflare API token. Set the model and base URL in the `cds.requires.llm` section of `package.json`.

Provide the S/4HANA connection through environment variables (never commit them):

```
SAP_URL=https://<host>:<port>/
SAP_CLIENT=100
SAP_USERNAME=<user>
SAP_PASSWORD=<password>
```

Then start the server and open `http://localhost:4004/salesorders/webapp/index.html`:

```
npm start
```

## Tests

`npm run test:prompts` sends a set of read, scope, write and prompt injection questions to the running agent. `npm run test:create` runs the create and approve flow. Both use the LLM quota.
