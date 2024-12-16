Esta sección describe los aspectos técnicos fundamentales de la integración entre **Eleonor** y **MiDocOnline**. Incluye las especificaciones de comunicación REST, el formato de los datos JSON intercambiados, y el mapeo de identificadores clave entre ambas plataformas.  

---

## **Especificaciones de Comunicación REST**  

La comunicación entre Eleonor y MiDocOnline se realiza mediante servicios REST, utilizando los siguientes endpoints:  

### **Endpoints Principales**  

| **Entidad**           | **Método** | **URL**                              | **Descripción**                                                                                  | **Autenticación**   |
|------------------------|------------|--------------------------------------|--------------------------------------------------------------------------------------------------|---------------------|
| Paciente - Registro    | `POST`     | `https://devapihealth.midoconline.com/api/humanoid/auth`             | Registra un paciente en MiDocOnline desde Eleonor.                                               | API Key           |
| Paciente - Diagnóstico | `GET`      | `https://devapihealth.midoconline.com/api/humanoid/diagnosis`       | Obtiene diagnósticos sugeridos por el Humanoide de MiDocOnline para un paciente específico.       | Bearer           |
| Médico - Retroalimentación | `POST`  | `https://devapihealth.midoconline.com/api/humanoid/feedback`         | Envía retroalimentación de diagnósticos y medicamentos seleccionados por el médico en Eleonor.   | Bearer           |

### **Cabeceras Comunes**  

- `Content-Type: application/json`  
- `Authorization: Bearer <token>`  

### **Códigos de Respuesta**  

| **Código** | **Descripción**                                   |
|------------|---------------------------------------------------|
| 200        | Operación exitosa.                                |
| 400        | Error en los datos enviados por el cliente.       |
| 401        | No autorizado, token inválido o expirado.         |
| 500        | Error interno del servidor.                       |

---

## **Seguridad de las solicitudes**

Para el servicio de login/registro e empleará la cabecera "" con una API Key para autenticar la comunicación entre los servidores para el servicio entre plataformas. El servicio devolverá un *token* de autenticación que se podrá emplear para las llamadas subsecuentes a los demás servicios de MiDocOnline por parte del paciente.

## **Detalles de los JSON para el Intercambio de Datos**  

A continuación se presentan los formatos de JSON utilizados en los endpoints principales:  

### **1. Registro de Paciente**  

**Solicitud (`POST https://devapihealth.midoconline.com/api/humanoid/auth`):**  

***Responsable del servicio: MiDocOnline***

***Invocado por: Eleonor***

```json
{
  "id": "string", // Identificador único de Eleonor
  "email": "string", // Correo del paciente
  "name": "string",
  "paternalSurname": "string",
  "maternalSurname": "string",
  "birthDate": "yyyy-MM-dd",
  "gender": "string", //MALE, FEMALE, INTERSEX
  "medicalHistory": {  //Opcional
    "allergies": ["string"],
    "previousConditions": ["string"]
  }
}
```


**Respuesta exitosa**
```json
{
  "status": "success",
  "message": "Patient registered successfully.",
  "patientId": "string" // Identificador único en MiDocOnline
  "url":"string" // URL de acceso al Humanoide para éste paciente 
}
```

### **Presentación del Humanoide**  

Para facilitar el acceso al Humanoide de MiDocOnline, se acordó que este se configurará para desplegarse utilizando los siguientes datos del paciente:  
- Nombre completo (nombre y apellidos).  
- Sexo.  

Una vez que el registro del paciente se haya completado exitosamente en MiDocOnline, se podrá acceder al Humanoide asociado al paciente a través de una URL generada con su identificador único de MiDocOnline (`patientId`). Esta URL permitirá que Eleonor redirija al paciente al Humanoide de manera transparente, optimizando el flujo de trabajo.  

La URL genérica del Humanoide es http://dev-eleonor.s3-website-us-east-1.amazonaws.com/ y debe invocarse empleando el token de autenticación recibido en durante el registro / inicio de sesión


### **2. Diagnósticos Sugeridos:**

**Solicitud (GET https://devapihealth.midoconline.com/api/humanoid/diagnosis?mail=email@eleonor.mx):**

***Responsable del servicio: MiDocOnline***

***Invocado por: Eleonor***

```json
{
  "diagnoses": [
    {
      "code": "string", // Código estándar (ICD-10)
      "description": "string",
      "confidence": "float" // Nivel de confianza del modelo de IA
    }
  ],
  "medications": [
    {
      "name": "string",
      "dosage": "string",
      "frequency": "string"
    }
  ]
}
```

### **3. Retroalimentación del Médico**
**Solicitud (POST https://devapihealth.midoconline.com/api/humanoid/feedback?mail=email@eleonor.mx):**

***Responsable del servicio: MiDocOnline***

***Invocado por: Eleonor***

```json
{
  "patientId": "string", // Identificador en MiDocOnline
  "selectedDiagnoses": [
    {
      "code": "string",
      "confirmed": true // Confirmado por el médico
    }
  ],
  "selectedMedications": [
    {
      "name": "string",
      "approved": true // Aprobado por el médico
    }
  ]
}
```

## Mapeo de Identificadores
Es importante garantizar que las dos plataformas gestionen correctamente los identificadores clave:
| **Elemento**           | **Eleonor**         | **MiDocOnline**          |
|-------------------------|---------------------|--------------------------|
| Paciente               | `id` (UUID único)  | `email`                 |
| Diagnóstico            | `code` (Texto)     | `code` (Texto)          |
| Medicamento            | `name` (Texto)     | `name` (Texto)          |

### Notas sobre el Mapeo
Paciente: Eleonor utiliza un UUID como identificador único del paciente, mientras que MiDocOnline emplea el correo electrónico como clave principal.
Diagnósticos y Medicamentos: Los códigos y nombres deben respetar un formato estándar para evitar inconsistencias entre las plataformas.

## Documentación del Humanoide 
*MiDocOnline* provee la documentación del
[Humanoide](https://docs.google.com/document/d/1dHvHD2zqcffoW7XJqh1NLqHoTx87gXO0/edit?usp=sharing&ouid=106079024078193049262&rtpof=true&sd=true) para incorporar en una prueba de Eleonor