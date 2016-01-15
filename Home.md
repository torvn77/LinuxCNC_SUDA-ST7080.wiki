#Preambula

The page is a free translation of the original page of the [BlenderCAM project](https://github.com/vilemnovak/blendercam/wiki/Blendercam-Panel-Descriptions)

# BlenderCAM Panel Descriptions
* [Начало работы с BlenderCAM](#Начало-работы-с-blendercam)
* [Фрезеровка по карте высот заданной в виде файла рисунка (Секция Bas relief)](Фрезеровка-по-карте-высот-заданной-в-виде-файла-рисунка)
* [(Cекция CAM chains)](Cекция-CAM-chains)
* [Траектории и файлы](#Траектории-и-файлы)
* [Сообщения и информация о вычесленных траекториях](#Сообщения-и-информация-о-вычесленных-траекториях)
* [Выбор типа траектории](#Выбор-типа-траектории)
* [Настройки траектории](#Настройки-траектории)
* [CAM operation area](#cam-operation-area-panel)
* [Позиционирование модели и ограничение рабочего пространства](#Позиционирование-модели-и-ограничение-рабочего-пространства)
* [Настройки входа и выхода из траектории](#Настройки-входа-и-выхода-из-траектории)
* [Настройка врезания и подачи](#Настройка-врезания-и-подачи)
* [Параметры инструмента](#Параметры-инструмента)
* [Настройка параметров станка](#Настройка-параметров-станка)
* [Объединение траекторий](#Объединение-траекторий)

___

## Начало работы с BlenderCAM

Работа с BlenderCAM осуществляются через настройки режима рендеринга.  
Структура  УП с точки зрения BlenderCAM выглядит как я понимаю так:

* chains
  * operation
    * trajectory
      * G-Code
    * /tragectory
    * trajectory
      * G-Code
    * /tragectory
  * /operation
  * operation
    * trajectory
      * G-Code
    * /tragectory
    * trajectory
      * G-Code
    * /tragectory
  * /operation
* /chains

Для начала работы надо выполнить следующие действия:  
  * **0** - Установите и активируйте BlenderCAM в списке аддонов Blender'a.  
Подробную инструкцию по подключению BlenderCAM можно просмотреть здесь:  
["Enable Blendercam add-on"](https://github.com/vilemnovak/blendercam/wiki/Using-Blendercam-from-github#enable-blendercam-add-on)  


  * **1** - Выберете **Blender CAM** в качестве рендерного движка   
![engine select](https://cloud.githubusercontent.com/assets/648108/12068843/657a5bd6-afed-11e5-9222-f6064fa241d6.png)
  * **2** - Выберите режим редактирования настроек ("**Properties**")
  * **3** - Интерфейс BlenderCAM доступен через секцию настроек рендера ("**Render**")  
                       ![CAM mode](https://cloud.githubusercontent.com/assets/648108/12069143/49b18758-aff7-11e5-8687-c0932ff6d45d.png)  

___

## Фрезеровка по карте высот заданной в виде файла рисунка (Секция Bas relief)

___

## Cекция CAM chains (Cекция CAM chains)

___

## Траектории и файлы (Секция "CAM operation" )
![CAM operations](https://cloud.githubusercontent.com/assets/648108/11920726/02b9abf8-a74d-11e5-8b2b-afbcf112387c.png)
* **Operation preset** Надо полагать это готовые типовые шаблоны операций, лучше ими не пользоваться, а набивать свои собственные.
* **Calculate path** - Вычисление выделенных в списке "CAM operation" траекторий,  
при этом кнопка до окончания вычислений интерфейс Blender'a блокируется, а сама кнопка остаётся в "залипшем" состоянии.  

* **Calculate path in background** - Эта функция делает тоже, что и предыдущая, при этом во время вычислений вы можете продолжать работу.  
Перед её использованием необходимо сделать ** не сосовсем ясно что:  
Сам проект блендера?  
Указать и сохранить путь к файлу с NC программой?  

* **Simulate operation** - В данный момент кнопка работает только для станков с тремя линейными координатами. 
При её нажатий производится вычисление имитации обработки материала текущей(ми??) траекторией(ями??).
При этом точность и подробность имитации зависит от параметров указанных в  
панели оптимизации  ("**CAM Optimisation**??").

* **Operation name** - выберите это поле, чтобы изменить название выбранной в данный момент операции.

* **File name** - Путь к файлу с NC программой и задание его имени, при этом расширение файла определяется постпроцессором,  
выбранным в секции параметров станка (**"CAM Machine"**).  
Прочитать об этой секции можно здесь: [Настройка параметров станка](#Настройка-параметров-станка)
.

* **Auto export** - опция автоматического сохрания файла с NC программой после вычисления (траекторий??)  
в папке сохранёния *.blend файла или проекта.

* **Source of data** - Способ выбора образующих фрезеруемую модель объектов.
Это может быть как 1 объект, группу объектов или изображения.  
(This can be either 1 object, a group of objects, or an image.)

  * **Object** - Одиночный объект.  Он должен быть мешем(mesh) или кривой(curve) 

  * **Group** - Группа объединённых объектов.  
Для объединения объектов в группу выделите их и нажмите хоткей "Ctrl+G" .  
После чего введите в соответствующем поле название группы.
(Group will be the name of the first group you create(what??)).

  * **Image** - Создание NC программы из карты высот заданной с помщью файла рисунка.

* **Object** - Вподающий список с именами групп или одиночных объектов для выбора 
объекта или группы по которым будет строится УП. 
the blender object that will be used in the CAM operation. 
Select the object from a drop down list. Write it's name in the field, 
it should auto-complete and give a list of objects to select from.  
**Внимание:** В случае если объект с соотвествующим именем не найде поле становится красного цвета.   
**Внимание:** В случае редактирования объекта он должен быть выбран повтоно.  

___

## Сообщения и информация о вычесленных траекториях (Секция CAM info & warning) 
![Cam Info & warnings](https://cloud.githubusercontent.com/assets/648108/11920728/0c714c8c-a74d-11e5-9e35-8bbf67ccbc1a.png)

На этой панели отображается информация о траектории и найденных ошибках.

___

## Позиционирование модели и ограничение рабочего пространства (Секция CAM Material size and position)
![CAM material size and position](https://cloud.githubusercontent.com/assets/648108/11922410/063c73ee-a76d-11e5-8869-10e85288cfb5.png)
![CAM material size and position in 3D](https://cloud.githubusercontent.com/assets/648108/11922414/0b81bf30-a76d-11e5-97dc-52c7af356cf3.png)
* **Estimate from model** - will assume the workpiece/material has the same size as the model, with radius around the model.
If not enabled then the Material origin and Material size are used in case when the material/workpiece is not the same as the model.  The 3D view will show the machine work area with a hashed outline and the material size and position will be a lighter grey.  The material object is not selectable in the 3D view but can be selected in the Outliner and has the name CAM_material.
* **Position object** - Перемещение объекта в начало координат так, что бы он находился в положительной части осей X и У и отрицательной части оси Z.

___

## Выбор типа траектории (Секция CAM oiperation setup)
![Strategy](https://cloud.githubusercontent.com/assets/648108/12069413/f13c87e6-b003-11e5-83a5-689f63d06b59.png)
* **Strategy** Селектор выбора стратегии траекторий для построения операции.  
  * **Block**  
![block](https://cloud.githubusercontent.com/assets/648108/12060348/0cd83dbc-af44-11e5-8415-78e6e8a541df.jpg) 
     * Значение опций **distance between toolpaths** **distance along toolpaths**  
**Inverse milling** **Skin** **Use Array** смотрите в конце списка.  
  * **Carve**  
Гравировка вектора V-гравёром на произвольной 3D поверхности  
![carve](https://cloud.githubusercontent.com/assets/648108/12060353/19527cf6-af44-11e5-9de1-27cf1c98a90a.jpg) 
     * **Carve depth** - Глубина резки за проход.
(Decides how deep below the surface will go the carve operation
Dont merge outlines when cutting - for cutout strategy. Does never merge outlines - this results into cutting in the object area!  
It is usefull when milling PCBs, where you don't need exact shape but need to separate areas with engraving.)
     * Значение опций **distance along toolpaths** **Skin** **Use Array** смотрите в конце списка.  
  * **Circles**  
Данная стратегия обходит по спирали заданное кривой(патчем) пространство(действительно так??). 
![circles](https://cloud.githubusercontent.com/assets/648108/12060350/10607d3c-af44-11e5-9286-9590aaac1916.jpg)  
     * Значение опций **distance between toolpaths** **distance along toolpaths** **Inverse milling**  
**Skin** **Use Array** смотрите в конце списка.  
  * **Crazy Path** - EXPERIMENTAL!!  
??
     * **min engagement** - ?  
     * **optimal engagement** - ?  
     * **max engagement** - ?  
     * **max angle** - ?  
     * **test angle step** - ?  
     * Значение опций **distance between toolpaths** **distance along toolpaths** 
**Skin** **Use Array** смотрите в конце списка.  
  * **Cross**  
![cross](https://cloud.githubusercontent.com/assets/648108/12060346/09352832-af44-11e5-883d-bc7b794624bf.jpg)  
     * **angle of paths** - this rotates the parallel and cross strategies by the specified amount. Note that e.g. rotating by 90 changes the basic axis from X to Y
     * Значение опций **distance between toolpaths** **distance along toolpaths** **Inverse milling**  
**Skin** **Use Array** смотрите в конце списка.  
  * **Curve to Path** - EXPERIMENTAL!!  
??
     * Значение опций **distance between toolpaths** **distance along toolpaths** **Inverse milling**  
**Skin****Use Array** смотрите в конце списка.
  * **Drill**  
Сверление отверстий вдоль кривой.  
(this detects circles or squares in any 2d curve and converts these into drill operation)  
![drill](https://cloud.githubusercontent.com/assets/648108/12060356/2071cd3e-af44-11e5-8797-bf8b83d7b74c.jpg) 
??  
      * **Holes on** - выпадающий список  
        * **All points in curve** - ?  
        * **Middle of all curve parts** - ?  
        * **Middle of symetric curves** - ?  
     * Значение опций **Skin****Use Array** смотрите в конце списка.
  * **Outline Fill**  
![outline fill](https://cloud.githubusercontent.com/assets/648108/12060352/16c70fba-af44-11e5-862a-f16db406ffa6.jpg) 
стратегия паралельных путей, пути могут быть повёрнуты на общий угол.  
      * **Direction** - выпадающий список  
        * **Outside in** - ?  
        * **Inside out** - ?  
     * Значение опций **distance between toolpaths** **distance along toolpaths** **Inverse milling**  
**Skin** **Use Array** смотрите в конце списка.  
  *  **Parallel**  
![Parallel](https://cloud.githubusercontent.com/assets/648108/12060345/06788c24-af44-11e5-98e9-ad751931cff5.jpg)
     * **Angle of paths** - ??
     * Значение опций **distance between toolpaths** **distance along toolpaths** **Inverse milling**  
**Skin** **Use Array** смотрите в конце списка.  
  * **Pocket**  
Стратегия выборки "кармана" ??.  
![pocket](https://cloud.githubusercontent.com/assets/648108/12060355/1e75aad2-af44-11e5-92a3-08d7fbd1c3c2.jpg)  
      * **Start position** - ?  
        * **Middle** - ?  
        * **Outside** - ? 
        * **Inside** - ?   
     * Значение опций **distance between toolpaths** **Skin** **Use Array** смотрите в конце списка.  
  * **Profile(Cutout)**  
Обход кривой на заданном расстоянии.  
Добавляет мостики в соответсвии с настройками секции, которая появляется после выбора этой стратегии.  
Параметры доступные в открывшейся секции: ширина(width), высота(height), ?? (minimum per curve), ??(distance).  
![profile cutout](https://cloud.githubusercontent.com/assets/648108/12060354/1c435732-af44-11e5-9d7e-8a58d837c882.jpg)
      * **Cut** - выподающий список  
        * **On line** - ?  
        * **Inside** - ? 
        * **Outside** - ? 
     * **Outlines count `Experemental`** - ?  
     * **Dont megre outline when cutting**
     * **Use bridges** - Использовать мостики.  
(for cutout operation, places automatically bridges by the rules set by options that will appear after  
this is enabled: width, height, minimum per curve, distance.)
     * **Autogenerate Bridges**
     * Значение опций **Skin** **Use Array** смотрите в конце списка.  
  * **Pencil** - EXPERIMENTAL!!  
??
      * **Pencil threshold**
      * Значение опций **distance along toolpaths** **Skin** **Use Array** смотрите в конце списка.  
  * **Projected Curve** - EXPERIMENTAL!!  
??
      * Значение опций **distance between toolpaths** **distance along toolpaths** **Inverse milling**  
**Skin** **Use Array** смотрите в конце списка.  
  * **Spiral**  
Данная стратегия обходит объект по серпантину.  
![spiral](https://cloud.githubusercontent.com/assets/648108/12060350/10607d3c-af44-11e5-9286-9590aaac1916.jpg)   
      * **Direction**  Dont merge outlines when cutting - for cutout strategy. Does never merge outlines - this results into cutting in the object area! It is usefull when milling PCBs, where you don't need exact shape but need to separate areas with engraving.  
        * **Outside in** - ? 
        * **Inside out** - ? 
     * Значение опций **distance between toolpaths** **distance along toolpaths** **Inverse milling**  
**Skin** **Use Array** смотрите в конце списка.  
  * **Medial axis** EXPERIMENTAL!!  
Стратегия гравировки по средней линии. 
Работает отлично подходит для письма, каллиграфии и обломок резьбы. 
Работает с V-гравёром, концевой фрезой с сферическим концом или бором.  
(For engraving various width shapes with a single stroke.  
Works great for lettering, calligraphy and chip carving.  
Use a v-bit, ball, or round nose cutter.)
       * **Long vector threshold** - ?  
       * **Fine subdivision** - ?  
     * Значение опций **Skin** **Use Array** смотрите в конце списка.  
  * **Waterline**  EXPERIMENTAL!!  
Постоянной высоты (constant z paths).  
![waterline]  
(https://cloud.githubusercontent.com/assets/648108/12060351/1316d53a-af44-11e5-8158-31c349a7a265.jpg)  

       * **Distance betwen slices** - ?  
       * **Fill areas between slices** - ?  
       * **Project paths** - ?   
       * Значение опций **Inverse milling** **Skin** **Use Array** смотрите в конце списка. 


  * **Общие для различных стратегий параметры:**
     * **angle of paths** - this rotates the parallel and cross strategies by the specified amount.  
Note that e.g. rotating by 90 changes the basic axis from X to Y
     * **Direction** - for block and spiral strategy, decides if the path progresses from inside or from outside  
       * **Inside**  
       * **Outside**  
       * **Outside in**
       * **Inside out**
       * **Middle**
       * **On line**
       * **Outside**
       * **Inside**
     * **distance between toolpaths** - also called stepover in other applications  
     * **distance along toolpaths** - how dense will be the operation path. This can influence accuracy of the machining.  
     * **Inverse milling** - used if you want to mill a form directly from positive of the object.  
Does not work in exact mode. only works for 3 axis strategies.
     * **Skin** - usefull for roughing, leaves a layer on the surface for finishing

Этой опции ни в одной стратегии нет :* **parallel step back** - this function is only for finishing pass, where you still have to cut some substantial amount of material,  
and want also to save the cutter. If you set up to climb movement, it goes with climb into material,  
then goes in the other direction one step back - this uses the back movement of the machine for finishing the surface.  
Note that this also means the cutting into material will happen with a rate which is 2x of distance between toolpaths If  
you don't know what this all means, don't use this function.

___

## Настройки траектории (Секция CAM optimisation)
![Cam Optimization](https://cloud.githubusercontent.com/assets/648108/11921370/2e80619e-a75e-11e5-9469-4ba8de9ef775.png)

**Внимание!** Настройки этой панели оказывают большое влияние на время, требуемое для произведения вычислений.

* **Reduce path points** - 
gcode

уменьшает число команд в эксплуатации, поэтому полученный уп короче и может работать гладко на машине  
(reduces number of commands in the operation, so the resulting gcode is shorter and can run smoother on the machine)
  * **Reduction threshold in um** - Замена нескольких сегметов одним если их суммарный размер или получаемое отклонение будет меньше указанного (в микрометрах)  
(points with smaller distance (in micrometers) to the path direction will be reduced)

* **Use exact mode** - exact mode is related to the strategies that are fully 3d - parallel, cross, block, spiral, circles, waterline, outlinefill, carve. It's a very important setting.

  * **Non exact mode:** В не-точном режиме, изображение будет использоваться для оценки смещения резца, и дискретизации растра деталь используется для оценки разрешения изображения. Для точного режим хорош для высокополигональных моделек, несколько миллионов полигонов не должно быть проблемой для него, но дискретизации растра деталь параметр имеет решающее значение тогда. Переполнение памяти может произойти, если вы используете например Blender по умолчанию куб, что у вас есть стартап, поскольку куб-это 2 метра в размер в блендер единиц. Для художественного использования высокополигональных моделек, номера для точных режим подходит для большинства случаев.
  
(In non-exact mode, an image is used to estimate the cutter offsets, and the Sampling raster detail is used to estimate the resolution of the image. Non exact mode is good for high poly meshes, several milions of polygons shouldn't be problem for it, but the sampling raster detail setting is crucial then. Memory overflow can happen if you use e.g. default blender cube that you have by startup, since the cube is 2 meter in size in blender units. For artistic use with high poly meshes, non exact mode is good for most of the cases. 
  
  * **Exact mode:**  реальное столкновение моделирование используется, поэтому столкновений являются точными. Но скорость понижается с увеличением числа полигонов. Рекомендуется в таких ситуациях: Ваша модель слишком большая для номера для точной режиме, вам нужна высокая точность, ваша модель не имеет слишком много граней. 
  
(a real collision simulation is used, so the collisions are exact. But the speed goes down with increasing number of polygons. It is recommended in these situations: Your model is too big for the non exact mode, you need high precision, your model doesn't have too many faces.)

* **Sampling raster detail** - 

этот параметр имеет решающее значение для памяти и использовать в основном скорость блендер кулачок. В не-точном режиме, blenderCAM использует изображения, чтобы вычислить смещение резца позиции. Если растр деталь составляет 0,1 мм, то 10х10 см объект будет использовать изображения 1000х1000. Если размер объекта будет 1м, изображение будет 10000 х 10000 пикселей, который, вероятно, заполнять память вашего компьютера. Проверьте Ваш размер объекта перед вычислительных операций.
Моделирование выборки растра деталь - как же дискретизации растра деталь, но только для моделирования
Деталь из кругов используются для смещения Кривой - именно то, что он говорит  
  
(this parameter is crucial for memory use and mainly speed of blender CAM. In non-exact mode, blenderCAM uses an image to compute the cutter offset positions. If the raster detail is 0.1mm, then a 10x10 cm object will use a 1000x1000 image. If the object size would be 1m, the image would be 10000 x 10000 pixels, which will probably fill the memory of your computer. Check your object size before computing operations.
Simulation sampling raster detail - same as sampling raster detail, but only for simulation
Detail of circles used for curve offsets - exactly what it says)

___

## CAM operation area panel
![CAM Operation Area](https://cloud.githubusercontent.com/assets/648108/11921390/a79d882c-a75e-11e5-8af2-4c122b82cfcc.png)
* **Use layers** - Послойное удаление материала.
* **Step down** - толщина слоя
* **Ambient** - Форма зоны обработки(??) (how much space surrounding the object will be used for the milling)
  * **all** - Использование прямоугольной границы обработки материала
  * **around** - Зона обработки повторяет форму объекта с некоторым отступом(Ambient radius).
object silhouette will be used, with a radius specified by Ambient radius
* **Depth from object** - Максимальнная глубина выборки материала.
(takes object depth and sets up the total depth of the operation from it. 
Otherwise, you can use Operation depth to do the same manually.)

___

## Настройки входа и выхода из траектории
![CAM Movement](https://cloud.githubusercontent.com/assets/648108/11921571/e58cfbba-a761-11e5-8a9b-b316f48cd678.png)

* **Movement type** - список способов врезания в материал, поддерживается только для некоторых стратегий.
  * **Meander/ZigZag** - врезание зигзагом, при этом используется как попутное, так и встречное врезание направление резки материала.
  * **Climb/Down Milling** - Этот способ используется по умолчанию (Defaults), и использует попутное фрезерование, благодаря чему повышается качество обработки, уменьшаются нагрузки на инструмент и требуемая мощность шпинделя.
Этот способ используется если станок не имеет люфта или он очень маленький.
(and mostly used when doing CNC machining if the machine has no or very little backlash.)
  * **Conventional/Up milling** -  Врезание обратным фрезерованием.
Наиболее подходит для случая когда  устанка есть большой некомпесируемый люфт.
При этом в случае фрезеровки дерева надо учитывать направление волокон, 
так как инструмет будет создавать отщепляющее усилие..
* **Spindle rotation** - this parameter is not exported, but it is used when setting up the movement type, because with the spindle rotating CCW, all operations go in opposite direction.
* **Free movement height** - Безопасная высота (safe height) для быстрого перемещения между траекториями.
Может быть несколько ниже, чем безопасная высота как таковая, что позволяет сократить время обработки за счёт меньших временных затрат на подъём и опускание.
Но при этом надо следить за тем, чтобы крепления заготовки не находились в зоне, в которой могут быть быстрые премещения или чтобы перемещения происходили на большей высоте, чем высота креплений.
* **First down** - При послойной обработке стратегией "count"?? отключает повторение контуров объекта находящихся ниже обрабатываемого слоя.
* **Ramp contour** - при послойной обработке стратегией "count", срезает слой наклонным движением.??
( instead of going layer by layer, it goes down all the way on a ramp.)
* **Ramp out** - also going out is performed on a ramp, to prevent burning of the finished piece by staying on one place in XY axes.
* **Stay low if possible** - tries to not lift the cutter when going from 1 path to other, when the paths are closer to each other than the cutter radius, which means no extra material will be cut during this travel move.
* **Protect vertical** - when the angle of the path is above verticality limit, the move will be made vertical. this way vertical surfaces won't get a slope because of the distance between the path points.

___

## Настройка врезания и подачи
![CAM feedrate](https://cloud.githubusercontent.com/assets/648108/11921794/1fc1b318-a765-11e5-873b-8ded908201dc.png)

* **feedrate/minute** - How much will the machine travel in 1 minute
* **Plunge speed** - the feed speed gets reduced when the slope of the path is above the Plunge angle
* **Plunge angle** - any angle greater than the plunge angle will activate plunge speed
* **Spindle rpm** - spindle revolutions per minute

___

## Параметры инструмента
![CAM cutter](https://cloud.githubusercontent.com/assets/648108/11921826/9261d466-a765-11e5-9f38-0b9d3629aff5.png)

* **Tool number** - this parameter is exported with toolchange command
* **Cutters** - supported types are now following:
![cutters](https://cloud.githubusercontent.com/assets/648108/12069447/ade1eefc-b006-11e5-937b-735102b35aa6.png)
  * Ballnose
  * V-carve - width is the maximum width of the cone.
  * End
  * Sphere
  * Custom - experimental ![custom cutter](https://cloud.githubusercontent.com/assets/648108/12069460/49848996-b007-11e5-8e88-9566915dbcb4.png)
    * Cutter object - a 3D object of your choice available in the drop down list.

* **Cutter diameter** - The exact diameter of the cutting tool.  
This is used for calculating tool paths.  For a v-bit its the maximum diameter of the bit.
* **Cutter flutes** - this parameter is used only for chipload computation.
* **Tool description** - A description of the tool.  Currently this is not used for anything.  


___

## Настройка параметров станка
![Cam machine](https://cloud.githubusercontent.com/assets/648108/11923628/b834aee0-a77c-11e5-9796-db13660286d5.png)

This panel sets up your machine and the settings are common in the whole file.
You can also set up your machine and then save your default file with Ctrl+U command. 
This way you will always start with the settings you need.

* **Post processor** - Постпроцессор, содержащий описание формата NC файла и процедур специфичных для конкретного станка. 
Если постпроцессора для вашего станка нету или вы не знаете, какой постпроцессор 
вам подходит то вы может попробовать постпроцессор для вывода в формате ISO, который является стандартизированным вариантом G-code.
* **Unit system** - Используемые в УП единицы измерения. 
* **Work area** -Размеры рабочего пространства, в случае если размеры УП их превышают вы получите предупреждение.
* **Feedrate maximum** - Минимальное количество оборотов шпинделя RPM/min.
* **Feedrate minimum** - Максимально количество оборотов шпинделя RPM/min.
* **Spindle start delay** - Задержка после запуска шпинделя на время необходимое для набора им нужного числа оборотов.
* **Spindlespeed default /min"Скорость шпинделя по умолчанию.  

___

## Объединение траекторий
Настраивает объединение в один файл нескольких нескольких последовательно выполняемых операций.
В основном эта опция используется для создания УП для станоков оборудованных автосменой инструмента.
Но при этом надо учитывать, что при выполнении заданных скриптами автоматизации движении начинающихся 
в разных частях рабочего пространства возможны наезды на крепления или различные части заготовки.
Тщательно проверяйте УП перед запуском в машине!
Ну или как другой вариант оборудуйте станок системой вызова оператора для выполнения операции входа 
в и выхода из рабочей зоны вручную.