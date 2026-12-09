# Order Management System

A JavaScript script that models inventory and order processing. It checks stock before filling an order, applies each product's discount, updates stock levels, and prints inventory reports. It runs in the console and has no web interface.

## What It Does

- Keeps an inventory of products (SKU, price, stock, discount rate)
- Looks up products by SKU
- Processes orders: rejects an order if a SKU does not exist or stock is short (and reports by how many units), otherwise applies discounts, deducts stock, and totals the order
- Reports remaining stock, total inventory value, low-stock items (50 units or fewer), a price list, and inventory sorted by stock

## Skills Used

- **JavaScript (ES6+)** - functions, objects, template literals
- **Array methods** - `find`, `filter`, `map`, `reduce`, `sort`, `forEach`
- **Business logic** - stock validation, discount pricing, inventory valuation
- **Node.js** - running JavaScript outside the browser

## How to Run

```bash
git clone https://github.com/Asce260901/order-management-system.git
cd order-management-system
node cc_3b.js
```

You can also open `index.html` in a browser and view the output in the developer console (F12).

## Author

Alejandro Martinez  
Business Analytics & Information Systems | University of South Florida  
GitHub: [Asce260901](https://github.com/Asce260901)
