# Dianleida 1688 Product Search Connector

Dianleida 1688 product search connector provides Agent with 1688 platform product search, image search, shop ranking, hot-selling billboard and other e-commerce product selection capabilities, helping cross-border sellers quickly find high-quality suppliers.

## Features

This connector provides 10 tools covering core product selection scenarios on the 1688 platform:

### Product Search
- **product_search_list** — 1688 product search, supports keyword search, category search, image search and more
- **cross_border_product_search_list** — 1688 cross-border product search, optimized for cross-border sellers
- **product_info** — Product detail query, get detailed product information by product ID
- **product_billboard_list** — Product billboard query, get various hot-selling rankings on 1688

### Image Search
- **image_search** — Image-based product search, upload image to find same/similar products
- **global_image_search** — Global image search, supports finding same products across TikTok, Amazon, 1688 and more

### Supplier & Shop
- **shop_rank_list** — Shop ranking query, get top supplier shops on 1688
- **ali_offer_realtime_detail** — 1688 real-time product details, including specs, price, material, delivery time
- **ali_offer_sku_prices** — 1688 product SKU price query, get all SKU specifications and prices

### Category Query
- **get_category_info** — 1688 category info query, get category name and details by category ID

## Usage

### Authentication
This connector uses API Key authentication. Users need to configure their Secret Key before use. The key will be passed to the server through the `secret-key` request header.

### Getting Your Secret Key
1. Visit Dianleida official website
2. Register / log in to your account
3. Create and copy your Secret Key from the personal console

### Typical Use Cases
- Cross-border product selection: Search for potential products on 1688 by keywords
- Image-based sourcing: Upload competitor images to find same products on 1688
- Supplier evaluation: Check shop rankings and product details to evaluate supplier strength
- Price analysis: Compare SKU prices and MOQ to optimize procurement costs

## Version Info

- Version: 1.0.0
- Provider: Dianleida
- Service URL: https://mcp.dianleida.net/mcp
