# Respuesta a incidente de ransomware: caso Atlas Fit

Proyecto práctico de ciberseguridad sobre un caso ficticio: una noche, los tornos de un gimnasio (Atlas Fit, sede de Tetuán) se abren solos, el PC de recepción aparece cifrado por ransomware y los datos de los socios acaban en un servidor externo. El trabajo cubre el ciclo completo: análisis de riesgos, protección, recuperación, forense y bastionado.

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

## Autor

**Markos García Morato** · Desarrollo de Aplicaciones Web (2.º DAW)
