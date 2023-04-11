## Introducción
El proyecto _WideStand_ pone a disposición del usuario, varios ajustes, los cuales el usuario puede cambiarlos según sus necesidades.

Para poder agregar nuevos settings a _WideStand_ y utilizar los mismos, se deben seguir los siguientes pasos:

## Agregar nuevos settings

Los settings son manejados por _WideStand_ a través de clases PHP que se registran como servicios que implementan una interfaz, la cual obliga a implementar un método que retorna los settings a mostrarse por el CMS.

## Crear un servicio que implemente la interfaz: 
**WS\Core\Library\Setting\SettingDefinitionInterface;**

Ejemplo:
```php

namespace App\Service;

class SettingDefinitionService implements SettingDefinitionInterface
{
  public function getSettingsDefinition(): array
  {
   ....

 
```
El método getSettingsDefinition(), debe retornar un array que contiene uno o mas **WS\Core\Library\Setting\Definition\Section**

## Estructura de Settings

* Section 
* * Group
* * * Setting

### Crear estructura

Comenzamos creando la sección que va a contener nuestros grupos de settings.
## Sección

Representada por el objeto: WS\Core\Library\Setting\Definition\Section

## Propiedades de la sección:

**Campos requeridos**:
- code. De tipo string, En minúscula y utilizando guiones bajos como espacios. Ejemplo: settting_section_example
- name. De tipo string: Utiliza el archivo de traducciones, buscando en el translation_domain definido mas abajo, ejemplo: setting.section.example.name

**Campos opcionales**:
- description => 'settting_section_example.description'. Utiliza la traducción, buscando en el translation_domain definido.
- translation_domain => 'cms', //Dominio de las traducciones.
- icon => 'fa-arrow-circle-right', //FontAwesome ícono.
- role  => 'ROLE_WS_SITE', //Role que debe tener el usuario para poder acceder.
- order  => 50. //Valor entero que ordena a la sección.

En caso de no definir los campos opcionales, se utilizan los siguientes:
```php
    'description' => '',
    'translation_domain' => 'ws_cms_setting',
    'icon' => 'fa-cog',
    'role'  => 'ROLE_WS_SITE',
    'order'  => 50
```

Ejemplo de una Sección con todos los campos definidos:

```php
    $redirectSection = new Section(
        'redirect',
        'redirections.settings.section.name',
        [
            'description' => 'redirections.settings.section.description',
            'translation_domain' => 'ws_cms_seo',
            'icon' => 'fa-arrow-circle-right',
            'role'  => 'ROLE_WS_SEO_SETTING_REDIRECTION',
            'order'  => 50
        ]
    );
```

## Grupo
Proseguimos a configurar nuestro Grupo, que va a pertenecer a la Sesión antes declarada.

Los grupos se representan con la clase: **WS\Core\Library\Setting\Definition\Group**


**Campos obligatorios**:
- code. De tipo string, En minúscula y utilizando guiones bajos como espacios. Ejemplo: settting_group_example
- name. De tipo string: Utiliza el archivo de traducciones, buscando en el translation_domain definido mas abajo, ejemplo: setting.group.example.name

**Campos opcionales**:
- description => 'settting_group_example.description'. Utiliza la traducción, buscando en el translation_domain definido.
- translation_domain => 'cms', //Dominio de las traducciones.
- order  => 50. //Valor entero que representa el orden.

Ejemplo de un Grupo:
```php
    $redirectGroup = new Group(
        'redirections',
        'redirections.settings.group.redirections.name',
        [
            'translation_domain' => 'ws_cms_seo',
            'description' => 'redirections.settings.group.redirections.description',
            'order' => 1,
        ]
    );
`````  

Agregamos el grupo a la sección:
```php
$redirectSection->addGroup($redirectGroup);
`````

## Setting

Las settings son representadas por el objeto: WS\Core\Library\Setting\Definition\Setting

Las mismas pueden ser de los siguientes tipos:
- boolean, (true or false).
- multiple, (selector de opciones).
- textarea
- text

**Campos obligatorios**:
- code. De tipo string: minúscula y guión bajo en espacios, ejemplo: settting_group_example
- name. De tipo string: Utiliza el archivo de traducciones, buscando en el translation_domain definido mas abajo.

**Campos opcionales**:
- description => 'settting_group_example.description',
- translation_domain => 'cms'
- order  => 50. Valor entero para el orden de los settings dentro de su grupo.
- required => true/false.
      
Ejemplo de setting:
```php
$redirectSetting = new Setting(
            'site_general_enable_redirection',
            'redirections.general.settings.setting.site_general_enable_redirection.name',
            'boolean',
            [
                'translation_domain' => 'ws_cms_seo',
                'required' => false,
                'description' => 'redirections.general.settings.setting.site_general_enable_redirection.description',
                'default' => true
            ]
        );
```

Agregamos nuestro setting al grupo:
```php
$redirectGroup->addSetting($redirectSetting);
`````

Finalmente, retornamos el array que contiene nuestra Sección:
```php
return [$redirectSection]
```

Taguear nuestro servicio con el tag: **ws.setting_definition**

```php
    App\Service\SettingDefinitionService:
        tags:
            - { name: ws.setting_definition, priority: 512 }
```

Ejemplo Servicio completo:
```php
<?php

namespace App\Service;

use WS\Core\Library\Setting\SettingDefinitionInterface;
use WS\Core\Library\Setting\Definition\Group;
use WS\Core\Library\Setting\Definition\Section;
use WS\Core\Library\Setting\Definition\Setting;

class SettingDefinitionService implements SettingDefinitionInterface
{
    public function getSettingsDefinition(): array
    {
        $contactSection = new Section(
            'contact',
            'contact.settings.section.name',
            [
                'description' => 'contact.settings.section.description',
                'translation_domain' => 'cms',
                'icon' => 'fa-envelope',
                'role'  => 'ROLE_WS_SITE',
                'order'  => 50
            ]
        );

        $contactGroup = new Group(
            'contact',
            'contact.settings.group.name',
            [
                'translation_domain' => 'cms',
            ]
        );
        $contactSection->addGroup($contactGroup);

        $contactSetting = new Setting(
            'contact_email',
            'contact.settings.setting.name',
            SettingDefinitionInterface::SETTING_TEXT,
            [
                'translation_domain' => 'cms',
                'required' => false,
            ]
        );
        $contactGroup->addSetting($contactSetting);

        return [$contactSection];
    }
}
```

