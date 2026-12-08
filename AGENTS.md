# MageSuite_BulkGoods

## Overview

- Module: `MageSuite_BulkGoods`
- Namespace: `MageSuite\BulkGoods`
- Package: `creativestyle/magesuite-bulk-goods`
- GitLab repo: `magesuite/bulk-goods`
- Project: reusable MageSuite module (built for client projects with Jira keys DOG and LED)
- Depends on:
  - `Magento_Sales`: order, invoice and credit memo totals, order repository plugin (the only declared sequence)
  - `Magento_Quote`, `Magento_Tax`, `Magento_Checkout`, `Magento_Catalog`, `Magento_Eav`: quote total, tax calculation, checkout config, product attribute (not declared)
  - `Magento_Paypal`: PayPal Express line items (not declared)
  - Payone (`Payone\Core`, optional, not installed in this project): invoice line item plugin
- Admin config: MageSuite tab, section `bulk_goods`
- ACL: `MageSuite_BulkGoods::config_bulk_goods`
- Config reader: `Helper/Configuration.php`

## Summary

Charges a flat "bulk goods" fee (e.g. for freight delivery of oversized items) once per order whenever the cart contains at least one product with the `is_bulk_good` attribute. The fee is a quote total taxed with the shipping tax class, shown in cart, checkout summary, order emails and customer account, stored on quote, order, invoice and credit memo, exposed as an order extension attribute, and sent as a separate line item to PayPal Express and Payone. It can be skipped when shipping is free.

## Features

### 1. Bulk goods fee quote total

- Entry: `Model/Total/Quote/BulkGoods.php`, `etc/sales.xml` quote total `bulk_goods_fee`, sort_order 350; amounts from `Model/BulkGoods.php` (preference for `Api/BulkGoodsInterface`) and `Service/FeeProvider.php`
- Config: `bulk_goods/general/is_enabled` (default `0`), `label` (`Bulk Goods Fee`), `fee` (`0`), `is_free_shipping` (`0`); all store scope
- DB: product attribute `is_bulk_good` (int boolean, global, group General; `Setup/InstallData.php`), loaded on quote items via `etc/catalog_attributes.xml`; columns `bulk_goods_fee` decimal(12,4) on `quote`, `sales_order`, `sales_invoice`, `sales_creditmemo` (`Setup/InstallSchema.php`)
- Logic:
  - fee applies once when any visible quote item's product has `is_bulk_good`; with `is_free_shipping` it is 0 when a shipping method is set and the shipping amount is 0
  - only on the shipping address of non-virtual quotes that already have an ID
  - the total also runs when the fee is now 0 but `quote.bulk_goods_fee` still holds one, so a stale stored fee is reset (LED-2462)
  - the fee is registered as an associated taxable with the shipping tax class and `price_includes_tax = 0`, so Magento's tax collector adds its tax; with `tax/calculation/shipping_includes_tax` the configured fee is first converted to net
  - `quote.bulk_goods_fee` / `base_bulk_goods_fee` hold the gross amount; `fetch()` shows gross or net depending on `tax/cart_display/subtotal`
  - `getBaseTaxAmount()` returns 0 when the shipping address has no applied taxes (EU customers with a valid VAT ID), unless `$force`
- Gotchas:
  - `setBaseTotalAmount()` gets the converted amount and `setTotalAmount()` the base amount (swapped); harmless only while base and display currency are the same
  - the net/gross conversion uses the store's default tax rate (`getCalculatedRate()` with no customer), not the customer's address
  - the `is_bulk_good` attribute and all columns come from legacy `InstallData` / `InstallSchema`; the module has no `db_schema.xml`

### 2. Fee on order, invoice and credit memo

- Entry: `Observer/AddFeeToOrder.php` on `sales_model_service_quote_submit_before` (global); `Model/Total/Invoice/BulkGoods.php` and `Model/Total/Creditmemo/BulkGoods.php` (`etc/sales.xml`, sort_order 160)
- Logic:
  - the observer copies the quote's gross fee to `sales_order.bulk_goods_fee` (not gated by `is_enabled`)
  - invoice and credit memo store the order's gross fee and add `getOrderFeeExclTax()` to their grand totals (the net fee, or the full fee when the order has no tax)
- Gotchas:
  - every invoice and every credit memo adds the full fee again; partial invoices or refunds count it more than once
  - `testBulkGoodsFeeIsNotReducedForInvoice` pins that the invoice keeps the full order fee

### 3. Fee display (cart, checkout, emails, customer account, admin)

