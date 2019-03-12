Este documento describe el proceso técnico para recepcionar y adoptar el código fuente de proyectos del estado en la CARM. Para ello se verificarán los siguientes requisitos:

1. **Licencia abierta**: Los proyectos originales deberán publicarse bajo licencias abiertas *(Apache, MIT, GPL, CC, EUPL)*, que permitan la publicación del código fuente original, y las modificaciones que realicemos en la CARM.

2. **https://github.com/carm-es/**: El proyecto se gestionará en [GitHub](https://github.com/carm-es/), tanto el código fuente como la gestión de bugs *(Issues)* y sprints de entrega *(Projects)*.

3. **Código fuente distribuible**: El código fuente que periódicamente libera el ministerio, se subirá como una rama independiente, de forma que puedan comprobarse fácilmente las diferencias entre una versión y la siguiente, usando la [comparación de ramas de GitHub](https://github.com/carm-es/csvstorage/compare/original-1.2.3...master).
Esto aplicará mientras la liberación sea mediante ZIPs en la Web del [Centro de Transferencia Tecnológica](https://administracionelectronica.gob.es/ctt/ctt) o equivalente: Cuando el código fuente esté disponible en GitHub se hará un ```fork``` del proyecto original.

4. **mvn-repo**: Se creará una rama especial en el repositorio *(llamada ```mvn-repo```)* para instalar todas las dependencias externas (no publicadas en maven-central). El objetivo será que el proyecto pueda construirse autónomamente e independientemente del entorno de desarrollo de la CARM.

5. **docker**: Se añadirá un directorio que permita construir los contenedores docker que faciliten la prueba y ejecución de la aplicación, de forma autónoma e independiente del entorno de explotación de la CARM.

6. **Configuración de la aplicación**: La configuración de los diferentes entornos en la CARM *(desarrollo, pruebas, produccion)* se mantendrá en el [GitLab de la CARM](https://gitlab.carm.es) siguiendo los requisitos del departamento de sistemas, y no se publicarán en GitHub ficheros de configuración, contraseñas, cuentas de acceso, KeyStores, etc que puedan comprometer la seguridad de los sistemas.

7. **Modificaciones sobre el código fuente original**: Cualquier cambio que se realice en la CARM (en la rama ```master```) sobre el código fuente original, deberá estar motivado y asociado a un Issue de GitHub, no generando diferentes commits para cerrar un mismo Issue. Ello facilitará la aplicación de estos mismo cambios en versiones futuras, descartando aquellos que ya vengan integrados.


### Creación del repositorio en GitHub

Para recepcionar un nuevo proyecto desde el estado, el primer paso consistirá en crear el repositorio. Los pasos serán los siguientes:

1. Autenticarse en GitHub con la cuenta  ```carm-es```
2. Ir a la opción de [nuevo repositorio](https://github.com/carm-es?tab=repositories)
3. Escribir el nombre del nuevo repositorio y una breve descripción.
4. Crear el repositorio sin añadir nada más.
5. Añadir invitación como colaborador al usuario ```jenkins-carm```
6. Añadir invitaciones como colaboradores a los desarrolladores que deban trabajar en el proyecto

Una vez hecho esto, ya se estará en condiciones de ejecutar:

```git clone https://github.com/carm-es/PROYECTO.git```

y empezar a añadir ficheros al repositorio. Asegúrese de los primeros ficheros sean:

1. Fichero [```.gitignore```](https://raw.githubusercontent.com/carm-es/csvstorage/master/.gitignore), con el nombre de **ficheros que NO se subirán al repositorio** *(temporales, ficheros de los IDE, resultado de compilaciones, ejecutables, etc)*

2. Fichero [```.gitattributes```](https://raw.githubusercontent.com/carm-es/csvstorage/master/.gitattributes) con la configuración de cómo tratar los distintos tipos de ficheros y los retornos de carro *(conversiones CRLF a LF)*

3. Fichero [```LICENSE```](https://raw.githubusercontent.com/carm-es/csvstorage/master/LICENSE) con la licencia que aplicará al proyecto.

4. Un fichero ```README.md``` que describa brevemente el proyecto.

Después de esto, **suba los cambios al repositorio**:

```
git add .gitignore LICENSE README.md
git add -f .gitattributes

git commit -m "Inicialización de repositorio
Se añaden los primeros ficheros que permiten inicializar el repositorio"

git push origin master

git rm --cached -r .
git reset --hard
```


### Recepción del código fuente

Para mejorar la trazabilidad de todos los cambios que se realicen sobre el proyecto, es muy importante que el **código fuente esté siempre formateado con las mismas reglas de estilo**:

* Mismo formato de ficheros (**UTF8**)
* Mismo formato de fin de línea (**estilo UNIX**)
* Espaciado en tabulaciones fijo, declaración de funciones, etc. 

Para conseguirlo, nos ayudaremos de la *hoja de estilo para Java de Google*, y de la configuración de los ficheros ```.gitignore``` y ```.gitattributes```, que se habrán añadido en el primer commit.

En este punto, se debe añadir la primera versión del código fuente del proyecto, formateándolo con el estilo que se aplicará al proyecto. Para ello, podrá partir del siguiente ```pom.xml``` que podrá guardar en ```/etc/maven/pom.xml```:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd"> 
  <modelVersion>4.0.0</modelVersion>
  <groupId>es.carm.pruebas</groupId>
  <artifactId>formateador</artifactId>
  <version>0.1-SNAPSHOT</version>
  <packaging>pom</packaging>

  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <maven.compiler.source>1.7</maven.compiler.source>
    <maven.compiler.target>1.7</maven.compiler.target>
  </properties>

  <build>
    <pluginManagement>
      <plugins>
        <!-- Formateo de código fuente -->
        <plugin>
          <groupId>net.revelc.code.formatter</groupId>
          <artifactId>formatter-maven-plugin</artifactId>
          <version>2.8.1</version>
	  <configuration>
            <configFile>/etc/maven/eclipse-java-google-style.xml</configFile>
            <lineEnding>LF</lineEnding>
	    <directories>
              <directory>${basedir}</directory>
            </directories>
	    <excludes>
               <exclude>**/*.html</exclude>
            </excludes>
          </configuration>
        </plugin>
      </plugins>
    </pluginManagement>
    <plugins>
      <!-- Por defecto, que formatee el código fuente -->
      <plugin>
        <groupId>net.revelc.code.formatter</groupId>
        <artifactId>formatter-maven-plugin</artifactId>
        <executions>
          <execution>
            <goals>
              <goal>format</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>

</project>
```

... y de una hoja de estilo básica:


```bash
wget https://raw.githubusercontent.com/carm-es/csvstorage/master/.mvn/eclipse-java-google-style.xml -O /etc/maven/eclipse-java-google-style.xml
```

A partir de estos ficheros podrá descomprimir el código fuente del proyecto en el directorio de trabajo, y aplicar estos estilos:

```bash
cd DIRECTORIO_DE_TRABAJO_DONDE_HICIMOS_CLONE_DE_GITHUB
git checkout master

unzip ~/Descargas/PROYECTO-src-XXX.zip
mv PROYECTO-src-XXX/* .
rmdir PROYECTO-src-XXX

cp /etc/maven/pom.xml .
mvn net.revelc.code.formatter:formatter-maven-plugin:format
rm pom.xml


# Revisar si aún quedan ficheros en formato NO-UTF8
find * -type f -exec file --mime-encoding {} \; \
| grep -v ': utf-8' \
| grep -v ': binary' \
| grep -v ': us-ascii'

# Estos ficheros habrá que editarlos con un editor y convertirlos a UTF8 con formato de LF (retornos de carro UNIX)


git add *

git commit -m "Añadida la versión distribuible XXX
Se añade el contenido del fichero PROYECTO-src-XXX.zip, descargada desde https://administracionelectronica.gob.es/ctt/YYYYYY/descargas y después de haber procesado el código fuente para:

* Aplicar estilo de Google al código fuente Java
* Evitar ficheros errores en la codificación UTF8 de los ficheros"


git push -u origin master

```


### Versiones originales en ramas independientes

Llegado este punto, deberíamos tener en la rama ```master``` el código fuente original (ya formateado) y los ficheros ```LICENSE```, ```README.md``` y los ```.git*```, momento que se aprovechará para generar una nueva rama en la que NO se realizarán cambios, y que servirá de base para poder comparar futuras versiones del distribuible.

```
git checkout -b original-XXX
git push origin original-XXX

git checkout master
git tag -a PROYECTO-XXX -m "Versión original distribuible v.XXX del Ministerio (liberada en noviembre 2018)"
git push origin --tags
```
