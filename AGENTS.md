# MageSuite_QuickReorder

## Overview

- Module: `MageSuite_QuickReorder`
- Namespace: `MageSuite\QuickReorder`
- Package: `creativestyle/magesuite-quick-reorder`
- GitLab repo: `magesuite/quick-reorder`
- Project: reusable MageSuite module
- Depends on (none declared in `etc/module.xml`):
  - `MageSuite_ContentConstructorFrontend`: `\MageSuite\ContentConstructorFrontend\Block\Component\ProductCarousel`, parent of the carousel block virtual type
  - `MageSuite_ProductTile`, `MageSuite_ThemeHelpers`: product tiles and arrow icons in the carousel template
  - `Magento_Sales`, `Magento_Customer`, `Magento_Catalog`, `Magento_GroupedProduct`: orders, customer section, product collection, grouped parent resolution
  - theme-creativeshop: the styles (`src/MageSuite_QuickReorder/*.ts` imports `web/css/reorder-banner.scss` and `latest-purchased-products.scss`) and the `ccProductsCarousel` JS
- Admin config: MageSuite tab, section `quick_reorder`
- ACL: `MageSuite_QuickReorder::configuration`
- Config reader: `Helper/Configuration.php`

## Summary

Helps logged-in customers buy again: a reorder banner on category, product, search, CMS and customer account pages greets the customer and offers a one-click reorder of the last order, and a "Recently ordered products" carousel in the customer account lists the latest distinct products from the customer's orders with selected statuses. Both are off by default.

## Features

### 1. Reorder banner

- Entry: customer data section `reorder-banner` (`CustomerData/ReorderBanner.php`, `etc/frontend/di.xml`, also in `expirableSectionNames`); layout handle `view/frontend/layout/reorder_banner.xml` (block in `page.wrapper`, `ifconfig` on the enable flag), included by `catalog_category_view`, `catalog_product_view`, `catalogsearch_result_index`, `cms_page_view`, `customer_account`; widget `view/frontend/web/js/reorder-banner-widget.js` renders `view/frontend/web/template/reorder-banner.html`
- Config: `quick_reorder/reorder_banner/enable_reorder_banner`, default `0`; `reorder_banner_hide_time` (days), default `7`
- Logic:
  - section is empty unless `\Magento\Sales\Helper\Reorder::isAllowed()` (`sales/reorder/allow`), the banner flag and login are true
  - last order = highest `entity_id` of the customer, any status and store (`Model/Customer/GetLastOrderByCustomerId.php`)
  - section data: first name, `lastOrderAmount`, total qty, top-level item names and qty, reorder and view URLs; the button POSTs to `sales/order/reorder`
  - section is reloaded on login, account edit, payment-information REST call and checkout success (`etc/frontend/sections.xml`)
  - closing stores `magesuite-reorder-banner-close(-time)` in localStorage and hides it for `hide_time` days; using it sets `magesuite-reorder-banner-used`, which hides it until localStorage is cleared
- Gotchas:
  - `lastOrderAmount` is `PriceCurrencyInterface::convertAndFormat($order->getGrandTotal())`: since IPET-2869 (wrong rounding of the base grand total) it takes the order-currency total and converts it again from base to the current currency, so it is only right when order and base currency are the same
  - the template prints customer first name and product names with unescaped `<%= %>`
  - the banner HTML has no SCSS in this module; styles live in theme-creativeshop

### 2. Latest products purchased carousel

- Entry: block `customer.latest.products.purchased` in `view/frontend/layout/customer_account.xml` (container `page.main.container.inner`), class = virtual type `MageSuite\QuickReorder\Block\LatestProductsPurchased` (`etc/di.xml`) with view model `ViewModel/LatestProductsPurchased.php`; template `view/frontend/templates/latest-products-purchased.phtml`
- Config: `quick_reorder/latest_products_purchased/enable_latest_products_purchased_slider`, default `0`; `order_status`, default `pending,pending_payment,processing,complete`; `product_count`, default `8` (`0` = no limit)
- Logic:
  - `Model/ResourceModel/LatestOrderItem.php`: newest top-level `sales_order_item` per `product_id` of the customer's orders with the configured statuses, newest first, limited to the count
  - items bought through a grouped product are mapped to the grouped parent via `product_options.super_product_config`
  - only enabled, visible products of the current store are shown, in order-item order
  - carousel settings come from theme `view.xml` vars `product_carousel/*` and `columns/one-column` of `MageSuite_ContentConstructor`
- Gotchas:
  - the SQL uses the raw table names `sales_order` / `sales_order_item` (constants in `Model/ResourceModel/LatestOrderItemResourceInterface.php`), so it breaks with a DB table prefix
  - the product limit is applied to order items before mapping and visibility filtering, so the carousel can show fewer products than configured (also duplicates are possible when two simples of one grouped product were ordered)
  - the block has `cache_lifetime` `false`; it is customer-specific

## Dead code

- `view/frontend/templates/reoreder-banner-reset.phtml` (clears the banner's localStorage keys): no layout or PHP in `vendor/creativestyle` or `app/code` references it; another project may

## Known inaccuracies

- `etc/module.xml` declares no `<sequence>` despite the dependencies above
- `etc/changelog.xml` cites IPET-1158 for "Avoid heavy SQL query", but that Jira ticket is about loyalty points; later changes (IPET-2869, IPET-3113) are not in the changelog
- `README.md` only links to a Confluence page

## Tests

- `Test/Unit/CustomerData/ReorderBannerTest.php`: section data guards and payload
- `Test/Integration/ViewModel/LatestProductsPurchasedTest.php`: grouping by product, limit, status filter, guest, new customer, grouped product parent
- Tests still use `@magento*` docblock annotations
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-quick-reorder/Test/Integration/` (run as in `mgs-cli`)
- Not covered: currency of `lastOrderAmount`, the JS widget
