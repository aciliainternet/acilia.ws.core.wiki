## Introducción
El _sidebar_ (menú lateral del CMS) es gestionado en _WideStand_ a través de clases PHP que se registran como servicios en WSCore, y que detallan la información necesaria para que el menú lateral pueda ser "renderizado".

La aplicación puede definir un servicio de este tipo para registrar nuevos elementos al menú, o incluso editar y/o eliminar parte del menú existente.

## Registro del servicio
Para registrar el servicio solo hace falta crearlo y hacer que extienda de la interfaz `\WS\Core\Library\Sidebar\SidebarDefinitionInterface`.

```php
<?php

namespace App\Library\CMS\Sidebar;

use WS\Core\Library\Sidebar\SidebarDefinition;
use WS\Core\Library\Sidebar\SidebarDefinitionInterface;

class SidebarDefinitionService implements SidebarDefinitionInterface
{
    public function getSidebarDefinition(): array
    {
...
```

## ¿Cómo funciona?
El servicio debe implementar el método `public function getSidebarDefinition(): array`.
Este método debe devolver un array de objetos `SidebarDefinition`, donde cada objeto representa un elemento a añadir en el menú.

### ¿Cómo añadir un elemento al sidebar?
Para añadir un elemento _Dashboard_ al sidebar, se debe hacer lo siguiente:

```php
public function getSidebarDefinition(): array
{
    // dashboard menu
    $dashboardNode = new SidebarDefinition(
         'dashboard',
         'dashboard.menu',
         [
             'route_name' => 'cms_dashboard'
         ],
         [
             'roles' => ['ROLE_APP_SOLUTION_VIEW'],
             'icon' => 'fa-tachometer-alt',
             'collapsed_routes' => ['cms_dashboard'],
             'order' => 1
        ]
    );

    return [
        $dashboardNode,
    ];
}
```
Para crear un objeto de tipo `SidebarDefinition` se debe proveer de forma obligatoria la siguiente información:
* Un código de tipo string identificatorio del elemento a añadir al menú.
* El título a mostrar en el menú.

Opcionalmente se puede indicar la siguiente información:
* La ruta a la que debe redirigir el menu cuando es cliqueado. La ruta puede ser null, en caso de que el menú num redirija, o de un array con la información de la ruta:
```php
    [
        'route_name' => 'route_name',
        'route_options' => ['foo' => $bar],
    ]
```
* Un array con las siguientes opciones:
  * Roles para los que el menú debe ser desplegado.
  * Dominio de traducción para la etiqueta del menú.
  * Indicador si el menú es contenedor de submenúes.
  * Ícono para mostrar asociado al menú.
  * Orden en el que se desea mostrar el menú (de arriba hacia abajo).
  * Rutas o prefijo de rutas para los que el menú será mostrado como activo

```php
[
    'roles' => ['ROLE_1', 'ROLE_2'],
    'translation_domain' => 'messages',
    'container' => SidebarDefinition::SIDEBAR_CONTAINER,
    'icon' => 'fa-cogs',
    'order' => 6,
    'collapsed_routes' => ['ws_setting_']
]
```

### ¿Cómo modificar un elemento del sidebar?
Para modificar un elemento del sidebar, se debe inyectar el servicio `WS\Core\Service\SidebarService` del bundle WSCore, que nos permite manipular todos los elementos del menu.

Este servicio expone un método llamado `getSidebarDefinition` al que le podemos indicar el código del elemento a obtener, y nos devuelve el objeto `SidebarDefinition` que se puede modificar posteriormente.

```php
class SidebarDefinitionService implements SidebarDefinitionInterface
{
    public function __construct(private SidebarService $sidebarService)
    {
    }

    public function getSidebarDefinition(): array
    {
        // get the editorial node
        $editorialNode = $this->sidebarService->getSidebarDefinition('editorial');
        $editorialNode
            ->addRole('ROLE_JOB_VIEW')
            ->addCollapsedRoute('job_');

        // get the editorial/article node
        $editorialNode = $this->sidebarService->getSidebarDefinition('editorial', 'article');

```

### ¿Cómo modificar un elemento del sidebar?
El servicio `WS\Core\Service\SidebarService` también expone un método para eliminar un elemento del sidebar.

```php
    public function getSidebarDefinition(): array
    {
        // remove editorial node
        $this->sidebarService->removeSidebarDefinition('editorial');
```