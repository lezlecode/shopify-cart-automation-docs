# Complete Configuration Guide

## Table of Contents
- [Basic Configuration](#basic-configuration)
- [Currency Modes](#currency-modes)
- [Group Criteria](#group-criteria)
- [Properties Reference](#properties-reference)
- [Customer Integration](#customer-integration)
- [Enhanced Collections](#enhanced-collections)
- [Examples](#examples)

## Basic Configuration

Every configuration follows the same 3-step structure:

```javascript
const dollarLabsConfigs = [
  {
    name: "CONFIG_NAME",
    currencyMode: "auto", // optional: auto, base, presentment, specific
    
    // Step 1: Create cart groups (optional)
    groupCriteria: [
      {
        name: "GROUP_NAME",
        logic: "AND", // or "OR"
        rules: [
          { property: "property_name", operator: "operator", value: "value" }
        ]
      }
    ],
    
    // Step 2: Rules are automatically evaluated using derived variables
    rulesLogic: "AND", // or "OR"
    rules: [
      { property: "derived_variable", operator: "operator", value: number, group: "GROUP_NAME" }
    ],
    
    // Step 3: Actions to execute
    actions: [
      { type: "add", variantId: 12345, quantity: 1, auto_remove: false }
    ]
  }
];
```

## Currency Modes

### Auto Mode (Default)
Automatically adapts to the currency the customer is viewing:
```javascript
{
  currencyMode: "auto", // or omit this line
  rules: [
    { property: "totalCartAmount", operator: "greater_than", value: 5000 }
    // $50 when viewing in USD, ₹50 when viewing in INR
  ]
}
```

### Base Currency Mode
Forces all calculations to use the store's base currency:
```javascript
{
  currencyMode: "base",
  rules: [
    { property: "totalCartAmount", operator: "greater_than", value: 500000 }
    // Always ₹5000 in base currency (INR), regardless of display currency
  ]
}
```

### Presentment Currency Mode
Uses the currency the customer is currently viewing:
```javascript
{
  currencyMode: "presentment",
  rules: [
    { property: "totalCartAmount", operator: "greater_than", value: 5000 }
    // $50 if viewing in USD, ₹50 if viewing in INR
  ]
}
```

### Specific Currency Mode
Forces calculations to a specific currency:
```javascript
{
  currencyMode: "specific",
  specificCurrency: "USD",
  rules: [
    { property: "totalCartAmount", operator: "greater_than", value: 5000 }
    // Always $50 USD, converted from any display/base currency
  ]
}
```

## Group Criteria

### Available Operators
- **Equality**: `equals`, `not_equals`
- **Containment**: `contains`, `not_contains`
- **Comparison**: `greater_than`, `less_than`, `greater_than_or_equal`, `less_than_or_equal`

### Product Properties
```javascript
{
  name: "SNOWBOARDS",
  rules: [
    { property: "product_type", operator: "equals", value: "snowboard" },
    { property: "vendor", operator: "contains", value: "Nike" },
    { property: "price", operator: "greater_than", value: 10000 }, // $100 in cents
    { property: "collections", operator: "contains", value: "sale" },
    { property: "sku", operator: "equals", value: "SKU123" },
    { property: "handle", operator: "contains", value: "premium" }
  ]
}
```

### Customer Properties
```javascript
{
  name: "VIP_CUSTOMERS",
  rules: [
    { property: "customer.tags", operator: "contains", value: "VIP" },
    { property: "customer.total_spent", operator: "greater_than", value: 100000 },
    { property: "customer.orders_count", operator: "greater_than", value: 5 },
    { property: "customer.email", operator: "contains", value: "@vip.com" }
  ]
}
```

## Properties Reference

### Cart Item Properties
#### Basic Properties
- `id` - Line item ID
- `variant_id` - Product variant ID  
- `product_id` - Product ID
- `quantity` - Item quantity
- `sku` - Stock keeping unit
- `vendor` - Product vendor
- `product_type` - Product type
- `product_title` - Product name
- `handle` - Product URL handle

#### Price Properties
- `price` - Unit price (cents)
- `original_price` - Original unit price (cents)
- `final_price` - Final unit price after discounts (cents)
- `line_price` - Total line price (cents)
- `original_line_price` - Original total line price (cents)
- `final_line_price` - Final total line price after discounts (cents)
- `total_discount` - Total discount amount (cents)

#### Special Properties
- `collections` - Product collections (requires enhanced_product_collections.liquid)
- `customer.*` - Customer properties (requires add_customer_info_window_object.liquid)

### Derived Variables
Automatically calculated for each group:

#### Cart Totals
- `totalCartAmount` - Sum of line_price (with discounts)
- `subtotalCartAmount` - Sum of original_line_price (before discounts)
- `finalCartAmount` - Sum of final_line_price
- `discountAmount` - Total discount amount

#### Counts
- `lineCount` - Number of line items
- `quantitySum` - Total quantity of all items
- `uniqueProductCount` - Number of unique products
- `uniqueVariantCount` - Number of unique variants

#### Customer Variables (when customer data available)
- `totalLifetimeSpent` - Customer's total spent (converted to rule currency)
- `orderCount` - Number of orders
- `averageOrderValue` - Average order value
- `isVip` - Boolean: has "VIP" tag
- `hasAccount` - Boolean: customer is logged in
- `daysSinceLastOrder` - Days since last order

## Customer Integration

### Setup
Add to your `theme.liquid`:
```liquid
{% render 'add_customer_info_window_object' %}
```

### Available Customer Properties
```javascript
// Direct customer properties
customer.id, customer.email, customer.first_name, customer.last_name
customer.tags, customer.total_spent, customer.orders_count
customer.accepts_marketing, customer.tax_exempt

// Derived variables (automatically calculated)
totalLifetimeSpent, orderCount, averageOrderValue
isVip, hasAccount, acceptsMarketing, daysSinceLastOrder
```

### Customer Rules Examples
```javascript
{
  name: "LOYAL_CUSTOMERS",
  rules: [
    { property: "customer.orders_count", operator: "greater_than", value: 10 },
    { property: "customer.tags", operator: "contains", value: "loyal" }
  ]
}
```

## Enhanced Collections

### Setup
Add to your product forms:
```liquid
{% render 'enhanced_product_collections' %}
```

### Benefits
- Match by collection handle: `hydrogen`
- Match by collection title: `Hydrogen`
- Case-insensitive matching
- More flexible rule creation

### Usage
```javascript
{
  name: "HYDROGEN_COLLECTION",
  rules: [
    { property: "collections", operator: "contains", value: "hydrogen" },
    // Matches both handle "hydrogen" and title "Hydrogen"
  ]
}
```

## Action Features

### Auto Remove
When `auto_remove: true` is set on an "add" action, the product will be automatically removed from the cart if the configuration rules no longer evaluate to true.

```javascript
{
  name: "AUTO_REMOVE_DEMO",
  rules: [
    { property: "totalCartAmount", operator: "greater_than", value: 10000 } // $100
  ],
  actions: [
    {
      type: "add",
      variantId: 40649846456384,
      quantity: 1,
      auto_remove: true // Will remove this product if cart total drops below $100
    }
  ]
}
```

### Quantity Correction
The script automatically ensures that the exact quantity specified in the action is maintained in the cart:

- If the product exists with **more** quantity than specified, it will reduce to the specified amount
- If the product exists with **less** quantity than specified, it will add more to reach the specified amount
- If the product doesn't exist, it will add the specified quantity

```javascript
{
  name: "QUANTITY_CORRECTION_DEMO", 
  rules: [
    { property: "totalCartAmount", operator: "greater_than", value: 15000 } // $150
  ],
  actions: [
    {
      type: "add",
      variantId: 40558578008128,
      quantity: 2 // Will always ensure exactly 2 units are in cart
    }
  ]
}
```

### Combined Features
You can use both features together:

```javascript
{
  name: "COMBINED_FEATURES_DEMO",
  rules: [
    { property: "isVip", operator: "equals", value: true }
  ],
  actions: [
    {
      type: "add",
      variantId: 40558578499648,
      quantity: 3, // Exactly 3 units
      auto_remove: true // Remove if customer is no longer VIP
    }
  ]
}
```

## Examples

For comprehensive examples, see `TEST_CONFIGURATIONS.js` which contains 18 complete test configurations including auto_remove and quantity correction demos.

### Basic VIP Promotion
```javascript
{
  name: "VIP_FREE_SHIPPING",
  groupCriteria: [
    {
      name: "VIP_CUSTOMERS",
      rules: [
        { property: "customer.tags", operator: "contains", value: "VIP" }
      ]
    }
  ],
  rules: [
    { property: "totalCartAmount", operator: "greater_than", value: 5000, group: "VIP_CUSTOMERS" }
  ],
  actions: [
    { type: "add", variantId: 40649846456384, quantity: 1 } // Free shipping product
  ]
}
```

### Bulk Purchase Incentive
```javascript
{
  name: "BULK_DISCOUNT",
  currencyMode: "base", // Use store base currency
  rules: [
    { property: "quantitySum", operator: "greater_than", value: 5, group: "All" },
    { property: "totalCartAmount", operator: "greater_than", value: 500000, group: "All" }
  ],
  actions: [
    { type: "add", variantId: 12345678, quantity: 1 }
  ]
}
```

### Multi-Group Complex Rules
```javascript
{
  name: "SNOWBOARD_BUNDLE",
  groupCriteria: [
    {
      name: "SNOWBOARDS",
      rules: [
        { property: "product_type", operator: "equals", value: "snowboard" }
      ]
    },
    {
      name: "ACCESSORIES", 
      rules: [
        { property: "product_type", operator: "equals", value: "accessory" }
      ]
    }
  ],
  rulesLogic: "AND",
  rules: [
    { property: "uniqueProductCount", operator: "greater_than", value: 1, group: "SNOWBOARDS" },
    { property: "totalCartAmount", operator: "greater_than", value: 20000, group: "ACCESSORIES" }
  ],
  actions: [
    { type: "add", variantId: 87654321, quantity: 1 }
  ]
}
```

## Debugging

### Console Commands
```javascript
// Test current cart
window.cartAutomation.evaluateCart();

// Check currency setup
console.log(window.cartAutomation.currencyUtils);

// View customer data
console.log(window.dollarLabsCustomerData);
```

### Common Issues
1. **Rules not triggering**: Check currency mode and value formats
2. **Customer data missing**: Ensure customer snippet is included and user is logged in
3. **Collection matching fails**: Verify enhanced collections snippet is added
4. **Currency conversion errors**: Check browser console for detailed logs
