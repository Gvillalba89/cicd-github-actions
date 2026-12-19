# cicd-github-actions

Proyecto introductorio para aprender los fundamentos de **CI/CD con GitHub Actions**. Sirve como ejemplo de cómo automatizar una secuencia sencilla ante cambios en el repositorio.

## Propósito y perfil

Está orientado a personas que comienzan con DevOps, estudiantes, desarrolladores y administradores de sistemas que quieren conocer pipelines automatizados. Como proyecto de portfolio, demuestra conceptos iniciales; no representa todavía una solución de producción.

## Tecnologías actuales

- **Bash:** `hello.sh` imprime un mensaje en la consola.
- **GitHub Actions:** `.github/workflows/pipeline.yml` define y ejecuta el workflow.
- **Ubuntu:** los jobs se ejecutan en runners `ubuntu-latest`.

## Flujo del pipeline

El workflow se activa con un `push` a la rama `main` y ejecuta estas etapas en orden:

1. **Test:** etapa simulada; imprime un mensaje, pero aún no ejecuta pruebas reales.
2. **Build:** etapa simulada; no compila ni empaqueta una aplicación.
3. **Deploy:** ejecuta `bash hello.sh`. Es una demostración, no un despliegue a un servidor o servicio cloud.

## Qué conceptos DevOps ilustra

- Automatización ante cambios en Git.
- Definición de workflows mediante YAML.
- Separación y orden de etapas de CI/CD.
- Uso de runners Linux y ejecución de scripts Bash.

Un perfil DevOps también suele trabajar con Linux y redes, contenedores, infraestructura como código, servicios cloud, gestión de secretos, observabilidad, seguridad, backups y respuesta a incidentes. Este repositorio, por su alcance actual, no demuestra todavía esas competencias.

## Posible evolución en Azure

El flujo podría implementarse con **Azure DevOps Pipelines** o conservar GitHub Actions e integrarse con Azure. Para una aplicación real, el pipeline ejecutaría pruebas, construiría un artefacto o imagen y lo desplegaría en un servicio elegido, como Azure App Service, Azure Container Apps o AKS. Las credenciales deberían gestionarse de forma segura, preferentemente con federación de identidad, y no guardarse en el código.

Actualmente el repositorio **no utiliza Azure** ni realiza un despliegue cloud. La elección del servicio dependería del tipo de aplicación y sus requisitos.

## Mejoras recomendadas

1. Reemplazar los pasos simulados por pruebas automatizadas y una compilación real.
2. Publicar y versionar un artefacto; separar los entornos de prueba y producción.
3. Añadir análisis de seguridad y dependencias, y gestionar permisos y secretos con mínimo privilegio.
4. Incorporar aprobaciones, estrategia de rollback y observabilidad al agregar un despliegue real.
5. Como ampliación, empaquetar la aplicación con Docker y definir infraestructura con Terraform o Bicep si el caso lo requiere.
