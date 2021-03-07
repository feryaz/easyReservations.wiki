## Defining Prices

Prices for products can be defined:

1. Including tax
2. Excluding tax

When we say defined including tax, we are referring to the taxes of the store's base country. e.g. A store with base country GB (United Kingdom) would define their prices with their GB rate of 20%.

## Tax Calculations (simplified)

To work out how much tax is applicable to a given price there is a calculation like as follows.

Tax calculations are performed **per line**, not per item. For a tax rate of 20%, the following would be used:

**For tax exclusive prices**
```
Tax = Line Price * 0.2
```
**For tax inclusive prices**
```
Tax = Line Price - Line Price / 1.2
```
Note how the tax is not exactly 20% of the line price when prices include tax already. Doing a regular percentage calculation would essentially be taxing the tax already applied :)

## Showing 0 value taxes

These are hidden by default. To show empty taxes, use the snippet:
```
add_filter( 'easyreservations_order_hide_zero_taxes', '__return_false' );
```

