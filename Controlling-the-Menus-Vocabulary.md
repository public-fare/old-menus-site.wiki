This page documents the development of a controlled vocabulary to organize data from digitized historic menus.

*This document is a DRAFT* 

#### How this vocabulary will be used

Original data value --> minor normalization/correction --> application of 1 or more terms from controlled vocabulary

#### Top-level Facets (skos:Concept)
- **[Foods](#foods)**
- **[Non-Food Products](#nonfoods)**
- **[Agents](#agents)**
- **Places**
- **Activities**
- **[Brand Names](#brands)** (following AAT)
- **[Menus](#menus)**
- TBD?

<hr/>

**Foods Facet** <a name="foods"></a>
\[NB: This version superseded by https://github.com/public-fare/food-schema/blob/master/food.json \]
- Animals
    - Meat
    - Poultry
    - Seafood
- Plants
    - Vegetables
    - Fruits
    - Grains
- Parts
    - Dairy
    - Eggs
    - Flesh
    - Offal
    - Bones
    - Leaves
    - Roots
    - Seeds
    - Shoots
    - Flowers
- Prepared Foods
    - Appetizers
    - Soups
    - Salads
    - Pastas
    - Sandwiches
    - Sauces and Dressings
    - Pickles, Relishes, and Preserves
    - Stuffing
    - Charcuterie
    - Breads
    - Dessert
        - Confectionery
        - Puddings and Trifles
        - Pastries
- Beverages
    - Alcoholic Beverages
        - Beer
        - Wine
        - Liquor
    - Water
    - Soft Drinks
    - Coffee
    - Tea

**Non-Food Products Facet** <a name="nonfoods"></a>
- Tobacco Products
    - *ex: cigarette*
    - *ex: cigar*

**Agents Facet** <a name="agents"></a>
- Persons
- Families
- Corporate Bodies

**Brand Names Facet** <a name="brands"></a>
- *ex: Veuve Clicquot*

**Menus Facet** <a name="menus"></a>
- Hotel
- Restaurant
- Transit
- Organization (need better label?)
- Individual (need better label?)

***

#### Use Cases

* "Pickled lambs' tongues"
* "Eggs, boiled (2)"
* "Pommery & Greno, Ex Dry Champagne"
* "Haut Sauterne, White, Bordeaux"

#### References
- [AGROVOC](http://aims.fao.org/standards/agrovoc)
- FSTA Thesaurus, Eighth Edition. IFIS Publishing, 2007.
- [Art and Architecture Thesaurus Online](http://www.getty.edu/research/tools/vocabularies/aat/about.html)