### Необходимо
- Чтение и генерация новых категорий для рецептов.
- Предопределение отдельных рецептов в нужную категорию.
---

### ⭕ Категории [(Вики)](https://github.com/emilyploszaj/emi/wiki/Recipe-Category-Properties)
При первом запуске EMI создает **json-файл** с описанием категорий в `assets/emi/category/properties/emi.json`  
Внутри этого файла можно настраивать параметры отдельных категорий: менять их иконку, место в списке и сортировку рецептов.  

```
...
  "minecraft:campfire_cooking": {
    "order": 4
  },

  "emi:world_interaction": {
    "order": 11,
    "sort": "input_then_output"
  },

  "emi:info": {
    "order": 97,
    "icon": {
      "stack": "item:minecraft:knowledge_book"
    }
  }
...
```
---

> Я вижу два способа для удобного создания и настройки категорий:

### Способ 1
Добавление их напрямую в `assets/emi/category/properties/emi.json` с определёнными параметрами, например:  

```
...
  "custom:fishing": {
    "name": "gui.generated.fishing",
    "order": 2,
    "icon": {
      "stack": "item:minecraft:fishing_rod"
    }
  }
...
```
Где ключ "name" будет выступать в качестве названия категории, либо ссылки на локализацию.  

---

### Способ 2
Где нужно будет создавать / мод будет сам генерировать пустой файл по пути `assets/emi/category/properties/custom.json`  
И уже в него мы будем вносить данные о категории, например:

```
...
  "custom:fishing": {
    "name": "gui.custom.fishing",
    "order": 97,
    "icon": {
      "stack": "item:minecraft:knowledge_book"
    }
  }
...
```

либо писать лишь:
```
...
  "fishing": "gui.custom.fishing"
...
```
а дополнительную настройку делать уже в `assets/emi/category/properties/emi.json` 

---

### ⭕ Рецепты [(Вики)](https://github.com/emilyploszaj/emi/wiki/Adding-Recipes)
Чтобы создать новый рецепт, мы должны добавить соответствующий файл в: `assets/emi/recipe/additions/` 

> Certain recipe categories support adding recipes via resource packs. Currently, only emi:world_interaction and emi:info support this. Any json file in assets/emi/recipe/additions/ is parsed as an additional recipe using the name of the type key.

Допустим рецепт для категории `Взаимодействие с миром` лежит в `assets/emi/recipe/additions/world/` и содержит:

```
...
{
  "type": "emi:world_interaction",
  "left": "item:minecraft:torch",
  "right": "item:minecraft:redstone_block",
  "output": "item:minecraft:redstone_torch"
}
...
```

Где `"type": "emi:world_interaction"` это шаблон отображение рецепта, а не категория. (возможно)

---

> Я опять вижу два способа:

### Способ 1
Добавить ключ `"category"`, который будет отображать рецепт в указанной категории.  
Если он не установлен, то рецепт будет отображаться в его типе. `World` в Взаимодействие, `Info` в Инфо.

Т.е кастомный рецепт будет выглядеть так:

```
...
{
  "category": "custom:fishing",
  "type": "emi:world_interaction",
  "left": "item:minecraft:torch",
  "right": "item:minecraft:redstone_block",
  "output": "item:minecraft:redstone_torch"
}
...
```
---

### Способ 2
Определять рецепт в категорию, если он лежит в соответствующей / указанной папке (и последующих под-папках):  
Например кастомная категория `fishing` будет отображаться рецепты из папки `assets/emi/recipe/additions/fishing/` либо, например из: `assets/emi/recipe/additions/fishing/junk/`
Вместе с этим, тогда, для категории нужно будет задать папку в её json-е:  

```
...
  {
  "fishing": "gui.custom.fishing"
  "folder": "fishing"
  }
...
```





