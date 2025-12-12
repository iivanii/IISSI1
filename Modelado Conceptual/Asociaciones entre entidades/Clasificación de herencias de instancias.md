La [[Generalización - Especialización#^0c2bcc|herencia de instancias]] de instancias puede clasificarse entre distintas formas


- ### Clasificación completa / incompleta
	- **Completa** $\Huge\rightarrow$ Todas las instancias de la superclase deben ser instancias de al menos una subclase, la superclase sería abstracta
	- **Incompleta** $\Huge\rightarrow$ Puede haber instancias de la superclase que no lo sean de ninguna subclase

- ### Clasificación disjunta / solapada
	- **Disjunta** $\Huge\rightarrow$ Las instancias de la superclase solo pueden ser instancias de una sola subclase
	- **Solapada** $\Huge\rightarrow$ Las instancias de la superclase pueden ser instancias de una o más subclases
	

En este ejemplo:

![[Pasted image 20251127193744.png | 500 x 500]]

![[Pasted image 20251127194049.png | 700x500]]

Si suponemos que el dominio del problema se limita únicamente a **Turismos**, **Camiones** y **Motocicletas** (no existen más vehículos posibles dentro del espectro que engloba el problema),
entonces la relación entre la superclase y las subclases es **{completa, disjunta}**

**Completa**: porque cualquier instancia de la clase **Vehículo** debe pertenecer, a su vez, a una de las subclases. 

> [!WARNING]
> En el caso de que el dominio del problema fuera más allá de unicamente turismos, camiones y mototcicletas pero solo dispondriésemos de estas tres subclases, entonces la relación sería incompleta

**Disjunta**: porque cada instancia de la subclase únicamente puede serlo de una de las subclases
(Un celica no puede ser turismo y camión a la vez)






