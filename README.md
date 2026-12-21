# Bioleader® Procurement MCP Server

**AI-Powered B2B Sourcing for Sustainable Food Packaging & Biodegradable Tableware**

[Connect](#connect) · [Buyer examples](#buyer-examples) · [Tools](#tools) · [Commercial terms](#commercial-terms) · [Privacy](#privacy-and-safety) · [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=com.bioleaderpack%2Fprocurement)

> “We need 50,000 rectangular kraft salad bowls, about 500 ml, with clear lids. Can you compare plain bowls with two-color printing for delivery to Canada?”

Start with what goes in the pack, how much it holds and how it will be used. A compatible AI assistant can find products, compare specifications, check wholesale reference terms and prepare an inquiry for you to review. **No SKU is required to start.**

[Xiamen Bioleader Environmental Protection Technology Co., Ltd.](https://www.bioleaderpack.com/about-us/) manufactures foodservice packaging and tableware in Xiamen, Fujian, China. This hosted Model Context Protocol (MCP) server gives importers, distributors and foodservice buyers direct access to Bioleader's published product information and factory sourcing services.

This repository contains the public documentation and [Registry manifest](server.json). The service runs on Bioleader's website. There is no package to install or server to run locally.

## Connect

| Setting | Value |
| --- | --- |
| Server | Bioleader Procurement |
| Registry ID | `com.bioleaderpack/procurement` |
| Remote URL | `https://www.bioleaderpack.com/mcp/` |
| Transport | Streamable HTTP over HTTPS |
| Access | Public, read-only. No account, OAuth or API key required. Rate limits apply. |
| Discovery | [Server Card](https://www.bioleaderpack.com/mcp/server-card) · [Agent Skills](https://www.bioleaderpack.com/.well-known/agent-skills/index.json) |

### GitHub Copilot in VS Code

In a trusted workspace, add this entry to `.vscode/mcp.json`. If you already have other servers, merge the `bioleader` entry into your existing `servers` object.

```json
{
  "servers": {
    "bioleader": {
      "type": "http",
      "url": "https://www.bioleaderpack.com/mcp/"
    }
  }
}
```

Start the server from VS Code's MCP controls. Review the server URL and permissions, then select the Bioleader tools in Copilot Chat. Try asking for “500 ml paper soup cups with matching lids.” Access depends on client support and your organization's policies. See [VS Code MCP documentation](https://code.visualstudio.com/docs/agent-customization/mcp-servers).

<details>
<summary>GitHub Copilot cloud agent · example with a limited tool set</summary>

For repositories where an administrator permits remote MCP, the following example enables only product search, product details and source-backed research in the repository's Copilot MCP configuration. Only send public product requirements.

```json
{
  "mcpServers": {
    "bioleader": {
      "type": "http",
      "url": "https://www.bioleaderpack.com/mcp/",
      "tools": [
        "bioleader_search_products",
        "bioleader_get_product",
        "bioleader_search_knowledge"
      ]
    }
  }
}
```

[GitHub configuration and tool permissions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers)

</details>

### Other MCP clients and browsers

In clients that support remote MCP, choose **Streamable HTTP** and enter the Remote URL above, including the trailing slash. A successful connection should expose the tools below via `tools/list`. Opening the endpoint as a regular web page does not initialize an MCP session.

Compatible browsers can also discover WebMCP tools when visiting [Bioleader](https://www.bioleaderpack.com/). A remote connection alone does not give an assistant control of your browser or permission to submit a form.

## Buyer examples

| Ask in your own words | What to check |
| --- | --- |
| “We pack rice and two sides. Show me a few bagasse takeaway boxes around 750–900 ml with separate compartments.” | Compare formats and nominal capacities. Confirm the usable volume of each compartment separately. |
| “I need 7 × 5 inch sugarcane clamshells for a sandwich. What are the closest alternatives?” | Compare dimensions and hinge design. Check which results differ from the requested size. |
| “Busco vasos de papel de 500 ml para sopa con tapa. ¿Qué opciones hay?” | Review bowl or cup specifications, compatible lids and any documented limits for hot liquids. |
| “奶茶成品 700 毫升，含冰和珍珠。选杯子时需要预留多少封口空间？” | Look for filling and sealing guidance. A nominal cup size alone cannot establish usable fill volume. |
| “Compare 50,000 and 250,000 pieces of the same bowl. Separate lids, printing and freight from the base cost.” | Check unit, quantity, MOQ and inclusions. Ask sales to confirm volume terms and any unpriced extras. |
| “Which compostability documents cover this cutlery range? Draft an inquiry asking for evidence for my exact item.” | Review certificate scope and source documents before requesting model-specific confirmation. |

The catalog covers sugarcane bagasse containers, trays and plates, paper cups, bowls, boxes and bags, cornstarch tableware, cold cups and cutlery. The [English product index](https://www.bioleaderpack.com/llms-products.txt) listed **410 product pages across 17 category groups** on 21 December 2026. A page may cover several configurations. The [technical reading index](https://www.bioleaderpack.com/llms-blog.txt) links to material comparisons, applications, testing and procurement guidance.

## Tools

| Tool | What it returns |
| --- | --- |
| `bioleader_search_products` | Products and official links from everyday names, aliases, singular or plural terms, material, use, capacity ranges and dimensions. Results can include nearby sizes and alternatives. |
| `bioleader_get_product` | Published model details, dimensions, materials, packing, available lid information and configuration-specific conditions. |
| `bioleader_search_knowledge` | English excerpts from FAQs, product guidance and technical articles, with source links and applicability. Supports English and Chinese questions. |
| `bioleader_get_reference_price` | Wholesale reference range, unit and minimum order quantity (MOQ) for an identified configuration, or options when details are missing. |
| `bioleader_estimate_order` | Indicative merchandise subtotal for the selected configuration and quantity, with applicable exclusions. |
| `bioleader_find_certificates` | Public certificates, reports and their stated scope. |
| `bioleader_get_manufacturer` | Company and category-specific manufacturing, customization, quality control and supply information with sources. |
| `bioleader_prepare_inquiry` | A reviewable request for quotation (RFQ) and official contact link. No inquiry is sent. |

For example, the arguments for a product search can be as simple as `{"query":"500ml paper soup cup","limit":3}`. Catalog searches support English and Spanish terms. Serving scenarios also support English and Chinese. Use the identifiers returned by the selected result when checking a specific configuration.

## Commercial terms

- **Match before pricing.** For the salad bowl example, confirm the bowl, coating, lid, quantity and printing separately. A nearby size has its own terms. A similar diameter alone does not establish lid compatibility.
- **Compare like for like.** Check the quoted unit, currency, MOQ, packing and trade terms. A plain product estimate may exclude lids, printing, tooling or special packaging. Merchandise estimates exclude freight and taxes.
- **Volume and custom orders.** Ask for a factory quotation for container loads, large orders, distributor programs or repeat purchases. Any further discount requires sales confirmation. Custom prices depend on artwork, color count, material, process, packing and volume.
- **Evidence matters.** A technical article can explain a material choice. For temperature limits, leak resistance, food contact or certification, check the applicable product specification and document scope. Request samples or test evidence where needed.

Reference prices are indicative. Bioleader confirms final prices, availability and delivery terms separately.

## Privacy and safety

Send only the product requirements needed for the task. Leave out personal contact details, credentials, private artwork and confidential customer records. Public access can still involve operational logs, caching and rate limiting. See [MCP data processing](https://www.bioleaderpack.com/privacy-policy/#ai-procurement-mcp) and [AI Policy](https://www.bioleaderpack.com/ai-policy/).

The tools cannot place orders, take payments or send emails or messages. A supported browser may help fill a draft after you approve it. Review all details and submit the [official inquiry form](https://www.bioleaderpack.com/contact-us/) yourself.

## Official resources

[Manufacturer](https://www.bioleaderpack.com/) · [Certificates and test reports](https://www.bioleaderpack.com/certificate/) · [Product API](https://www.bioleaderpack.com/wp-json/bioleader/v1/products) · [OpenAPI](https://www.bioleaderpack.com/api/openapi.json) · [AI Catalog](https://www.bioleaderpack.com/.well-known/ai-catalog.json) · [Sourcing indexes](https://www.bioleaderpack.com/llms.txt)

[Registry metadata](https://registry.modelcontextprotocol.io/v0.1/servers/com.bioleaderpack%2Fprocurement/versions/latest) and the hosted server have separate version histories. The repository link is a documentation update. The registered server ID, live endpoint and tool names remain unchanged.
