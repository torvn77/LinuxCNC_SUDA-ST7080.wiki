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