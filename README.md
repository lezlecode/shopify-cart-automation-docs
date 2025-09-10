# Shopify Cart Automation

A powerful JavaScript solution for automatically adding or removing products from Shopify carts based on complex conditional logic, customer data, and cart contents.

## 🚀 Key Features

- **Multi-Currency Support**: Works with any Shopify currency setup (auto, base, presentment, specific)
- **Customer-Based Rules**: Target specific customer segments and behaviors
- **Product Grouping**: Create complex product filters and conditions
- **Dynamic Quantities**: Auto-add products with quantities matching cart contents
- **Auto-Remove**: Automatically remove products when conditions are no longer met
- **Quantity Correction**: Ensure exact quantities are maintained
- **Real-time Cart Analysis**: Comprehensive cart data analysis

## 📋 How It Works

The system follows a simple 3-step process:

1. **Create Cart Groups** - Filter cart items based on product or customer conditions
2. **Calculate Variables** - Generate metrics like totals, counts, and customer data
3. **Evaluate Rules** - Check conditions and execute actions (add/remove products)

## 🛠️ Installation

1. Copy `auto_add.js` to your Shopify theme
2. Include it in your theme.liquid file:
   ```liquid
   <script src="{{ 'auto_add.js' | asset_url }}" defer></script>
   ```
3. Configure your rules (see Configuration Guide)
4. Optionally add customer data integration:
   ```liquid
   {% render 'add_customer_info_window_object' %}
   ```
5. Optionally add enhanced collections support:
   ```liquid
   {% render 'enhanced_product_collections' %}
   ```

## ⚙️ Basic Configuration

```javascript
const dollarLabsConfigs = [
  {
    name: "VIP_PROMOTION",
    currencyMode: "auto", // auto, base, presentment, or specific
    
    groupCriteria: [
      {
        name: "VIP_CUSTOMERS",
        logic: "AND",
        rules: [
          { property: "customer.tags", operator: "contains", value: "VIP" }
        ]
      }
    ],
    
    rulesLogic: "AND",
    rules: [
      { property: "totalCartAmount", operator: "greater_than", value: 5000, group: "VIP_CUSTOMERS" }
    ],
    
    actions: [
      { type: "add", variantId: 40649846456384, quantity: 1, auto_remove: true }
    ]
  }
];
```

## 💡 Key Features Explained

### Currency Modes
- **Auto**: Adapts to customer's viewing currency
- **Base**: Always uses store's base currency
- **Presentment**: Uses customer's display currency
- **Specific**: Forces a specific currency (e.g., USD only)

### Advanced Features
- **Auto Remove**: Products are removed when conditions are no longer met
- **Quantity Correction**: Maintains exact quantities (adds/removes as needed)
- **Dynamic Quantities**: Match quantities to cart contents using `"quantitySum"`

### Available Properties
- **Cart**: `totalCartAmount`, `lineCount`, `quantitySum`, `uniqueProductCount`
- **Customer**: `customer.tags`, `customer.total_spent`, `isVip`, `hasAccount`
- **Product**: `product_type`, `vendor`, `collections`, `price`, `sku`

## 📚 Documentation

- **[Configuration Guide](CONFIGURATION_GUIDE.md)** - Comprehensive setup examples
- **[Selling Plan Guide](SELLING_PLAN_GROUPING_GUIDE.md)** - Subscription product automation
- **[Test Configurations](TEST_CONFIGURATIONS.js)** - 18 real-world examples

## 🧪 Testing

The project includes 18 comprehensive test configurations covering:
- Multi-currency scenarios
- Customer segmentation
- Product grouping
- Auto-remove functionality
- Quantity management
- Subscription products

Load test configurations:
```javascript
// In browser console
window.dollarLabsConfigs = [dollarLabsConfigs[0]]; // Load first test
window.cartAutomation.evaluateCart(); // Test current cart
```

## 🎯 Use Cases

- **Loyalty Programs**: Reward VIP customers automatically
- **Free Shipping**: Add shipping products at thresholds
- **Bundle Deals**: Auto-include complementary products
- **Gift Promotions**: Add free gifts based on spend/products
- **Subscription Bonuses**: Special offers for subscription customers
- **Cart Optimization**: Encourage larger purchases

## 🔧 File Structure

### Core Files
- `auto_add.js` - Main automation script
- `TEST_CONFIGURATIONS.js` - Test configurations and examples

### Documentation
- `README.md` - This overview
- `CONFIGURATION_GUIDE.md` - Detailed configuration guide
- `SELLING_PLAN_GROUPING_GUIDE.md` - Subscription product guide
- `TEST_SUMMARY.md` - Test scenarios summary

### Optional Integration Files
- `add_customer_info_window_object.liquid` - Customer data integration
- `enhanced_product_collections.liquid` - Enhanced collection matching

## 📞 Support

For implementation questions, refer to:
1. Configuration Guide for detailed examples
2. Test Configurations for real-world scenarios
3. Browser console for debugging (use `window.cartAutomation.evaluateCart()`)

This solution provides a complete framework for Shopify cart automation with extensive customization options and comprehensive testing.