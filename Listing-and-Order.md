Los listados para cada entidad son 100% personalizables. Se puede añadir los elementos a desplegar en el listado, indicar si deben mostrarse utilizando cierto filtro de twig, y se puede indicar qué campos se usarán para ordenar el contenido. Esta definición se realiza en la propia entidad.

Para utilizar estas funcionalidades Widestand define dos atributos: 
* `WS\ListField`
* `WS\SortField`

```php
class Job
{

    #[WS\ListField]
    #[Assert\NotBlank]
    #[Assert\Length(max: 128)]
    #[ORM\Column(name: 'job_title', type: Types::STRING, length: 128)]
    private string $title;

    #[WS\ListField, WS\SortField]
    #[Assert\NotBlank]
    #[Assert\Length(max: 128)]
    #[ORM\Column(name: 'job_area', type: Types::STRING, length: 128)]
    private string $area;

...
```