### Необходимо
- Чтение и генерация новых категорий для рецептов.
- Предопределение отдельных рецептов в нужную категорию.
---

### Референс
**Категории** [(Вики)](https://github.com/emilyploszaj/emi/wiki/Recipe-Category-Properties)  
При первом запуске EMI создает **json-файл** с описанием категорий в `assets/emi/category/properties/emi.json`  
Внутри этого файла можно настраивать параметры отдельных категорий: менять их иконку, место в списке и сортировку рецептов.  

```
  "minecraft:campfire_cooking": {
    "order": 4
  },
  "minecraft:stonecutting": {
    "order": 5
  },
  "minecraft:smithing": {
    "order": 6
  },
```