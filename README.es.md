[English](README.md) &nbsp; / &nbsp; **Español**

<h1 align="center">IPsec por políticas con IKEv1</h1>

<p align="center"><a href="https://youtu.be/XTnlDhsIsxg">Ver el laboratorio</a> &nbsp; · &nbsp; <a href="docs/Documentacion%20Tecnica%20Profesional.pdf">Informe técnico</a> &nbsp; · &nbsp; <a href="./scripts/">Archivos de configuración</a></p>

¿Qué tráfico coincide con el mapa criptográfico? Sigue las dos LAN desde las ACL de selección hasta los contadores IPsec y compara la ruta de regreso.

> **Laboratorio histórico.** IKEv1 está obsoleto. Se conserva para comparar y mantener instalaciones anteriores. [RFC 9395](https://www.rfc-editor.org/rfc/rfc9395.html)

![Topología original · IPsec por políticas con IKEv1](images/01_Topologia_GNS3.png)

## Cómo leer las evidencias

| Orden | Captura | Origen |
|---|---|---|
| 1 | [Estado del par](images/09_R1_show_crypto_isakmp_sa.png) | Imagen 09 |
| 2 | [Tráfico protegido](images/11_R1_show_crypto_ipsec_sa.png) | Imagen 11 |
| 3 | [Coincidencias de la ACL](images/15_R2_show_access_lists.png) | Imagen 15 |
| 4 | [LAN A a B](images/17_PCA_ping_PCB.png) | Imagen 17 |
| 5 | [LAN B a A](images/18_PCB_ping_PCA.png) | Imagen 18 |

Un par negociado puede estar inactivo. Verifica las subredes de origen y destino del paquete de prueba antes de cambiar la propuesta.

[Todas las capturas](./images/) · [Hoja de comprobación](docs/check.es.md)

Las capturas proceden del laboratorio original. Repite las pruebas únicamente en una red aislada con tus propias direcciones y credenciales.

---

[MIT](LICENSE) · [Traducción](docs/LICENSE.es.md) para las aportaciones originales de Michael Robles. Las dependencias, marcas y obras de terceros conservan sus propias condiciones.

[Consultar el documento original](README.md#original)
