

# HomePageProj
Imita la página de perfil personal de Sina Weibo, utilizando ViewController en lugar de tableView. Esta estructura organizativa es similar a los Fragment de Android, donde los datos de cada elemento se procesan en su respectivo controlador.

Se ha añadido un procesamiento de desenfoque degradado para la navegación, modificado a partir de [ANBlurredTableView](https://github.com/aaronn/ANBlurredTableView). Dado que estaba acoplado al tableView, se ha modificado para que funcione de forma independiente como una UIView. Es sencillo y cómodo de usar, ¡y el resultado es muy bueno!

![Imagen](https://github.com/AndyFightting/HomePageProj/blob/master/simple.gif)
![Imagen](https://github.com/AndyFightting/HomePageProj/blob/master/simple2.gif)

```
  // Uso:
    BlurredView* blurredView = [[BlurredView alloc]initWithFrame:CGRectMake(0, 0, 100,100)];
    [blurredView setBackgroundImage:backImg];
    [self.view addSubview:blurredView];
  // Luego, en el método scrollViewDidScroll: llamar al siguiente método:
    [blurredView updateBlurringWithFloatValue:contentOffSet.y]; // ¡Pasar un valor de y <= 0! Cuanto menor sea, más borroso será.
  
  // O bien, llamar a la degradación en un rango de tiempo:
  [blurredView updateBlurringDuringSecond:0.5];
    
    
```
