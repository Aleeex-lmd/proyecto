# Diseño e Implementación de una Infraestructura de Despliegue Continuo con GitOps y ArgoCD en Kubernetes (K8s) sobre una Base No Convencional y un Kernel Optimizado de Baja Latencia

## Indice


---


## Introducción

### Introducción al sistema operativo

Primero comenzaremos por lo más básico, el sistema operativo, la base de la mayoría de proyectos y lo que los definen. Para este proyecto estaremos usando **[Ryoku](https://ryoku.dev)**, una distribución de Linux la cual usa como base Arch Linux, pero a diferencia de este es mucho más sencillo de instalar, al igual que otras alternativas como Omarchy, las cuales facilitan mucho la instalación, configuración y uso de estos sistemas operativos para la gente que no tiene un conocimiento tan elevado de la informática.

Las razones que me han hecho elegir esto frente a otras alternativas como pueden llegar a ser Omarchy, EndeavourOS o directamente, un Arch puro con dotfiles, son principalmente su estética brutalista japonesa, sumada a su perfecta sinergia con varias aplicaciones propias que permiten un excelente manejo del sistema. Entre ellas destacan una herramienta propia para cambiar los fondos de pantalla y adaptar el layout completo al fondo y al tema, un reproductor propio que se integra al tema que estemos usando, un agente integrado que permite que la IA ejecute comandos sobre nuestro sistema según lo que le pidamos, un gestor de máquinas virtuales propio y mucho más.

### Introducción al kernel

Ahora que hemos introducido nuestro sistema operativo, toca intrducir el kernel, el cual tambien es muy importante, sobre todo en nuestro proyecto en el cual no queremos solo usarlo sino también demostrar porque es mejor este kernel ultramodificado para tener mejor rendimiento que un kernel convencional.

El kerner que usaremos será el del sistema operativo **[Cachyos](https://cachyos.org/)**, lo que tiene de especial es que es un sistema operativo mayormente dedicado para exprimir al máximo los recursos de cualquier pc que sea decente, esto mayormente suele usarse para gaming pero para este proyecto le daremos otro uso.

Ya que vamos a estar hablando todo el rato de esto, antes de seguir vamos a explicar lo que es un kernel de baja latencia, la latencia es el tiempo de espera entre la orden y su respuesta, por lo que el kernel de baja latencia lo que tiene de novedoso es reduce el scheduler para que cuando llegue una tarea la ejecute de inmediato aunque haya otras en marcha, esto lo explicaremos con más detalle más adelante

### Introducción a kubernetes

Ahora toca el momento de introducir otra herrramienta muy importante en nuestro proyecto como es el caso de kubernete, tambien conocido como k86, kunernetes es la herramienta que se encarga de automatizar tanto el despliegue como la escalabilidad y la gestión de aplicaciones en contenedores.

Kubernetes tiene cosas muy buenas como pueden ser el reinicio de los nodos que fallen sustituyendolos por otros que funcionen bien y reprogramandolos (self reparing), la agrupacion de servidores, ya sean fisicos o virtuales en un solo gurpo organizado, la escalabilidad automatizable y el balanceo de carga asi como el gestor de secretos son una de las muchas cosas que tiene esta herramienta

### Introduccion a GitOps

Gitops una metodologia de trabajo que usa GitHub como fuente central, unas de sus ventajas son:

1. Historial y auditoría total: Si el sistema falla, puedes revisar el historial de Git para ver qué cambio causó el problema.
2. Recuperación ante desastres (Rollback inmediato): Si una actualización rompe el sistema, simplemente regresas a la versión anterior en Git (commit anterior) y la herramienta GitOps reparará el clúster en segundos.
3. Mayor seguridad: Los desarrolladores no necesitan accesos directos ni contraseñas de los servidores de producción; solo necesitan permiso para proponer cambios en Git.


### Introducción a ArgoCD

Y llegamos a la ultima pieza de nuestro proyecto, argocd, la cual se encarga de unir Github y Kubernetes haciendo una sinergia perfecta.

Su trabajo consiste en leer la estructura que tiene descrita en nuestro repositorio GitHub y compararlo con lo que realmente esta bcorriendo en kubernetes, así mismo realizando cambios si fuese necesario. Si un desarrollador sube una nueva versión a Github, ArgoCD lo detecta inmediatamente y actualiza el cluster. Y si alguien por error intenta modificar algo a mano en kubernetes argocd lo corrige al instante.

## Instalacion del sistema operativo

Para instalar ryoku tenemos varias bases entre las cuales se encuentran: arch y cachyos comos bases estables y en version aun experimentales podemos encontrar void linux, fedora y nixos. Nosotros usaremos cachyos como base ya que haremos uso del kernel de baja latencia que nos proporciona cachyos para buestro proyecto asi como algunas de sus mejoras frete a arch linux.

Lo primero que haremos sera intalar ryoku desde su pagina web seleccionando la opcion de cachyos **[Ryoku](https://ryoku.dev)**

Ahora procederemos a explicar su instalacion:

0. Al iniciar la maquina vemos lo sigiuiente que basicamente nos dices que gracias por instalar la iso y que esta no es una live version que es cuando tu puedes probar una iso sin escribir en el disco duro, como si fuera de prueba.

![alt text](img/0.png)

1. Ahora nos sale una pantalla para seleccionar el layout del teclado, yo lo dejare en US ya que el teclado que estoy usando es con la distribucion de teclas US.

![alt text](img/1.png)

2. Depues toca la seleccion de locales, los cuales dejare en español.

![alt text](img/2.png)

3. Ahora viene la parte de la timezone que yo la dejare en que la pille automaticamente en funcion a nuestra ubicacion.

![alt text](img/3.png)

4. En esta parte nos sale la parte de red, pero como es una iso completa en la cual no necesitamos tener que acceder a internet para instalar absolutamente nada por lo cual para lo unico que sirv es para informarnos.

![alt text](img/4.png)

5. La parte que viene ahora es bastante peculiar, pocas isos tienen esto y es el hecho de que te detecte el hardware de tu dispositivo y te recomiende un paquetes de herramientas dependiendo de que estes usando para que le puedas sacar el maximo jugo posible al sistema operativo, habiendo 4 opciones, una para amd puro, uno para intel puro, uno para nvidia que es para gpu nvidia pero si no tienes todo nvidia sino que tienes una gpu amd tambien te ssirve y una poara maquinas virtuales.

![alt text](img/5.png)

6. Ahorea te deja seleccionar, puedes elegir la que quioeras pero lo mejor es elegir la que te estan recomendando ya que es la que mas te va a servir para no tener problemas a futuro con el hardware

![alt text](img/6.png)

7. Ahora toca elegir el compositor, tenemos tre opciones, hyperland, niri y Wayfire, en este caso usaremos niri ya que es con el que me siento mas familiarizados, el resto no los he probado por lo que tampoco puedo explicar las diferenciasd de cada uno o si unos es mejor o peor que otro en x cosa pero bajo mi experiencia personal abundan mucho los atajos de teclado y al ser tiling manager as ventanas no se superponen entre si sino que se van reagrupando en forma de mosaico.

![alt text](img/7.png)

8. Ahora nos toca la parte de elegir nuestro navegador principal, tenemos cuatro opciones en las cxuales se encuentran: firefox, zen browser, chromium o no instalar ninguno, en mi caso elegire zen browser ya que es con el que estoy mas familiarizado.

![alt text](img/8.png)

9. Ahora nos pide elegir una shell para la terminal, elegir tres opciones, fish zsh o fish, yo elegire fish.

![alt text](img/9.png)

10. tras elegir el shell nos toca elegir el gestor de archivos, yo elegire nautilus, el de genome por su estestica.

![alt text](img/10.png)

11. Ahora nos da la opcion de elegir si queremos usar o no rashin que es la ia local que puede ejecutar comandos en nuestra maquina en funcion de lo que le pidamos. Usando hermes que es suagente que a su vez puede integrarse con otras inteligencias artificiales.

![alt text](img/11.png)

12. Aqui nos da la opcion de instalar los paquetes de optimizacion para nuestro sistema operativo, pero como nosostros hemos decidido instalar la version que usa cachyos como base ya lo tenemos integrado por defecto.

![alt text](img/12.png)

13. Ahora sale la parte de herramientas por si queremosquitar alguna de las que salen, yo las dejare todas.

![alt text](img/13.png)

14. En la siguiente ventana nos toca seleccionar el disco en el cual vamos a instalar el sistema operativo.

![alt text](img/14.png)

15. En lo siguiente estaria para si queremos un dual boot o usar todo el disco pero como es una maquina virtual usaremos todo el disco.

![alt text](img/15.png)

16. En la parte de particiones reservaremos 4gb para la bios, quitaremos la swap, y lo de las snapshots, tambien quitaremos lo del home separad y los respaldos ya que no son necesarios.

![alt text](img/16.png)

17. De hostame dejaremos ql que viene por defecto.

![alt text](img/17.png)

18. Ahora creamos la cueta de usuario que administrara esta maquina virtual.

![alt text](img/18.png)

19. En los permisos poemos que se tenga que usar sudo para hacer cambios e el sistema y que no sea una contraseña distinta entre la de root y la de sudo.

![alt text](img/19.png)

20. Nos da la opcion de crear un segundo usuario pero con uno solo es suficiente.

![alt text](img/20.png)

21. Ahora nos da la opcion de que el root quede encriptado co luks pero yo no lo veo necesario asi que seleccionaremos no.

![alt text](img/21.png)

22. Al terminar vemos todo lo que hemos seleccionado y le damos a que si para que empiece.

![alt text](img/22.png)

23. Asi es como se ve mientras seesta instalando el sistema operativo

![alt text](img/23.png)

24. Al terminar de instalar el sistema operativo le damos a que se reinicie.

![alt text](img/24.png)

25. Al entrar vemos esta pestaña de login la cual se podria cambiar en la store que tiene integrada el sistema operativo

![alt text](img/25.png)

26. Al iniciar siempre nos sale esto de loading desktop.

![alt text](img/26.png)

27. Al iniciar esto por primera vez nos sale un breve mensaje de bienvenida.

![alt text](img/27.png)

28. Nos da la eleccion de cambiar la barra superior pero por ahora yo dejare la que esta por defecto.

![alt text](img/28.png)

29. No da la opcion d epersonalizarlo a nuestro gusto pero lo dejaremos como viene por defecto.

![alt text](img/29.png)

30. Nos muestran todos los atajos de teclado que son muy importantes en esta interfaz grafica que estamos usando ya que facilita mucho saberse los atajos de teclado.

![alt text](img/30.png)

31. Y tras esto acabamos la configuracion de bienvenida.

![alt text](img/31.png)

32. Asi es como se ve nuestro sistema operativo sin ninguna personalizacion.

![alt text](img/32.png)

33. Y tras la personalizacion nos quedaria de la siguiente forma, como se puede ver dista bastate del anterior, y eso es gracias a la enorme personalizacion que tiene esto sistema operativo

![alt text](img/33.png)


## Instalacion y configuracion de kernel **[Cachyos](https://cachyos.org/)**

### Caracteristicas del kernel **[Cachyos](https://cachyos.org/)**

#### Optimizaciones de Rendimiento

* **Compilación Avanzada:** `PKGBUILD` altamente personalizable con soporte para compiladores GCC y Clang.
* **Optimización en Tiempo de Enlazado (LTO):** Clang ThinLTO activado por defecto en el paquete principal `linux-cachyos`.
* **ThinLTO Distribuido:** Soporte para compilaciones distribuidas de Clang ThinLTO para acelerar la compilación del kernel.
* **Optimización Guiada por Perfil:** Perfilado AutoFDO en el kernel por defecto para una generación de código óptima.
* **Integridad de Flujo de Control del Kernel (kCFI):** Disponible al usar LLVM para una seguridad mejorada.
* **Opciones de Frecuencia del Temporizador:** Configurable entre `100Hz`, `250Hz`, `300Hz`, `500Hz`, `600Hz`, `750Hz` y `1000Hz` (por defecto: `1000Hz`).
* **Optimizaciones de Arquitectura:** Soporte para compilaciones específicas de `x86-64-v3`, `x86-64-v4` y `AMD Zen4`.
* **Optimizaciones del Compilador:** Opciones avanzadas de GCC, incluyendo `-fivopts` y `-fmodulo-sched`.
* **`PREEMPT_DYNAMIC`:** Modos de apropiación (*preemption*) seleccionables en tiempo de ejecución (`full`, `lazy`, `voluntary`, `none`).

#### Mejoras de CPU

* **Múltiples Planificadores:** Planificadores **BORE**, **EEVDF** y **BMQ** para optimización de diferentes cargas de trabajo.
* **POC Selector:** Selector rápido de CPU inactiva *Piece-Of-Cake* inspirado en `scx_cake`, reduciendo la latencia de despertar.
* **CachyOS Sauce:** Configuración personalizada `CONFIG_CACHY` con ajustes del planificador y del sistema.
* **Mejoras en AMD P-State:** Soporte para *Preferred Core* y las últimas mejoras de `amd-pstate` de `linux-next`.
* **Soporte de Tiempo Real:** Compilaciones de kernel RT disponibles con integración del planificador BORE.
* **Optimizaciones de Baja Latencia:** Parches para una capacidad de respuesta mejorada y una menor fluctuación (*jitter*).
* **`sched/wait` LIFO `accept()`:** `accept()` de sockets procesado en orden LIFO para una mejor eficiencia de caché.

#### Networking

* **BBR3 TCP:** Control de congestión BBRv3 disponible como módulo separado junto con BBRv1.

#### Sistema de Archivos y Memoria

* **Soporte para ZFS:** Soporte integrado para el sistema de archivos ZFS con módulos precompilados.
* **Mejoras NTFS:** Correcciones del controlador NTFS *upstream* para validación del espejo MFT, verificación de límites de atributos y manejo de *logfile*.
* **Mejoras MGLRU:** Manejo mejorado de *dirty writeback*, estadísticas simplificadas de reclamo `vmscan` y ajuste *Cachy Sauce MM* (protección de conjunto de trabajo LRU-gen, ajustes de compactación/marcas de agua, reclamo de *hugepage*).
* **Integración de NVIDIA:**
  * Módulos del controlador privativo de NVIDIA con parches.
  * Soporte para el controlador de código abierto de NVIDIA.
  * Módulos listos para usar en el repositorio.
* **Mejoras en el Planificador de E/S:**
  * Rendimiento mejorado de BFQ y `mq-deadline`.
  * Soporte para el planificador de E/S multi-cola **ADIOS v3.2.0**.
* **VRAM Cgroup (DMEM):** Controlador de memoria de dispositivo para restringir el uso de VRAM de GPU por cgroup en el subsistema DRM.

#### Soporte de Hardware

* **AMD ISP4:** Nuevo controlador de cámara AMD ISP 4 para plataformas compatibles.
* **Hardware para Juegos:** Parches para Steam Deck (Audio, HW Quirks, HID), soporte para ROG Ally y controlador HID para MSI Claw (`deckify`).
* **Hardware de Apple:** Soporte para MacBook T2 con controlador `apple-bce` en *staging*.
* **Hardware de ASUS:** Parches extendidos para compatibilidad con hardware ASUS.
* **Hardware de Lenovo:** Limitación de carga de batería WMI, atributos ajustables de GPU/CPU y `capdata` debugfs.
* **Hardware de HP:** Soporte para portátiles OMEN Slim y OMEN MAX vía `hp-wmi`.
* **Gráficos:** Soporte HDR activado, anulación de `min_powercap` de AMDGPU (`amdgpu_ignore_min_pcap`).
* **Pantalla:** HDMI VRR en AMD, propiedades de conector ALLM y VRR pasivo, análisis de bits por píxel VESA DSC desde EDID.
* **Códecs de Audio:** Soporte para códecs de audio AW88399 y MAX98390 HDA side.

#### Mejoras del Sistema

* **Multimedia:** Módulos `v4l2loopback` incluidos por defecto.
* **Virtualización:** Soporte para *ACS Override* para *passthrough* de VFIO/GPU.
* **Integración de Upstream:** Parches seleccionados cuidadosamente (*cherry-picked*) de Clear Linux y `linux-next`.

#### Varios

* Incluye una variante de depuración del kernel que proporciona un binario sin depurar (*unstripped*), necesario para perfilar el kernel con AutoFDO.
* **Binder**, el módulo necesario para Waydroid, está activado por defecto y ya configurado en el kernel.

### Evaluacion y Calculos de mejora

Este apartado establece el marco teórico y matemático con el que se cuantificarán las mejoras del kernel de **CachyOS** frente a un kernel Linux convencional. Aquí definimos únicamente las fórmulas y qué mide cada variable; la recogida de datos reales y el cálculo final quedarán enlazados con el bloque de pruebas y validación al final del proyecto, una vez desplegados **Kubernetes** y **ArgoCD** para evaluar el comportamiento del sistema completo bajo carga.

#### 1. Fórmula de mejora porcentual en latencia

Cuando se evalúa un tiempo de espera, la latencia máxima, la latencia media o un percentil alto (`p99`), un valor menor indica mejor respuesta del sistema. La reducción porcentual se calcula mediante:

$$\text{Mejora (\%)} = \frac{L_{\text{base}} - L_{\text{cachyos}}}{L_{\text{base}}} \times 100$$

* **$L_{\text{base}}$:** Valor de referencia medido con el kernel convencional (en $\mu\text{s}$ o $\text{ms}$).
* **$L_{\text{cachyos}}$:** Valor medido con el kernel de CachyOS bajo las mismas condiciones de prueba.

Un resultado **positivo** indica una reducción porcentual de la latencia frente a la referencia; un valor **negativo** reflejaría un incremento en esa prueba concreta.

#### 2. Fórmula de variación porcentual en rendimiento (*throughput*)

Cuando la métrica prioriza un valor mayor —como operaciones por segundo, peticiones atendidas o tasa de transferencia—, se invierte el orden del numerador para mantener la misma lógica de signo:

$$\text{Variación (\%)} = \frac{R_{\text{cachyos}} - R_{\text{base}}}{R_{\text{base}}} \times 100$$

* **$R_{\text{base}}$:** Rendimiento registrado en el entorno base.
* **$R_{\text{cachyos}}$:** Rendimiento registrado con el kernel de CachyOS.

Un resultado **positivo** indica ganancia de rendimiento; uno **negativo**, pérdida frente a la línea base.

#### 3. Estabilidad y factor de aceleración

Para complementar los porcentajes anteriores en las pruebas finales, se emplean dos métricas adicionales:

* **Dispersión o *jitter*:** Mide la diferencia entre el valor máximo y el mínimo registrado en una serie de muestras:

$$\text{Jitter} = L_{\text{máx}} - L_{\text{mín}}$$

Cuanto menor sea este valor, más estable y predecible resulta el comportamiento del planificador.

* **Factor de aceleración (*speedup*):** Indica cuántas veces se reduce la latencia respecto al entorno base:

$$S = \frac{L_{\text{base}}}{L_{\text{cachyos}}}$$

Estos cálculos se aplicarán en el apartado final de validación sobre los registros obtenidos en el entorno montado, permitiendo contrastar de forma objetiva el impacto real del kernel en el conjunto de la infraestructura.


## Instalación y configuración de la base

### 1.1. Verificación del kernel activo

Comprobaremos que se esta usando el kerner que nosotros queremos cpn los siguientes dos comandos

```bash
uname -r
uname -m
``` 

![alt text](img/34.png)


### Desactivación de la swap

- Para evitar diversos problemas de rendimiento causados por el uso de swap vamos a desactivarla

![alt text](img/35.png)

### Cargar los modulos del kernel necesario

En el fichero k8s.conf vamos a cargar dos modulos de kernel que son necesario para el proyecto que vamos a hacer ya que cumple el siguiente proceso:

- **overlay** este modulo del kernel nos permite apilar capas de imágenes y contenedores de forma eficiente con OverlayFS; sin él, containerd puede fallar al levantar contenedores.

- **br_netfilter** en cambio este pasa el tráfico de puentes de red virtuales por netfilter (iptables/nftables) para que Kubernetes enrute tráfico entre pods, aplique NAT y haga funcionar los ajustes sysctl de red.

Esto va en el fichero /etc/modules-load.d/k8s.conf para garantizar que systemd cargue ambos módulos automáticamente en cada arranque del sistema, de forma persistente. Pasra no tener que hacer ya el primer reinicio vamos a cargarlos con el comendo modprobe. El contenido del fichero es el siguiente:

```conf
overlay
br_netfilter
```

### Configuración de parámetros de red del kernel

Ahora debemos habilitar varios parametros de red para que el proyecto funcione correctamente


```conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
```

### Verificación de *cgroups v2* y sincronización horaria

Para verificar que nuestro proyecto funcionara correctamente debemos hacer esto

### Instalacion de Containerd

Instalamos contarnerd con el siguiente comando:

```
sudo pacman -Syu containerd
```

Y luego comprobamos que realmente funciona  usando el siguiente comando

```
containerd --version
```

### Instalación de `kubeadm`, `kubelet` y `kubectl`

Instala los componentes del clúster con `pacman`:

```bash
sudo pacman -Syu kubeadm kubelet kubectl
```

Activa `kubelet` al inicio:

```bash
sudo systemctl enable --now kubelet
```

Comprueba las versiones:

```bash
kubeadm version
kubelet --version
kubectl version --client
```

### Inicialización del clúster con `kubeadm init`

Inicializa el plano de control con el CIDR de *pods* `10.244.0.0/16`:

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16
```

Copia `admin.conf` al directorio del usuario:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

Revisa el estado inicial del nodo y de los *pods* del sistema (`NotReady` hasta instalar el CNI):

```bash
kubectl get nodes
kubectl get pods -n kube-system
```

### Permisos de scheduling en el nodo único

Quita el *taint* de `control-plane` si vas a ejecutar *pods* en el mismo nodo:

```bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

### Instalación del complemento de red (CNI)

Descarga y aplica Canal con el rango `10.244.0.0/16`:

```bash
curl https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/canal.yaml -O
kubectl apply -f canal.yaml
```

Espera a que los *pods* del CNI y `coredns` pasen a `Running` y el nodo quede `Ready`:

```bash
kubectl get pods -A -w
kubectl get nodes
```

### Preparación de directorios para almacenamiento `hostPath`

Crea las carpetas en el nodo y asigna UID/GID `1001` a `/mnt/k8s-pv/moodle`:

```bash
sudo mkdir -p /mnt/k8s-pv/mysql /mnt/k8s-pv/moodle
sudo chown -R 1001:1001 /mnt/k8s-pv/moodle
```

### Instalación de Argo CD

Crea el *namespace* `argocd` y aplica los manifiestos oficiales:

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Comprueba que los *pods* de Argo CD entran en `Running`:

```bash
kubectl get pods -n argocd -w
```

### Acceso a la interfaz de Argo CD y contraseña inicial

Lee la contraseña inicial de `admin`:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

Abre el túnel local hacia `argocd-server`:

```bash
kubectl port-forward svc/argocd-server -n argocd 8443:443
```

Entra en `https://localhost:8443` con `admin` y la contraseña obtenida.

## Testeo de la herramienta

### Configuracion de la aplicación ArgoCd

La aplicacion de argocd sera casi siempre la misma ya que usaremos el mismo esquema para todos los repositorios, esto se podia hacer de forma grafica pero nosotros lo haremos con el yaml que es mucho más rapido, no quedara asi:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: <<nombreproyecto>>
  namespace: argocd
spec:
  project: default
  source:
    repoURL: <<urlrepogithub>>
    targetRevision: main
    path: manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### Prueba uno 