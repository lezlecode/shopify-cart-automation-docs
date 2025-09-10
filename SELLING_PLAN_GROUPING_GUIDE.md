# Selling Plan Grouping Guide

## Overview

The cart automation system now supports grouping cart items by their selling plan information. This allows you to create targeted promotions for subscription products, specific delivery frequencies, or particular selling plan configurations.

## Available Selling Plan Properties

The `selling_plan` property returns an object with:

```javascript
{
  id: 1579647043,                    // Selling plan ID
  name: "Deliver every 3 months",    // Plan name
  recurring_deliveries: true,        // Whether it's a subscription
  is_subscription: true,             // Boolean helper
  frequency: "quarterly",            // Extracted frequency
  option_values: ["Deliver every 3 months"],  // Option values
  option_names: ["Frequency"]        // Option names
}
```

## Grouping Examples

### 1. All Subscription Items
```javascript
{
  name: "SUBSCRIPTION_ITEMS",
  rules: [
    {
      property: "selling_plan",
      operator: "exists",
      value: true
    }
  ]
}
```

### 2. Specific Frequency
```javascript
{
  name: "QUARTERLY_SUBSCRIPTIONS",
  rules: [
    {
      property: "selling_plan",
      operator: "contains",
      value: "quarterly"
    }
  ]
}
```

### 3. One-time vs Subscription
```javascript
// Subscription items
{
  name: "SUBSCRIPTION_ITEMS",
  rules: [
    {
      property: "selling_plan",
      operator: "exists",
      value: true
    }
  ]
}

// One-time items
{
  name: "ONETIME_ITEMS",
  rules: [
    {
      property: "selling_plan",
      operator: "not_exists",
      value: true
    }
  ]
}
```

## Supported Operators

- **`exists`** / **`not_exists`** - Check if selling plan exists
- **`contains`** / **`not_contains`** - Check if selling plan matches criteria
- **`equals`** / **`not_equals`** - Exact match

## Complete Example

```javascript
{
  name: "SUBSCRIPTION_ONLY_PROMOTION",
  currencyMode: "presentment",
  
  groupCriteria: [
    {
      name: "SUBSCRIPTION_ITEMS",
      logic: "AND",
      rules: [
        {
          property: "selling_plan",
          operator: "exists",
          value: true
        }
      ]
    }
  ],
  
  rulesLogic: "AND",
  rules: [
    {
      property: "totalCartAmount",
      operator: "greater_than",
      value: 5000, // $50 minimum
      group: "SUBSCRIPTION_ITEMS"
    }
  ],
  
  actions: [
    {
      type: "add",
      variantId: 40649846456390,
      quantity: 1
    }
  ]
}
```