- Entry:
  - cart: `view/frontend/layout/checkout_cart_index.xml`, `js/view/checkout/cart/totals/bulk_goods_fee.js`; checkout sidebar: `view/frontend/layout/checkout_index_index.xml`, `js/view/checkout/summary/bulk_goods_fee.js`; both read the `bulk_goods_fee` totals segment, title from `Model/BulkGoodsConfigProvider.php` (`etc/frontend/di.xml`)
  - order emails: `Block/Order/Total/Email/BulkGoodsFee.php` in `view/frontend/layout/sales_email_order_items.xml`
  - `Plugin/Sales/Block/Order/Totals/AddFeeInCustomerArea.php`, around `\Magento\Sales\Block\Order\Totals::getTotals()`, `etc/di.xml` (global, no sortOrder); also inherited by admin and invoice/credit memo totals blocks that extend it
- Logic:
  - zero fee hides the row (LED-2421)
  - email and order totals show the stored gross fee when subtotals are displayed incl. tax, otherwise the configured `fee` value
- Gotchas:
  - the net value shown is the current config `fee`, not the amount charged on the order; changing the config changes old orders' display
  - the checkout layout also replaces the item subtotal component with `Magento_Tax/js/view/checkout/summary/item/details/subtotal`

### 4. Fee in payment line items

- Entry: `Observer/AddFeeAsCustomItem.php` on `payment_cart_collect_items_and_amounts` (global); `Plugin/Payone/Core/Model/Api/Invoice/AddBulkGoodsFee.php`, before `\Payone\Core\Model\Api\Invoice::addProductInfo()` (global)
- Logic:
  - PayPal (and other `\Magento\Payment\Model\Cart` users) get a custom item with the fee from the totals; for PayPal Express it falls back to the quote's stored fee
  - Payone gets a cloned order with an extra item (SKU and name `bulk_goods_fee`, DOG-555), gross when the order has tax
- Gotchas:
  - the Payone plugin passes an order where `BulkGoods::getBaseAmount()` expects a quote; it works only because orders also have `getAllVisibleItems()` and `getShippingAddress()`
  - the Payone plugin applies only when Payone is installed; it is not in the module sequence

### 5. Order extension attribute

- Entry: `Plugin/Sales/Api/OrderRepositoryInterface/AddFeeToOrderRepository.php`, after `get()` / `getList()`, `etc/di.xml` (global)
- Logic:
  - exposes `sales_order.bulk_goods_fee` (gross) as extension attribute `bulk_goods_fee` (`etc/extension_attributes.xml`) for REST and integrations

## Dead code

- `view/adminhtml/sales_order_view.xml`, `sales_order_invoice_view.xml`, `sales_order_creditmemo_view.xml` sit outside `view/adminhtml/layout/`, so Magento never loads them; their blocks `Block/Adminhtml/Sales/Total/{Order,Invoice,Creditmemo}/BulkGoods.php` are unused (no other reference found in `vendor/creativestyle` or `app/code`). The admin still shows the fee through the inherited `AddFeeInCustomerArea` plugin. The invoice and credit memo blocks also read `base_bulk_goods_fee`, which is never set there
- `Model/Total/Invoice/BulkGoodsTax.php`, `Model/Total/Creditmemo/BulkGoodsTax.php`: not registered in `etc/sales.xml`; no `bulk_goods_tax` column exists
- `Model/Total/Quote/AbstractTotal.php`: `PAYPAL_METHOD_CODE`, `$paypalActionNames` and the injected request are unused; `getBaseTaxAmount()` there has no caller
- `BulkGoodsConfigProvider` sends `bulk_goods_fee` to `checkoutConfig`; the JS reads only `bulk_goods_title`

## Known inaccuracies

- `etc/module.xml` sequences only `Magento_Sales`, although Quote, Tax, Checkout, Catalog and Paypal classes are used
- legacy `Setup/InstallData.php` / `InstallSchema.php` instead of declarative schema and data patches
- the cart and checkout layouts hard-code the title `Bulk Goods Fee`; the JS shows the configured label instead

## Tests

- `Test/Integration/Model/BulkGoodsTest.php`: net fee on orders with shipping prices incl./excl. tax, invoice keeps the order fee
- `Test/Integration/Observer/AddBulkGoodsFeeToOrderTest.php`: no fee when disabled, fee on order incl./excl. tax
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-bulk-goods/Test/` (run as in `mgs-cli`)
- Not covered: free shipping rule, credit memo, PayPal/Payone line items, display blocks, multi-currency
