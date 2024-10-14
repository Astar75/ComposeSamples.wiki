По мере отображения контента на экране устройства, в приложениях так же нужно организовать взаимодействие пользователя с приложением и обновления состояния компонентов экрана.

К примеру есть компонент Text() для отображения текста. Вот сам компонент изменить нельзя так как он иммутабельный (неизменяемый).  

Для примера будет приложение с двумя компонентами: текстовое поле и кнопка. По нажатию на кнопку в текстовом поле будет выводится количество нажатий на эту кнопку. 

Вот так выглядит код экрана

```kotlin
@Composable  
fun StatefulCounter() {  
    Column(  
        horizontalAlignment = Alignment.CenterHorizontally,  
        verticalArrangement = Arrangement.Center,  
        modifier = Modifier.fillMaxSize()  
    ) {  
        val count = remember {  
            mutableIntStateOf(0)  
        }  
        Text(  
            modifier = Modifier,  
            text = count.intValue.toString(),  
            fontSize = 48.sp  
        )  
        Spacer(Modifier.height(16.dp))  
        Button(onClick = {  
            count.intValue = count.intValue.inc() // увеличиваем на 1  
        }) {  
            Text(text = "Плиз коснись меня, семпай!")  
        }  
    }}
```
count хранит состояние счетчика количества нажатий. Функция remember() помогает переживать рекомпозицию composable-функции, a mutableIntStateOf() имеет специальный тип MutableIntState(), который хранит состояние (число нажатий). При нажатии на кнопке - состояние меняется, а значит MutableIntState начинает уведомлять compose framework что состояние изменилось и нужно сделать *рекомпозицию*, то есть вызвать функцию StatefulCounter() еще раз. count при этом сохранит свое значение потому что обернут внутри функции remember которая позволяет пережить *рекомпозицию*. 

Что бы каждый раз не обращаться к стейту через value, можно использовать делегаты. Для этого требуется чтобы переменная count имела модификатор *var* и вместо присваивания использовать *by*.  
```kotlin
var count by remember {  
    mutableIntStateOf(0)  
} 

// ... 

Text(  
    text = count.toString(),  
)  
Spacer(Modifier.height(16.dp))  
Button(onClick = {  
    count = count.inc() // увеличиваем на 1  
}) {  
    Text(text = "Плиз коснись меня, семпай!")  
} 
```
Если повернуть экран, то state сбросится и данные потеряются. Чтобы такого не происходило вместо функции remember нужно использовать rememberSaveable.

### Stateless и Stateful 

Если обратить внимание на функцию StatefulCounter, то по названию это говорит о том, что эта функция имеет свое состояние. Так как count состояние находится внутри функции StatefulCounter. 

Обычно это плохая практика, и для большей гибкости лучше использовать Stateless Composable функции. То есть когда в функцию приходит состояние извне в виде параметра(-ов) функции. 

Вот пример такой функции: 

```kotlin

// Где то в onCreate() например...
override fun onCreate(savedInstanceState: Bundle?) {
setContent {  
    ComposeSamplesTheme {  
        var count by rememberSaveable {  
            mutableIntStateOf(0)  
        }  
        // тут будет изменяться состояние
        StatelessCounter(count) { newValue: Int ->  
            count = newValue  
        }  
    }
} 

@Composable  
fun StatelessCounter(  
    counterValue: Int,  
    onIncrement: (Int) -> Unit,  
) {  
    Column(  
        horizontalAlignment = Alignment.CenterHorizontally,  
        verticalArrangement = Arrangement.Center,  
        modifier = Modifier.fillMaxSize()  
    ) {  
  
        Text(  
            modifier = Modifier,  
            text = counterValue.toString(),  
            fontSize = 48.sp  
        )  
        Spacer(Modifier.height(16.dp))  
        Button(onClick = { onIncrement(counterValue + 1) }) {  
            Text(text = "Плиз коснись меня, семпай!")  
        }  
    }
}
```
