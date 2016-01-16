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
        * **Middle**
        * **On line**
        * **Inside**  
        * **Outside**  
        * **Outside in**
        * **Inside out**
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
