---
type: database
---
```database
{
  "properties": [
    {
      "name": "Status",
      "type": "status",
      "options": [
        {
          "name": "Not started",
          "color": "gray"
        },
        {
          "name": "In progress",
          "color": "blue"
        },
        {
          "name": "Done",
          "color": "green"
        }
      ]
    },
    {
      "name": "Tags",
      "type": "multi_select",
      "options": []
    },
    {
      "name": "Date",
      "type": "date"
    }
  ],
  "views": [
    {
      "id": "ug7kt0z",
      "name": "Calendar",
      "type": "calendar",
      "dateProperty": "Date"
    }
  ]
}
```
