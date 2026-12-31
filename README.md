# Flat Rate Shipping Per Product for Magento 2

Flat Rate Shipping Per Product adds a shipping method to Magento 2 that charges a flat rate set on each product. You choose whether the cart pays the sum of the product rates or a single rate per order.

This repository holds the documentation and screenshots only. The extension is a commercial product from M-Connect Media and its code is not published here.

- Product page: https://www.mconnectmedia.com/flat-rate-shipping-per-product-magento2.html
- User guide blog post: https://www.mconnectmedia.com/blog/magento-2-flat-rate-shipping-per-product/
- Package name: `mconnectsolutions/customflatrate`
- Module name: `Mconnect_Customflatrate`
- Current version: 2.5.1

![Flat Rate Per Product in the cart shipping estimate](docs/05-cart-estimate.png)

## What it does

- Adds a "Flat Rate" field to every product, in the "M-Connect Custom Shipping" section of the product edit page.
- Adds a shipping method that uses those rates at checkout, in the cart shipping estimate and in admin order creation.
- Per Product mode: adds up the rate of each product in the cart. With Multiply Qty on, the rate is multiplied by the quantity of that product.
- Per Order mode: charges one rate per order, either the highest (Max) or the lowest (Min) product rate in the cart.
- Default rate: products with an empty Flat Rate field can use a default rate from the settings.
- Free shipping above a cart subtotal that you set.
- Handling fee added once per order.
- Ship to all countries or to the countries you pick, with an optional message when the method is not available.
- Respects cart price rules that give free shipping to matching items.

The extension adds one product attribute (`shipping_rate`) and no database tables. It makes no outside calls and has no license key step.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.4 to 2.4.9.
- PHP 7.4 and 8.1 to 8.5, as supported by your Magento version.

## Installation

Take a backup of your code and database first.

### Option 1: Adobe Commerce Marketplace (Composer)

1. Buy the extension on the Adobe Commerce Marketplace with the account that holds your store's access keys.
2. Make sure `auth.json` in your Magento root has those Marketplace keys for `repo.magento.com`.
3. In the Magento root, run:

```
bin/magento maintenance:enable
composer require mconnectsolutions/customflatrate
bin/magento module:enable Mconnect_Customflatrate
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
bin/magento maintenance:disable
```

Skip `setup:di:compile` if the store runs in developer mode. The extension has no storefront files, so it does not need a static content deploy.

### Option 2: Zip file from mconnectmedia.com

