In the food diet, each time you eat food, the penalty for the food eaten increases by 1 and the penalty for other foods decreases by 1(default value). You get a penalty when it reaches the value configured in config.yml.

- default configuration
```
penalty 0: Applied only once when server starts and players eat food (reset on server restart)

penalty 1: Saturation reduced by 50%

penalty 2: Food level and saturation reduced by 50%

penalty 3: Food level and saturation reduced by 50%, and poison level 1 is applied for 5 seconds with a 50% chance

penalty 4 : Food level and saturation reduced by 75%, and poison level 1 is applied for 5 seconds with a 75% chance

penalty 5 : Food level and saturation reduced by 100%, and poison level 1 is applied for 5 seconds with a 100% chance
wither level 1 is applied for 5 seconds with a 100% chance

```

```
FoodDiet:
  Penalty:
    0: 
      FoodLevel: 0
      Saturation: 0
    1: 
      FoodLevel: 0
      Saturation: 0.5
    2:
      FoodLevel: 0.5
      Saturation: 0.5
    3:
      FoodLevel: 0.5
      Saturation: 0.5
      PotionEffect:
        - poison:1:5:0.5
    4:
      FoodLevel: 0.75
      Saturation: 0.75
      PotionEffect:
        - poison:1:5:0.75
    5:
      FoodLevel: 1
      Saturation: 1
      PotionEffect:
        - poison:1:5:1
        - wither:1:5:1
```
