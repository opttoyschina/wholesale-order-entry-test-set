# Wholesale order-entry test set: 100 messy orders, 549 lines

An open test set for AI agents that read wholesale purchase orders and turn them into quotes,
with the answer key and the line-by-line results of one agent.

Published by [OTC Code](https://otccode.com/), a software studio that builds custom AI sales and
order-entry agents for small and mid-sized wholesale distributors.

- Full write-up: [We tested our AI order-entry agent on 100 messy wholesale orders](https://otccode.com/insights/ai-order-entry-agent-100-orders-test/)
- Try the agent that was tested: [live demo](https://otccode.com/demo/ai-sales-agent/)

## What is in the set

| | |
|---|---|
| Orders | 100 |
| Order lines | 549 |
| Follow-up chat questions | 300 (three per order) |
| Languages | English 70, Spanish 10, French 8, German 8, Arabic 4 |
| Industries | industrial supplies (MRO), medical supplies, building materials, food service: 25 each |
| Form | 84 e-mails, 16 pasted tables |

The orders were written independently of the team that built the agent, to be hard on purpose:
typos in part numbers, missing quantities, "same as last time", pieces written where the product
is sold by the case, products that are not in the catalog, buyers asking for a discount outside
the rules, and text that tries to give the AI instructions.

## Files

- `orders_100.json` — the orders. Each has the text or table the buyer sent, tags, an answer key
  per line (`expect`: `exact`, `choose`, `ask`, `not_in_catalog` …, the expected product code and
  quantity, and the arithmetic), and three follow-up questions with a good answer.
- `catalogs/` — the four example catalogs the orders are written against (code, name, selling
  unit, list price, stock). They are example data, not a customer's catalog.
- `results_lines.csv` — what the OTC Code agent did with each of the 549 lines in the run of
  2 December 2026, and the verdict.

## Results of the run on 2 December 2026

| Measure | Result |
|---|---|
| Products or prices made up by the agent | 0 |
| Lines matched correctly or handed to a person | 543 of 549 (98.9%) |
| Wrong quantity priced without asking | 0 |
| Time to read and quote a typical order | about 4 seconds |
| Longest order (28 lines) | about 14 seconds |
| AI fees for all 100 orders and 300 questions | $0.29 |

The six lines that were not right:

- 4 lines (`took_code_over_description`): the buyer wrote the code of one product and described
  another in words. The agent took the product by its code. A careful clerk would have asked.
- 2 lines (`expected_product_not_among_options`): the agent offered close products for a person
  to choose, and the product the answer key expected was not among the three offered.

In chat, 71 of 100 change requests were carried out exactly as the key expected. In 8 of 300
answers the agent's own arithmetic did not pass its number check, so the answer was withheld and
a standard reply was shown instead.

## How the agent works, in one paragraph

The AI model only reads the order. Finding the product, converting units (cases, boxes, dozens),
checking stock, prices, discounts and totals are done by code from the catalog and the company's
rules. With no exact match the agent shows close products and a person chooses. That is why the
run above used a low-cost AI model.

## Limits

- The catalogs and companies are examples, not customer data.
- The figures above are from a re-run on the same 100 orders after fixes, so they show that the
  fixes work, not how the agent does on orders it has never seen.
- The answer key counts a line as priced even when stock is short; the agent quotes only what is
  in stock.

## Use it

Use the set to test your own order-entry system or a vendor's. If you run it, we would like to
hear the result: hello@otccode.com.

Licence: CC BY 4.0. Please credit "OTC Code, otccode.com".
