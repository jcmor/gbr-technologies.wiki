* nombre del método en el controlador: Debe iniciar con un verbo HTTP
* nombre del método y de la ruta: Debe usarse lowerCamelCase
* nombre del método después del verbon HTTP: Debe ser igual al nombre de la ruta después del resource
* para consumir la ruta: Debe hacerse en mínusculas y separar con guión medio.

Ejemplo:

'postServiceUnitsVehicles' => 'api.resource.serviceUnitsVehicles' # /api/resource/service-units-vehicles

Route::controller('resource', 'ResourceController', [ <br>
        'getUnit' => 'api.resource.unit', <br>
        'postServicesAll' => 'api.resource.servicesAll',<br>
    ]);