1. Buy the extension on the [product page](https://www.mconnectmedia.com/flat-rate-shipping-per-product-magento2.html) and download the zip from My Account > My Downloadable Products.
2. Create the folder `app/code/Mconnect/Customflatrate` in your Magento root.
3. Unzip the file into that folder, so that `registration.php` and `composer.json` sit directly in `app/code/Mconnect/Customflatrate`.
4. In the Magento root, run:

```
bin/magento maintenance:enable
bin/magento module:enable Mconnect_Customflatrate
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:flush
bin/magento maintenance:disable
```

### Check the install

```
bin/magento module:status Mconnect_Customflatrate
```

The answer should be "Module is enabled".

![Module status](docs/01-module-status.png)

### Upgrading from an older version

Older releases were copied into `app/code/Mconnect/Customflatrate`. For a zip upgrade, replace that folder with the new files. For a Marketplace install, remove that folder before you run `composer require`. The Flat Rate attribute and the rates saved on your products stay as they are.

There are no license key fields since version 2.5.0, and the old Licence Key and Serial Key values in the database are ignored. A saved "Show Method if Not Applicable" value is moved to the new setting during `setup:upgrade`.

Older zip releases also copied files to `lib/internal/Mconnect`. Other older M-Connect Media extensions may use the same folder, so leave it in place unless you know that no other extension from us is installed from a zip.

## Configuration

Go to **Stores > Configuration > Sales > Shipping Methods** and open **M-Connect Media Flat Rate Per Product**. Settings can be saved for the default scope or a website. Title, Method Name and Displayed Error Message can also be set per store view.

![Settings](docs/02-settings.png)

| Setting | Default | What it does |
|---|---|---|
| Enabled | No | Turns the shipping method on or off. It is off after a new installation: set your product rates first, then switch it on. Stores that update keep their setting. |
| Title | Flat Rate Per Product | Carrier name shown at checkout and on the order. |
| Method Name | Standard | Method name shown next to the title. Keep Title and Method Name different from the Magento Flat Rate method ("Flat Rate" / "Fixed") so customers can tell them apart. |
| Type | Per Product | Per Product: sum of the product rates. Per Order: one rate for the whole order. |
| Max / Min | Max | Per Order only. Max charges the highest product rate in the cart, Min the lowest. |
| Display Default Rate | No | Yes: products with an empty Flat Rate field use the default rate. No: they count as 0. |
| Default Product Shipping Cost | empty | The default rate used when Display Default Rate is Yes. |
| Multiply Qty | Yes | Per Product only. Yes: rate x quantity. No: the rate is counted once per cart line. |
| Allow Free Shipping | No | Turns on free shipping above a subtotal. |
| Free Shipping Over Total | empty | Shipping is free when the cart subtotal including tax is greater than this amount. Left empty, it counts as 0 and every order ships free, so always enter an amount. |
| Handling Fee | empty | A fixed amount added once to every order that uses this method. |
| Ship to Applicable Countries | All Allowed Countries | All countries, or only the countries you select in Ship to Specific Countries. |
| Show Method if Not Applicable | No | Yes: when the address is in a country you do not ship to, the method is shown with your message and cannot be chosen. No: the method is hidden. |
| Displayed Error Message | This shipping method is not available. To use this shipping method, please contact us. | The message for the case above. |
| Sort Order | 10 | Position of the method in the list of shipping methods. Lower numbers come first. |

Click **Save Config** when you are done.

![Per Order type with Max / Min](docs/03-type-per-order.png)

## How to use

1. Open **Catalog > Products** and edit a product.
2. Open the **M-Connect Custom Shipping** section, enter the shipping rate in **Flat Rate** and click **Save**.
3. Repeat for the other products that need their own rate.
4. Set the type and the other settings in the configuration above.
5. Add products to the cart and check the price in the cart's Estimate Shipping and Tax box or at checkout.

![Flat Rate field on the product](docs/04-product-flat-rate.png)

The Flat Rate field has a global scope: one value for all websites and store views.

The method and price also show on the order in the admin and in the order email. You can use the method when you create an order in the admin under **Sales > Orders > Create New Order**: click "Get shipping methods and rates".

![Order view in the admin](docs/06-order-view.png)

### Which product's rate is used

| Product type | Rate used |
|---|---|
| Simple | The product's own rate. |
| Configurable | The rate on the configurable product. Child product rates are not used. |
| Bundle | The rate on the bundle product. Option product rates are not added. |
| Grouped | Each product of the group is its own cart line and uses its own rate. |
| Virtual, downloadable | Skipped. They add no shipping. |

### Examples

Products: A with rate 10, B with rate 5. Cart: 2 x A and 1 x B.

| Settings | Shipping |
|---|---|
| Per Product, Multiply Qty Yes | 25 |
| Per Product, Multiply Qty No | 15 |
| Per Order, Max | 10 |
| Per Order, Min | 5 |
| Per Product, Multiply Qty Yes, Handling Fee 2.50 | 27.50 |
| Per Product, cart price rule gives free shipping to A | 5 |

## FAQ

**A product has 0 in Flat Rate but I expected the default rate. Why?**
The default rate replaces an empty field only. A saved 0 means free shipping for that product. Clear the field to use the default rate.

**Does the handling fee apply when the order gets free shipping above the subtotal?**
No. When the subtotal is above the limit, the whole shipping price, handling fee included, is 0.

**Is the free shipping limit compared with the subtotal before or after tax?**
With the base subtotal including tax. With a limit of 100, a subtotal of 100.00 still pays shipping and 100.01 ships free.

**How do cart price rules with free shipping work?**
If a rule sets Free Shipping to "For matching items only", the matching products add 0 in Per Product mode. In Per Order mode the Max / Min choice still looks at every product rate in the cart.

**Can I show the method only in some countries?**
Yes. Set Ship to Applicable Countries to Specific Countries and pick the countries.

**The method does not appear at checkout. What should I check?**
Check that Enabled is Yes for the website, that the shipping address is in a country you ship to, and that the cart has at least one product that is not virtual or downloadable. Then flush the cache.

**Do I need a license key?**
No. There is no license key or activation step, and the extension does not send data to any outside server.

## Uninstall

Marketplace (Composer) install:

```
bin/magento module:disable Mconnect_Customflatrate
composer remove mconnectsolutions/customflatrate
bin/magento setup:upgrade
bin/magento cache:flush
```

Zip install:

```
bin/magento module:disable Mconnect_Customflatrate
```

Then delete the folder `app/code/Mconnect/Customflatrate` and run:

```
bin/magento setup:upgrade
bin/magento cache:flush
```

The Flat Rate product attribute (`shipping_rate`) and the rates saved on your products stay in the catalog, so they are back if you install the extension again. The settings stay in the `core_config_data` table under paths that start with `carriers/mconnectcustomflatrate/`.

## Our other shipping extensions

If this one doesn't fit how you charge for shipping, look at the documentation of the other two:

- [Flat Rate Shipping per Country](https://github.com/mcsventures/magento2-flat-rate-shipping-per-country): a rate for each product that can be different in each country
- [Advance Matrix Rate Shipping](https://github.com/mcsventures/magento2-matrix-rate-shipping): rates from a CSV file, by destination and by weight, price or number of items

A free one that goes with them is [Group Minimum Order](https://github.com/mcsventures/magento2-group-minimum-order), for stores that don't want to ship very small orders to some customer groups.

## Support

Email info@mconnectsolutions.com with your Magento version, PHP version, the extension version and the steps that lead to the problem. Screenshots help.

Our team also offers [Magento module development](https://www.mconnectmedia.com/magento-module-development), [Magento security audits](https://www.mconnectmedia.com/magento-security-audit) and [Magento support](https://www.mconnectmedia.com/magento-support-services).

## License

Flat Rate Shipping Per Product is a commercial extension by M-Connect Media. Buyers get it from the Adobe Commerce Marketplace or from mconnectmedia.com and can use it on their store without a license key. Terms: https://www.mconnectmedia.com/terms-and-conditions. This repository contains documentation and screenshots only, no source code. Copyright (c) M-Connect Media.
