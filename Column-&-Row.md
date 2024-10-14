Эти две функции отвечают за компоновку элементов на экране.
Column размещает элементы в линию по вертикали, а Row так же, но по горизонтали.

Компоненты размещенные внутри Row и Column займут столько места сколько они занимают. Чтобы компоновщики занимали весь экран, нужно настроить модификатор с применением функции *fillMaxSize()*:
```kotlin
@Composable
fun HelloWorld() {
		Row(modifier = Modifier.fillMaxSize()) {  
	    Text(  
	        modifier = Modifier.background(color = Color.Yellow),  
	        text = "Привет мир",  
	        fontSize = 18.sp  
	    )  
	    Text(text = "Еще какой то текст")  
	}
} 
```
Если нужно настроить только Preview для отображения результата того, как будут отображаться компоненты, то можно воспользоваться свойством *showSystemUi = true* к аннотации *@Preview*. 

```kotlin
@Preview(showSystemUi = true)  
@Composable  
fun HelloWorldPreview() {  
    ComposeSamplesTheme {  
        HelloWorld()  
    }  
}
```
### Выравнивание
Для выравнивания контента внутри Row по вертикали например, можно воспользоваться свойством verticalAlignment с указанием требуемого параметра CenterVertically, Top или Bottom, ну и так же настроить сколько места будет занимать сам Row, например весь экран, ну то есть использовать для этого fillMaxSize(): 
```kotlin
Row(  
    verticalAlignment = Alignment.CenterVertically,  
    modifier = Modifier.fillMaxSize()  
) {  
    Text(  
        modifier = Modifier.background(color = Color.Yellow),  
        text = "Привет мир",  
        fontSize = 18.sp  
    )  
    Text(text = "Еще какой то текст")  
}
```
Для горизонтального выравнивания используется свойство horizontalArrangement, так же с указанием требуемого параметра: например Arrangement.Center для выравнивания по горизонтали в центре. 
- Arrangement.Center - выравнивание по центру
- Arrangement.Start - слева или справа (если например арабские страны) 
- Arrangement.End - справа или слева (если например арабские страны) 
- Arrangement.SpaceBeetwen - располагает элементы справа и слева без отступов 1##2##3
- Arrangement.SpaceEvenly - располагает элементы справа и слева с одинаковыми отступами в том числе и с краев экрана #1#2#3#
- Arrangement.SpaceAround - располагает элементы справа и слева у которых отступы от экрана меньше, чем отступы между элементами #1##2##3#

Можно так же явно указать выравнивание. Для этого можно использовать два способа: BiasAlignment(value: Float) и BiasAbsoluteAlignment(value: Float). По сути они работают одинаково, но есть отличие - первый зависит от локали. Например если будет арабская локаль, то выравнивание будет производится относительно правой стороны экрана. Второй - выравнивает только по левой стороне не зависимо от локали. 
Значения принимает от -1 (левый край) до 1 (правый край), а 0 - это середина. 

```kotlin
  
@Composable  
fun HelloWorld() {  
    Column(  
        horizontalAlignment = BiasAlignment.Horizontal(0f),  // будет выровнен по правой стороне экрана
        verticalArrangement = Arrangement.SpaceBetween,  
        modifier = Modifier.fillMaxSize()  
    ) {  
        Text(  
            modifier = Modifier.background(color = Color.Yellow),  
            text = "Привет мир",  
            fontSize = 18.sp  
        )  
        Text(text = "Еще какой то текст")  
        Text(text = "42")  
    }
```
Для того что бы убедиться в зависимости от локали, можно настроить предпросмотр
```kotlin
@Preview(
	showSystemUi = true,
	locale = "ar" // установили арабскую локаль
)  
@Composable  
fun HelloWorldPreview() {  
    ComposeSamplesTheme {  
        HelloWorld()  
    }  
}
```
Если требуется выравнивание какого то отдельного компонента, то это можно задать в модификаторе функцией align(). Можно указать так же и саму константу Center например, или так же передать BiasAlignment() и задать значение вручную. 
```kotlin
@Composable  
fun HelloWorld() {  
    Column(  
        horizontalAlignment = Alignment.CenterHorizontally,  
        verticalArrangement = Arrangement.SpaceBetween,  
        modifier = Modifier.fillMaxSize()  
    ) {  
        Text(  
            modifier = Modifier  
                .background(color = Color.Yellow)  
                .align(BiasAlignment.Horizontal(.3f)),   // задали вручную
            text = "Привет мир",  
            fontSize = 18.sp  
        )  
        Text(text = "Еще какой то текст", modifier = Modifier.align(Alignment.Start)) // слева   
        Text(text = "42", modifier = Modifier.align(Alignment.End)) // справа  
    }  
}
```
Так же как и для LinearLayout  есть возможность задавать вес компонентов так же при помощи модификатора и вызова у него функции weight(value: Float)
```kotlin
@Composable  
fun HelloWorld() {  
    Column(  
        horizontalAlignment = Alignment.CenterHorizontally,  
        verticalArrangement = Arrangement.SpaceBetween,  
        modifier = Modifier.fillMaxSize()  
    ) {  
        Text(  
            modifier = Modifier  
                .background(color = Color.Yellow)  
                .align(BiasAlignment.Horizontal(.3f))  
                .weight(2f),  
            text = "Привет мир",  
            fontSize = 18.sp  
        )  
        Text(  
            text = "Еще какой то текст", modifier = Modifier  
                .align(Alignment.Start)  
                .background(Color.Green)  
                .weight(2f)  
        )  
        Text(  
            text = "42", modifier = Modifier  
                .align(Alignment.End)  
                .background(Color.Blue)  
                .weight(2f)  
        )  
    }  
}
```