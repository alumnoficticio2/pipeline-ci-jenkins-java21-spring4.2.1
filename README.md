# Pipeline-jenkins-java

Repositorio para el laboratorio de CI con Jenkins

## Descripción del laboratorio

En este laboratorio el alumno aprenderá los fundamentos de los pipelines de Jenkins y configurará un pipeline sencillo
para una aplicación Java con Spring Boot y Maven. Se conectará Github con Jenkins mediante *hooks* de forma que cada vez
que se realice un commit en el repositorio se ejecute de forma automática el pipeline de Jenkins.

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## Configuración del servidor de CI

Configuraciones iniciales. En la cloudshell de Azure habilitamos estos proveedores para poder en los siguiente pasos hacer uso de máquinas virtuales.

```
az provider register --namespace Microsoft.CloudShell
az provider register --namespace Microsoft.Compute
```


En la cloudshell de Azure, subimos el fichero jenkins-init-java25.sh a la shell de Azure clickando en Manage files/Upload. A continuación ejecutamos los siguientes comandos:

```SHELL
# creamos una carpeta nueva 
mkdir jenkins-get-started

# movemos el fichero a la carpeta
mv jenkins-init-java25.sh jenkins-get-started

# cambiamos de carpeta
cd jenkins-get-started

# creamos un nuevo grupo de recursos en azure
az group create --name jenkinsems-rg --location spaincentral

# creamos una máquina virtual
az vm create \
  --resource-group jenkinsems-rg \
  --name jenkinsems-vm \
  --image Ubuntu2404 \
  --admin-username jenkinsuser \
  --admin-password PASSWORD-12-32CARACTERES-MAY-MIN-NUMERO-CARACTERESESPECIALES \
  --generate-ssh-keys \
  --public-ip-sku Standard \
  --custom-data jenkins-init-java25.sh \
  --size Standard_B2s_v2

#abrimos el puerto 8080
az vm open-port --resource-group jenkinsems-rg --name jenkinsems-vm --port 8080 --priority 1010

# conexion por ssh, si nos pide confirmación de fingerprint decir que sí, e introducir la contraseña
ssh jenkinsuser@<ip>

# mostrar el contenido del fichero por pantalla
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

<!--## Configuración del JDK en Jenkins

El servidor usa Java 25, que también compila el proyecto (Spring Boot 4, Java 21 o superior). En *Manage Jenkins -> Tools -> JDK installations*, añade un JDK
con el nombre `jdk_25` (el que usa el `Jenkinsfile`), desmarca la instalación automática e indica como `JAVA_HOME`
la ruta `/usr/lib/jvm/temurin-25-jdk-amd64`.-->

## Resolución de problemas con la suscripción de Estudiantes 

Las suscripciones de Estudiante de forma aleaotoria tienen limitaciones:
- Limitación del tipo de suscripción/cuotas o del proveedor del recurso (Microsoft.Compute). Para comprobar las localizaciones disponibles:
```SHELL
  az provider show -n Microsoft.Compute \
  --query "resourceTypes[?resourceType=='virtualMachines'].locations[]" -o tsv
```

- Si este comando lista localizaciones como la usada en el tutorial ("Spain Central") y aún así el comando falla, se debe a limitaciones en la localizaciones permitidas en tu suscripción según Azure Policy. Con el siguiente script vamos a listar
todas las regiones “Physical” disponibles en tu suscripción y marcar si están permitidas por Policy (si no se encuentra ninguna allowlist, asume todas permitidas por policy):

```SHELL
az policy assignment list  --subscription $(az account show --query id -o tsv)  --query "[?parameters.listOfAllowedLocations.value!=null].parameters.listOfAllowedLocations.value[]"  -o tsv
```

Una vez hemos determinado las localizaciones disponibles, podemos crear la MV indicando una de esas localizaciones permitidas, por ejemplo switzerlandnorth
```SHELL
az vm create \
  --resource-group jenkinsems-rg \
  --name jenkinsems-vm \
  --image Ubuntu2404 \
  --admin-username jenkinsuser \
  --admin-password PASSWORD-12-32CARACTERES-MAY-MIN-NUMERO-CARACTERESESPECIALES \
  --generate-ssh-keys \
  --public-ip-sku Standard \
  --custom-data jenkins-init-java25.sh \
  --size Standard_B2s_v2 \
  --location switzerlandnorth
```
## Resolución de problemas con el servidor Jenkins

Conectado por ssh a la máquina virtual, ejecuta el siguiente comando, si obtienes este WARNING el script no llegó a la máquina, es decir, la máquina recibió el texto jenkins-init-java25.sh en lugar del contenido del fichero. Es lo que hace az vm create cuando no encuentra el fichero de --custom-data en la carpeta actual: no da error y envía el nombre tal cual. Por eso no se instaló ni Java ni Jenkins. No es un problema de la versión de Jenkins. 
```SHELL
jenkinsuser@jenkinsems-vm:~$ sudo cloud-init status --wait --long
status: done
extended_status: degraded done
boot_status_code: enabled-by-generator
last_update: Thu, 01 Jan 1970 00:00:18 +0000
detail: DataSourceAzure [seed=/dev/sr0]
errors: []
recoverable_errors:
WARNING:
        - Unhandled non-multipart (text/x-not-multipart) userdata: 'b'jenkins-init-java25.sh'...'
```
La solución, sin recrear la máquina: 
1. En la Cloud Shell (no dentro de la máquina), cambiando <ip> por la IP pública:
```SHELL
scp ~/jenkins-get-started/jenkins-init-java25.sh jenkinsuser@<ip>:~/
```

2. Conéctate por ssh a la máquina donde has instalado Jenkins
```SHELL
ssh jenkinsuser@<ip>
sudo bash jenkins-init-java25.sh
```

3. Tardará unos minutos. Cuando ponga completed successfully, muestra la contraseña:
```SHELL
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```


Si no obtuviste ese error, conectado por ssh a la máquina donde has instalado Jenkins:

1. Comprueba si el servicio está instalado Jenkins normalmente se ejecuta como un servicio:
```SHELL
systemctl status jenkins
```
Si está instalado, verás información del servicio (active, running, stopped, etc.).
Si no está instalado, te dirá: Unit jenkins.service could not be found.

2. Busca el paquete instalado
```SHELL
dpkg -l | grep jenkins
```
Si aparece una línea con jenkins, está instalado mediante dpkg/apt.
Si no aparece nada, probablemente no esté instalado por ese método.

3. Comprueba si existe el ejecutable

```SHELL
which jenkins
o
whereis jenkins
```
Si devuelve una ruta (por ejemplo /usr/bin/jenkins), está instalado.
Si no devuelve nada útil, no está instalado.

4. Comprueba si el puerto por defecto está activo
Jenkins suele ejecutarse en http://localhost:8080 Puedes verificar si algo está escuchando en ese puerto:
```SHELL
sudo lsof -i :8080
```
Si aparece un proceso llamado java o jenkins, entonces Jenkins está activo.

## Borrar grupo de recursos
```SHELL
az group delete -n jenkinsems-rg --yes --no-wait
```
