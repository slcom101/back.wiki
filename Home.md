1. End Point POST
Url: http://127.0.0.1:8000/api/parqueadero
Campos Requeridos:
{
    "cedula": [
        "The cedula field is required."
    ],
    "nombre": [
        "The nombre field is required."
    ],
    "apellido": [
        "The apellido field is required."
    ],
    "placa": [
        "The placa field is required."
    ],
    "marca": [
        "The marca field is required."
    ],
    "tipo": [
        "The tipo field is required."
    ]
}



2. End Point GET
http://127.0.0.1:8000/api/parqueadero
Devuelve una lista de la cantidad de vehículos registrados por cada marca