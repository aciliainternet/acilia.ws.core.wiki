WS ofrece la posibilidad de exportar los listados de las entidades y además de definir formatos de exportación.

## Indicar el contenido a exportar
Lo primero que se debe hacer es que el servicio que gestiona el contenido a registrar implemente la interfaz `WS\Core\Library\DataExport\DataExportInterface`.

Esta interfaz solicita que se implemente un único método:
* public function getDataExport(string $filter = '', string $sort = '', string $dir = ''): DataExport;

Este método recibe los filtros y la ordenación del listado del CRUD y devuelve un objeto `WS\Core\Library\DataExport\DataExport` con el contenido a exportar.
El objeto `DataExport` debe ser construido con un array con la cabecera del reporte y un array con el contenido del mismo.

Para este ejemplo usaremos la entidad _Job_ y el servicio que la gestiona _JobService_.
```php 

use WS\Core\Library\CRUD\AbstractService;
use WS\Core\Library\DataExport\DataExport;
use WS\Core\Library\DataExport\DataExportInterface;

class JobService extends AbstractService implements DataExportInterface
{
    public function getDataExport(string $filter = '', string $sort = '', string $dir = ''): DataExport
    {
        $headers = ['id', 'title', 'category'];

        if ($sort) {
            if (!in_array($sort, $this->getSortFields())) {
                throw new \Exception('Sort by this field is not allowed');
            }
            $orderBy = [(string) $sort => $dir ? strtoupper($dir) : 'ASC'];
        } else {
            $orderBy = ['id' => 'DESC'];
        }

        $entities = $this->repository->getAll($this->contextService->getDomain(), $filter, $orderBy, 2000, 0);
        foreach ($entities as $entity) {

            $data[] = [
                $entity->getId(),
                $entity->getTitle(),
                $entity->getCategory()->getName(),
            ];
        }

        return new DataExport($headers, $data);
    }
}
```

## Implementar un formato de exportación propio
Para definir un formato de exportación alcanza con definir una clase que implemente la interfaz __DataExportProviderInterface__
`use WS\Core\Library\DataExport\DataExportProviderInterface;`

Esta interfaz solicita que se implementen tres métodos:
* public function getFormat(): string;
* public function export(DataExport $data): string;
* public function headers(): array;

El siguiente es un ejemplo del formato de exportación en CSV.
```php
<?php

namespace WS\Core\Library\DataExport\Provider;

use WS\Core\Library\DataExport\DataExport;
use WS\Core\Library\DataExport\DataExportProviderInterface;

class CsvExportProvider implements DataExportProviderInterface
{
    const EXPORT_FORMAT = 'csv';

    public function getFormat(): string
    {
        return self::EXPORT_FORMAT;
    }

    public function export(DataExport $data): string
    {
        $pointer = fopen('php://temp', 'r+');

        // set CSV header row
        fputcsv($pointer, $data->getHeaders());

        // set CSV data rows
        foreach ($data->getData() as $row) {
            fputcsv($pointer, $row);
        }

        rewind($pointer);
        $data = stream_get_contents($pointer);
        fclose($pointer);

        return $data;
    }

    public function headers(): array
    {
        return [
            ['name' => 'Content-Type', 'value' => 'text/csv']
        ];
    }
}

```