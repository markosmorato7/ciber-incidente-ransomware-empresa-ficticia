# Respuesta a incidente de ransomware: caso Atlas Fit
> **Caso ficticio con fines formativos.** Nombres, direcciones IP y datos son de ejemplo (rangos reservados para documentación). Calificación obtenida: **10/10**.

## Qué demuestra este repositorio

| Área | Qué se hizo |
|---|---|
| Gestión de riesgos | Inventario de activos, amenazas, vulnerabilidades y nivel de riesgo (valor × amenaza × vulnerabilidad) |
| Continuidad | Análisis de impacto (BIA) y elección de SAI online según el tiempo máximo de caída |
| Criptografía | Cifrado simétrico y asimétrico con GPG, y firma del informe |
| Copias de seguridad | Plan 3-2-1 con copia completa e incrementales, verificadas con sha256 |
| Forense | Copia bit a bit de un disco, cadena de custodia y reconstrucción cronológica del ataque |
| Cadena de suministro | Verificación de instaladores: hash y firma, y por qué el hash solo no basta |
| Control de acceso | Usuarios, grupos, ACL y cifrado de volúmenes con LUKS2 |
| Bastionado de red | Reglas de ufw (el orden importa), Apache con TLS, escaneo con nmap |
| Arquitectura | Segmentación de red por zonas y VPN IPsec entre sedes |

## Estructura

```
.
├── informe_ATLAS-GAR.txt        # Informe con las explicaciones de cada petición
├── informe_ATLAS-GAR.txt.asc    # Firma GPG del informe
├── ATLAS-GAR_pub.asc            # Clave pública para verificar la firma
├── p01/  Análisis de riesgos: hechos y riesgos por activo
├── p02/  Continuidad: BIA, SAI y medidas
├── p03/  Cifrado con GPG: integridad y mensaje cifrado para la auditoría
├── p04/  Política de contraseñas y tipos de almacenamiento
├── p05/  Copias de seguridad: completa + incrementales, hashes y plan 3-2-1
├── p06/  Forense: cadena de custodia y análisis del incidente
├── p07/  Verificación de instaladores y CVEs
├── p08/  Usuarios, ACL, LUKS y 2FA
├── p09/  ufw, Apache con TLS, nmap y conexiones (ss)
└── p10/  Segmentación de red y flujos permitidos
```

## Algunas decisiones que destacaría

- **Orden de reglas en ufw.** La regla que bloquea la IP del atacante va la primera: ufw aplica la primera coincidencia, y si un `allow` la precediera, el bloqueo existiría pero nunca se aplicaría. Se comprobó con `ufw status numbered` y un escaneo externo con nmap.
- **Hash no es autenticidad.** Quien manipula un instalador puede recalcular también el fichero de sumas. Solo la firma, comprobando antes la huella de la clave del proveedor, delata la manipulación.
- **Una copia desconectada.** El ransomware cifra todo lo visible en red, incluido el NAS. La copia semanal en un disco externo desconectado y fuera de la sede es la que permite recuperarse sin pagar.
- **Permisos de directorio.** Con ACL se da `x` sin `r` sobre la carpeta de contabilidad: el usuario llega a un fichero concreto sin poder listar el resto.

## Cómo verificar la firma del informe

```bash
gpg --import ATLAS-GAR_pub.asc
gpg --verify informe_ATLAS-GAR.txt.asc informe_ATLAS-GAR.txt
```

Debe indicar `Good signature`. Si se modifica una sola letra del informe, la verificación falla.

## Herramientas

`gpg` · `sha256sum` · `tar` · `dd` · `cmp` · `ufw` · `nmap` · `ss` · `openssl` · `Apache` · `cryptsetup (LUKS2)` · `setfacl` · Ubuntu Server en máquina virtual

## Notas

- Se ha omitido de este repositorio el volcado de socios cifrado y la imagen de disco de la evidencia. Los hashes de la evidencia constan en `p06/cadena_custodia.txt`.
- Las contraseñas y claves privadas no forman parte del repositorio.

## El caso

Atlas Fit es un gimnasio de barrio de Madrid con tres sedes y unos 1.800 socios. Un domingo a las 3:40 de la madrugada, la gerente recibe un aviso: los tornos de la sede llevan once minutos abiertos solos y el PC de recepción muestra una nota de rescate que amenaza con publicar la base de datos de socios.

El contexto no ayudaba: un adjunto falso de un proveedor abierto dos veces, una única contraseña para servidor, router y wifi guardada en un fichero del escritorio desde 2019, un servidor sin SAI bajo una tubería, una web de reservas sin HTTPS y un técnico que se fue hace un año sin que nadie le diera de baja.

La gerente pedía tres cosas: **entender qué pasó, volver a funcionar y que no se repita.** Mi sede es la de Tetuán, con crossfit como actividad estrella.

## Las diez peticiones

| # | Qué se pedía | Qué hice | Carpeta |
|---|---|---|---|
| 1 | Saber qué es lo más grave | Clasificar los hechos (amenaza o vulnerabilidad, y qué pilar de C-I-D afectan) y calcular el riesgo por activo: los tornos salen críticos (125) | [p01](p01) |
| 2 | Saber cuánto aguanta cada servicio | RTO y RPO, frecuencia de copia, orden de recuperación, tipo de SAI y medidas activas o pasivas | [p02](p02) |
| 3 | Mover datos sin que nadie los lea | Cifrado simétrico y asimétrico con GPG, firma del informe y detección de un contrato alterado mediante hashes | [p03](p03) |
| 4 | Una política de contraseñas que aguante | Filtrado de candidatas (longitud, filtradas, datos personales), tipos de almacenamiento y fuerza de una frase de contraseña | [p04](p04) |
| 5 | No volver a perder datos | Plan 3-2-1, cálculo de espacio, copia completa con incrementales en tar y restauración verificada con sha256 | [p05](p05) |
| 6 | Saber quién entró y cómo | Reconstrucción del ataque sobre el registro de autenticación y adquisición forense con cadena de custodia | [p06](p06) |
| 7 | Comprobar lo que se instala | Verificación de hash y firma de tres instaladores, vulnerabilidades priorizadas por CVSS, DAC/MAC/RBAC y OWASP Top 10 | [p07](p07) |
| 8 | Una llave por persona y datos robados ilegibles | Usuarios y grupos, ACL, contenedor LUKS2, `/tmp` endurecido y análisis de 2FA | [p08](p08) |
| 9 | Que desde fuera solo se vea la web, y cifrada | ufw con bloqueo del atacante, Apache con TLS 1.2 y 1.3 y certificado autofirmado, con evidencias de nmap, ss y openssl | [p09](p09) |
| 10 | Que un incidente no tumbe toda la red | Identificación de ataques de red, flujos permitidos y denegados, VPN IPsec y segmentación por zonas | [p10](p10) |

## Autor

**Markos García Morato** · Desarrollo de Aplicaciones Web (2.º DAW)