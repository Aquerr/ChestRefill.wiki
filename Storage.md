## Editing chests from the file

The following code snippet below contains a simple refilling chest with **5 items** and **time 180 seconds**.

**You can simply edit this file and the chest will be automatically updated.**

`"items"` node contains a list of all items that are regenerating in the given chest.

`"ItemType"` = item id, which you can easly change as you need

`"Count"` = number of items for the specific itemtype

`"UnsafeDamage"` = variant of the itemtype. 

For example, white wool will ba marked as a `"UnsafeDamage": 0` and green wool will be marked as a `"UnsafeDamage": 5` 😄

`"time"` = time after which the chest will be refilled

```
{
  "chestrefill": {
    "refillable-containers": {
      "(40, 73, 259)|c924daeb-7ca9-4dd1-8b50-b72683d7ee54": {
        "items": [
          {
            "ContentVersion": 1,
            "ItemType": "minecraft:log",
            "Count": 64,
            "UnsafeDamage": 0
          },
          {
            "ContentVersion": 1,
            "ItemType": "minecraft:wool",
            "Count": 64,
            "UnsafeDamage": 2
          },
          {
            "ContentVersion": 1,
            "ItemType": "minecraft:planks",
            "Count": 64,
            "UnsafeDamage": 0
          },
          {
            "ContentVersion": 1,
            "ItemType": "minecraft:gold_ore",
            "Count": 64,
            "UnsafeDamage": 0
          },
          {
            "ContentVersion": 1,
            "ItemType": "minecraft:wool",
            "Count": 64,
            "UnsafeDamage": 0
          }
        ],
        "time": 180
      }
    }
  }
}
```