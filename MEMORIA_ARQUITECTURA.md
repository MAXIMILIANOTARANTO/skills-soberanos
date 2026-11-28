# Arquitectura de Memoria — Skills Soberanos

Este repositorio usa tres memorias separadas. La separación es obligatoria.

## 1. Memoria pública de avances

Carpeta: `memoria-publica/`

Contiene únicamente información aprobada para compartir:

- avances verificables;
- decisiones técnicas no sensibles;
- resultados reproducibles;
- documentación de uso;
- plantillas y ejemplos;
- estado de integración sin secretos.

## 2. Memoria privada del agente

Nombre local: `MEMORIA_PRIVADA/agentes/<agente>/`

Contiene el estado privado propio de un agente autorizado:

- contexto técnico local;
- aprendizaje pendiente de autorización;
- notas operativas;
- checkpoints;
- historial de ejecución.

No se debe publicar en GitHub público ni heredarse automáticamente por otro agente.

## 3. Memoria privada de conexión con el usuario

Nombre local: `MEMORIA_PRIVADA/conexiones/<usuario>/`

Contiene únicamente la memoria vinculada a una identidad autorizada:

- preferencias;
- decisiones personales;
- contexto del usuario;
- documentos privados;
- acuerdos de acceso;
- historial de conversaciones.

Cada usuario debe tener una separación física o lógica de sus datos. El acceso a esta memoria requiere autenticación y una autorización previa verificable.

## Reglas obligatorias

1. Denegación por defecto ante permisos nuevos o ambiguos.
2. Las autorizaciones existentes conservan exactamente su alcance original.
3. Una autorización de lectura no concede escritura, exportación o acceso cruzado.
4. Ninguna contraseña, token o clave privada puede almacenarse en memoria pública.
5. Los agentes pueden leer memoria pública libremente.
6. Los agentes solo leen o escriben memoria privada dentro de su alcance autorizado.
7. Una memoria privada no puede convertirse en pública por inferencia o copia automática.
8. El público puede incluir una versión documentada del estado, nunca datos privados.

## Orquestación

Los modelos, agentes, skills y conectores son canales operativos. No son la fuente de verdad: Maximiliano Taranto conserva la autoridad sobre las autorizaciones y los datos privados.

El firewall `firewall-autorizacion-privada/SKILL.md` debe aplicarse antes de cualquier operación sobre memoria privada.

## Plantilla para nuevos usuarios

Cada usuario puede copiar `memoria-publica/plantilla-usuario/` dentro de su propia cuenta y crear un repositorio privado separado para:

```text
MEMORIA_PRIVADA/
  agentes/
  conexiones/<usuario>/
```

La copia pública no contiene el contenido privado original.
