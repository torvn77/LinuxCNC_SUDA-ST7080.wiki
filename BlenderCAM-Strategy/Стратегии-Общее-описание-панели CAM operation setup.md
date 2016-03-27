[[BlenderCAM-Strategy/CAM-operation-setup.png|alt=octocat]]
* **Number of axis**  число используемых в стратегии осей
* **Strategy**  
Выпадающий спиок для выбора реализуемой в операции стратегии.  
**Внимание!** Стратегии, в названии которых присутствует слово **EXPERIMENTAL!!** находятся в разработке и могут генерировать не корректный код, выполнение которого может приводить к **аварийным** ситуациям и **поломке** станка.  
Ни в коем случае не используйте их в повседневной работе!
  * [Параметры общие для различных стратегий](#Параметры-общие-для-различных-стратегий)  
  * [Block](Выбор-стратегии-и-настройки-параметров-операции#block)  
  * [Carve](Выбор-стратегии-и-настройки-параметров-операции#carve)  
  * [Crazy path](Выбор-стратегии-и-настройки-параметров-операции#crazy-path)  
  * [Cross](Выбор-стратегии-и-настройки-параметров-операции#cross)  
  * [Curve to path](Выбор-стратегии-и-настройки-параметров-операции#curve-to-path)  
  * [Drill](Выбор-стратегии-и-настройки-параметров-операции#drill)  
  * [Outline fill](Выбор-стратегии-и-настройки-параметров-операции#outline-fill)  
  * [Parallel](Выбор-стратегии-и-настройки-параметров-операции#parallel)  
  * [Pocket/Карман](Выбор-стратегии-и-настройки-параметров-операции#pocket)  
  * [Profile(Cutout)](Выбор-стратегии-и-настройки-параметров-операции#profilecutout)  
  * [pencil](Выбор-стратегии-и-настройки-параметров-операции#pencil)  
  * [Projected curve](Выбор-стратегии-и-настройки-параметров-операции#projected-curve)  
  * [Spiral](Выбор-стратегии-и-настройки-параметров-операции#spiral)  
  * [Medial axis](Выбор-стратегии-и-настройки-параметров-операции#medial-axis)  
  * [Waterline](Выбор-стратегии-и-настройки-параметров-операции#waterline)  

###Параметры общие для различных стратегий  
* **distance between toolpaths**  - Шаг фрезерования или растояние между соседними траекториями(toolpath).  
* **distance along toolpaths**  - Минимальная длинна сегмента траектории. 
не делайте этот параметр слишком маленьким, так как его уменьшение приводит к росту времени вычеслений и потребления памяти, вплоть до "краха" blender'a.
* **angle of paths** - Угол меду траеториями созданными стратегиями "**parallel**" и "**cross**" и осью X в проекции на плоскость XY.  
Обратите внимание на то, что поворот на 90 градусов приведёт к такому же результату, как и замена осей X и Y местами.  
* **Inverse milling** - used if you want to mill a form directly from positive of the object.  
Does not work in exact mode. only works for 3 axis strategies.  
* **Skin** - припуск материала для финишной обработки(конкретно в этой операции или вообще?).  
* **Use Array** - массив,херня какая то непонятная  
  * **X count**  
  * **X distance**  
  * **Y count**  
  * **Y distance**  

### Этот параметр был в мануальнике, но его в самом Blendercam он мне не попадался.
Этой опции ни в одной стратегии нет: **parallel step back** - this function is only for finishing pass, where you still have to cut some substantial amount of material,  
and want also to save the cutter. If you set up to climb movement, it goes with climb into material,  
then goes in the other direction one step back - this uses the back movement of the machine for finishing the surface.  
Note that this also means the cutting into material will happen with a rate which is 2x of distance between toolpaths If  
you don't know what this all means, don't use this function.



