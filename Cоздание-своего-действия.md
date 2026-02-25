Теперь создадим своё собственное действие, которое будет выполнять какую-либо логику вашего плагина, например, выдавать игроку игровые деньги.

## Регистрация действия

Используйте билдер Action.registrator() для создания и регистрации действия. Вы можете делать это где угодно, но потом вызвать в onEnable() вашего плагина.
```java
public final class MyPlugin extends JavaPlugin {
    
    private ActionAPI actionAPI;

    @Override
    public void onEnable() {
        // ... получаем actionAPI ...
        
        // Регистрируем действие "[give-money]"
        actionAPI.registerAction(Action
                .registrator()
                .create("give-money") // Имя действия в конфиге: [give-money]
                .arguments("amount")   // Определяем ожидаемые аргументы по порядку. Здесь: "amount" - сумма.
                .onExecute((arguments, context) -> {
                    // получаем значение первого аргумента.
                    // Второй параметр "0" — это значение по умолчанию, если аргумент не указан.
                    final double count = arguments.getParse("amount", double.class, "0");

                    Player player = context.player(); // Получаем игрока из контекста
                        
                    // Здесь логика вашего плагина, например, выдача денег через Economy API
                    // economy.depositPlayer(player, amount);
                    player.sendMessage("Вам выдано " + amount + " денег!");
                })
                .build());
    }
}
```

## Использование в конфиге

Теперь любой плагин, использующий CActions, может выполнять ваше действие:
```yaml

actions:
  - "[give-money] 100.50" # Выдаст 100.50 денег
  - "[message] Деньги зачислены!"
```