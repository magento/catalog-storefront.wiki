## Step #1
Create a Simple Product with Customizable Options.
***
### Step #2
Create cartId.

_Example Mutation:_
```
 mutation {
   createEmptyCart
 }
```
_Example Response:_
```
 {
   "data": {
     "createEmptyCart": "dM1ZlCDjKPfNH85CIWU5RJyY8dYuMiwT"
   }
 }
```
***
## Step #3
Add Product with one customizable option to Cart.

_Example Mutation: (edit and left fields only related to your Customizable Option Type)_
```
mutation{
  addProductsToCart(
    cartId: "type your cartId here", 
    cartItems: 
  [
           {
                sku: "type created simple product SKU here"
                quantity: 1
                    selected_options: [
                    	"Dropdown Option UID",
                        "Radio Buttons Option UID",
                        "Checkbox Option UID",
                        "Multiple Select Option 1 UID",
                        "Multiple Select Option 2 UID"
                   ],
                    entered_options: [{
                        uid: "Text Field UID"
                        value: "Text Field Text"
                    },
                      {
                        uid: "Text Area UID"
                        value: "Text Area Text"
                    },
                   {
                        uid: "Date Option UID"
                        value: "2020-09-02 17:16:18"
                    },
                   {
                        uid: "Date&Time Option UID"
                        value: "2020-09-02 17:16:18"
                    },
                   {
                        uid: "Time Option UID"
                        value: "2020-09-02 17:16:18"
                    },
                    ]
            }
  ]
  ) {
    cart
    {
      id
      items
      {
        id
        quantity
        product
        {
          id
          name
        }
      }
    }
    user_errors
    {
      message
      code
    }
  }
}
```
***
## Step #4
Expected Result - product with selected customizable option is added to Cart.

_Exemple Response:_
***
## Consider The Following
### Available Customizable Option Types:

**Selectable Types:** _(need just UID)_
* Drop-down
* Radio Buttons
* Checkbox
* Multiple Select

**Enterable Types:** _(need UID and value)_
* Text Field
* Text Area
* File
* Date
* Date & Time
* Time

### Required Customizable Options
The product shouldn't be added to the cart until all required customizable options are selected or entered.

_Error Message Example:_ 
```
      "user_errors": [
        {
          "message": "The product's required option(s) weren't entered. Make sure the options are entered and try again.",
          "code": "UNDEFINED"
        }
      ]
```
### Multiple Select Option Type
Several UID could be specified at one time