
### Domain Overview

Magento allows customizing a product before adding the product to the cart.
Customization happens through the customizable options defined by the merchant.
Options can represent customization, other products, digital goods so on.

All Magento product types represented through the options.

### Definition

* **ProductOption** - represents a product characteristic which allows editing before adding to cart.
ProductOption has to have a label, information on how option values should be displayed,
and is this option mandatory.  
* **ProductOptionValue**s - belong to a particular option as to a group and represent selections which allowed by the option.
Option value could by display label, also one or may values could be pre-selected.  
* **ProductVariant** - represent the final selection of one or multiple option values that will characterize the customized product in a shopping cart.
Depends on the business scenario, a particular product variant could be linked with an existing product,
with a price, or an inventory record, or no be linked to any.
Even with no entities associated with the variant, it still has great value for a catalog because the presence of the variant says that such composition of options and their values described by the variant makes sense so that it can be purchased.

![](https://app.lucidchart.com/publicSegments/view/eed59f85-7d04-46ac-9d7e-eaa77073017e/image.png)

The application distinguishes two approaches to manage options:

**Approach 1, "One to many"**: Multiple options selections lead a shopper to a selection of the single variation.

Example: configurable products
![](https://app.lucidchart.com/publicSegments/view/26cd0b67-13c1-44e4-8b61-cada36c67010/image.png)

**Approach 2, "One to one"**: The selection of multiple options leads to multiple product variants.

Examples: bundle product, customizable product, downloadable products.
![](https://app.lucidchart.com/publicSegments/view/fea3f950-6f2f-4e46-90e4-f8ee4b6877f7/image.png)
Both of approaches could be used together.

Example: configurable product with customizable option.

### Options and Variants Data Objects
Even though variants can be associated with prices and inventories,
options/variants do not responsible for managing these external data.
As a result, we can design options/variants schema minimalistic.
```proto
syntax = "proto3";

message Product {
    repeated ProductOption options = 100;
}

message ProductOptionValue {
    string id = 1;
    string label = 2;
    string sortOrder = 3;
    string isDefault = 4;
}

message ProductOption {
    string id = 1;
    string label = 2;
    string sortOrder = 3;
    string isRequired = 4;
    string renderType = 6;
    repeated ProductOptionValue values = 5;
}

message ProductVariant {
    repeated string optionValueId = 1;
    string id = 2;
}
```

### Explaining data and operations through the pseudo SQL

To explain data and operations, 
Lets review pseudo SQL schema, which describes the picture above.
This is not the instruction for implementation and mostly purposed to show data and structures we have in the domain.

Tables `products`, `product_options`, `product_option_values`, `product_variant` represents visionary catalog domain entities. 
```sql
create table products (
    object_id char(36) not null,
    name varchar(128) not null,
    primary key (object_id)
);
```
`products` stores registry of products.
```sql
create table product_options (
    option_id char(36) not null,
    object_id char(36) not null,
    label varchar(64),
    sort_order smallint,
    is_required tinyint not null default 0,
    render_type enum('checkbox', 'radiobutton', 'select', 'multiselect'),
    primary key (option_id)
);

alter table product_options
    add foreign key fk_product_options_object_id (object_id) references products(object_id);
```
`product_options`  - represents registry of characteristics that allows customization,
                     for instance, for apparel items, it could be "Color" and "Size".  
```sql
create table product_option_values (
    value_id char(36) not null,
    option_id char(36) not null,
    label varchar(64) not null,
    sort_order smallint,
    is_default tinyint,
    primary key (value_id)
);

alter table product_option_values
    add foreign key fk_product_options_product_id (option_id) references product_options(option_id);
```
`product_option_values` - actual values that could be used to customize products, categorized by options.


```sql
create table product_variants (
    value_id char(36) not null,
    object_id char(36) not null,
    primary key (value_id, object_id)
);

alter table product_variants
    add foreign key fk_product_variants_value_id (value_id) references product_option_values(value_id);
```

`product_variants` - Correlation between option values and variants, by using this correlation, we can say which of option combination is real.

The following script models data from the picture above.
```sql
insert into products (object_id, name) values ('70d50498-d08a-11ea-98bc-04d3b088d4c5', 'T-Shirt');
insert into product_options (option_id, object_id, label, sort_order, is_required, render_type)
values
       ('a00eb6db-d08a-11ea-98bc-04d3b088d4c5', '70d50498-d08a-11ea-98bc-04d3b088d4c5', 'Color', 0, 1, 'select'),
       ('bfe97b47-d08a-11ea-98bc-04d3b088d4c5', '70d50498-d08a-11ea-98bc-04d3b088d4c5', 'Size', 1, 1, 'select')
;
insert into product_option_values (value_id, option_id, label, sort_order, is_default)
values
       ('fe8ae04e-d08a-11ea-98bc-04d3b088d4c5', 'a00eb6db-d08a-11ea-98bc-04d3b088d4c5', 'Red', 0, 0),
       ('21fb76fb-d08b-11ea-98bc-04d3b088d4c5', 'a00eb6db-d08a-11ea-98bc-04d3b088d4c5', 'Green', 0, 0),
       ('3732cbe8-d08b-11ea-98bc-04d3b088d4c5', 'bfe97b47-d08a-11ea-98bc-04d3b088d4c5', 'L', 0, 0),
       ('4759ae84-d08b-11ea-98bc-04d3b088d4c5', 'bfe97b47-d08a-11ea-98bc-04d3b088d4c5', 'M', 0, 0)
;
insert into product_variant (value_id, object_id)
values
       ('fe8ae04e-d08a-11ea-98bc-04d3b088d4c5', 'de5ff65a-d08b-11ea-98bc-04d3b088d4c5'),
       ('3732cbe8-d08b-11ea-98bc-04d3b088d4c5', 'de5ff65a-d08b-11ea-98bc-04d3b088d4c5'),
       ('fe8ae04e-d08a-11ea-98bc-04d3b088d4c5', '1bdcc033-d08c-11ea-98bc-04d3b088d4c5'),
       ('4759ae84-d08b-11ea-98bc-04d3b088d4c5', '1bdcc033-d08c-11ea-98bc-04d3b088d4c5'),
       ('21fb76fb-d08b-11ea-98bc-04d3b088d4c5', '310c866c-d08c-11ea-98bc-04d3b088d4c5'),
       ('4759ae84-d08b-11ea-98bc-04d3b088d4c5', '310c866c-d08c-11ea-98bc-04d3b088d4c5');
```