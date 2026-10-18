```python
def total_quantity(stock, requested_item)
# Stock is a list of two-item tuples - items name / item quantity
stock = [("Bread", 25), ("Fish", 3)]

# requested item would be a string - an item name to look for
requested_item = "Bread"
```


return the total quantity for all the tuples that have the correct item name

I went with accessing values in a tuple using indexing then went for unpacking tuples to open my mind to it

```python
def total_quantity(stock, requested_item):
    stock_item_quantity = 0
    # for stock_item in stock:
        # if stock_item[0] == requested_item:
            # stock_item_quantity += stock_item[1]

    for item_name, quantity in stock:
        if item_name == requested_item:
            stock_item_quantity += quantity
            
    return stock_item_quantity
```