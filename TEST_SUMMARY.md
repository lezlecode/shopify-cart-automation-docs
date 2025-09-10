# Test Configurations Summary

## 📋 Complete Test Suite in `TEST_CONFIGURATIONS.js`

This file contains **18 comprehensive test configurations** that demonstrate every feature of the cart automation system.

### 🧪 Test Scenarios

1. **VIP_BASIC_PROMOTION** - Basic VIP customer targeting with base currency mode
2. **BULK_PURCHASE_BASE_CURRENCY** - Base currency mode with quantity thresholds
3. **SNOWBOARD_COLLECTION_PROMO** - Product type + collection filtering with presentment currency
4. **MULTI_GROUP_BUNDLE_DEAL** - Complex multi-group logic with specific currency (USD)
5. **CUSTOMER_BEHAVIOR_REWARDS** - Advanced customer behavior analysis
6. **PREMIUM_PRODUCT_BUNDLE** - Price-based filtering and discount logic
7. **SPECIFIC_PRODUCT_PROMO** - SKU and handle-based targeting
8. **GUEST_CUSTOMER_INCENTIVE** - Guest vs logged-in customer differentiation
9. **CUSTOMER_SEGMENT_TARGETING** - B2B customer segmentation
10. **CONDITIONAL_ITEM_REMOVAL** - Item removal based on conditions
11. **AUTO_REMOVE_DEMO** - Auto-remove feature demonstration
12. **QUANTITY_CORRECTION_DEMO** - Quantity correction feature
13. **COMBINED_FEATURES_DEMO** - Auto-remove + quantity correction combined
14. **CART_QUANTITY_MATCH_AUTO_ADD** - Dynamic quantity matching
15. **BUY_X_GET_X_FREE** - Buy X get X free promotion
16. **LOYALTY_QUANTITY_MULTIPLIER** - Customer loyalty with dynamic quantities
17. **SIMPLE_QUANTITY_MATCH** - Basic dynamic quantity test
18. **VARIANT_QUANTITY_DOUBLE_TO_5** - Variant-specific quantity management

### ✅ Features Tested

**Currency Modes:**
- ✅ Auto mode (adapts to display currency)
- ✅ Base mode (store base currency - INR)
- ✅ Presentment mode (customer viewing currency)
- ✅ Specific mode (force USD)

**Group Criteria:**
- ✅ Product properties (type, vendor, price, collections)
- ✅ Customer properties (tags, total_spent, orders_count)
- ✅ Complex AND/OR logic
- ✅ Multiple groups with different criteria

**Operators:**
- ✅ `equals`, `not_equals`
- ✅ `contains`, `not_contains`
- ✅ `greater_than`, `less_than`
- ✅ `greater_than_or_equal`, `less_than_or_equal`

**Derived Variables:**
- ✅ Cart totals (`totalCartAmount`, `subtotalCartAmount`)
- ✅ Counts (`lineCount`, `quantitySum`, `uniqueProductCount`)
- ✅ Customer variables (`isVip`, `hasAccount`, `totalLifetimeSpent`)
- ✅ Advanced metrics (`averageOrderValue`, `daysSinceLastOrder`)

**Actions:**
- ✅ Add products to cart
- ✅ Remove products from cart
- ✅ Auto-remove functionality
- ✅ Quantity correction
- ✅ Dynamic quantities

**Advanced Features:**
- ✅ Enhanced collection matching (handle + title)
- ✅ Guest customer detection
- ✅ B2B customer identification
- ✅ Complex multi-group dependencies
- ✅ Dynamic quantity matching with `"quantitySum"`

### 🎯 Usage

1. Copy configurations from `TEST_CONFIGURATIONS.js`
2. Modify variant IDs to match your products
3. Adjust thresholds and values for your store
4. Test one configuration at a time
5. Use browser console for debugging

### 🔧 Testing Commands

```javascript
// Load test configuration
window.dollarLabsConfigs = [dollarLabsConfigs[0]]; // Test first config

// Evaluate current cart
window.cartAutomation.evaluateCart();

// Check currency setup
console.log(window.cartAutomation.currencyUtils);

// View customer data
console.log(window.dollarLabsCustomerData);
```

### 📊 Coverage Matrix

| Feature | Tests Covering It |
|---------|------------------|
| Currency Modes | Tests 1-4 |
| Customer Targeting | Tests 1, 5, 8-9, 16 |
| Product Grouping | Tests 3, 6-7 |
| Multi-Group Logic | Tests 4, 13 |
| Auto-Remove | Tests 11, 13-16 |
| Quantity Features | Tests 12-18 |
| Guest Handling | Test 8 |
| B2B Features | Test 9 |

This comprehensive test suite ensures your cart automation system works correctly across all scenarios and currency configurations!