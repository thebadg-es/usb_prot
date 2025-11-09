# USB_PROT

USB_PROT es un adaptador compacto que se coloca entre un host USB y cualquier dispositivo (como las badges de thebadg.es) para añadir un punto físico de protección y diagnóstico. A diferencia de un pasante convencional, **las líneas D+ y D− quedan deliberadamente desconectadas**, de modo que el accesorio sólo transfiere VBUS y GND. Así puedes usarlo como “cable de carga segura”: cargas tu móvil o badge sin exponer el enlace de datos al host, mientras un LED indicador confirma la presencia de 5 V antes de conectar la carga aguas abajo.

## Características del hardware

- **Desconexión de datos:** D+ y D− no se enrutan entre J1 y J2. El dispositivo aguas abajo sólo ve alimentación, impidiendo el intercambio de datos con el host (útil para carga segura o evitar que un equipo desconocido acceda a tu dispositivo).
- **Indicador de alimentación:** LED 0805 (D1) y resistencia de 4.7 kΩ (R1) limitan la corriente a ~0.6 mA, suficiente para confirmar que VBUS está energizado sin interferir con el host.
- **Conectores listos para producción:**  
  - `J1` — USB‑A hembra Molex 48037-2200 (montaje horizontal).  
  - `J2` — USB‑A macho Samtec USB-A-S-X-X-SM2 (montaje superficial) definido en `kicad/lib/`.
- **Formatos de datos listos para JLCPCB:** La carpeta `kicad/production_files/` incluye BOM con números de parte (C46394, C39419, C2296, C17673) y archivo de pick&place topo único.
- **Biblioteca personalizada:** `kicad/lib/` contiene símbolo, footprint y modelo STEP del conector Samtec, además de un logotipo para serigrafía.

## Contenido del repositorio

- `kicad/usb_prot.kicad_pro`, `.kicad_sch`, `.kicad_pcb`: Proyecto KiCad en formato 20250114 (KiCad 8/9).
- `kicad/production_files/`: BOM (`bom.csv`) y archivo de posicionamiento (`usb_prot-top-pos.csv`) generados a partir del proyecto.
- `kicad/lib/`: recursos locales (símbolos, footprints y documentación del conector).
- `kicad/fp-lib-table` y `kicad/fp-info-cache`: referencias a las bibliotecas utilizadas.
- `kicad/usb_prot-backups/`: copias automáticas creadas por KiCad.

## Flujo de trabajo recomendado

1. **Abrir el proyecto** en KiCad 8.0 nightly o superior para asegurar compatibilidad con el nuevo formato.
2. **Verificar bibliotecas** desde `Preferencias → Administrar bibliotecas...` y confirmar que las rutas relativas apuntan a `kicad/lib/`.
3. **Revisar el esquema** (`usb_prot.kicad_sch`) si necesitas cambiar el componente indicador o sustituir conectores por equivalentes.
4. **Actualizar el PCB** (`usb_prot.kicad_pcb`) después de cualquier cambio y ejecutar un DRC completo (las holguras están pensadas para fabricación estándar de 1.6 mm).
5. **Exportar fabricación**: genera Gerbers y taladros desde PCB Editor o con `kicad-cli`:

   ```bash
   kicad-cli pcb export gerbers kicad/usb_prot.kicad_pcb --output kicad/production_files/gerbers
   kicad-cli pcb export drill    kicad/usb_prot.kicad_pcb --output kicad/production_files/gerbers
   ```

6. **Paquetiza** los archivos de fabricación junto con `bom.csv` y `usb_prot-top-pos.csv` si vas a usar un ensamblador como JLCPCB.

## Montaje y uso

- Ensambla primero R1 y D1 (ambos 0805) y después los conectores USB; el LED debe orientarse con el ánodo al lado de VBUS de J2.
- El LED se ilumina cuando el host suministra 5 V. Como los datos no pasan, puedes usar la placa para cargar tu móvil en puertos “públicos” sin que el enlace USB enumere tu dispositivo.
- Aunque el diseño no incluye fusibles ni ESD adicionales, la disposición hace sencillo intercalar otros módulos (p. ej. PTCs o TVS) si modificas el PCB.
- El plano de masa conecta las carcasas metálicas de ambos conectores para ofrecer continuidad de blindaje.

## Lista corta de materiales (BOM)

| Referencia | Valor | Footprint | Notas / JLCPCB Part # |
|------------|-------|-----------|-----------------------|
| J1         | USB_A | Connector_USB:USB_A_Molex_48037-2200_Horizontal | C46394 |
| J2         | USB_A | lib:SAMTEC_USB-A-S-X-X-SM2                     | C39419 |
| D1         | LED   | LED_SMD:LED_0805_2012Metric                    | C2296  |
| R1         | 4k7   | Resistor_SMD:R_0805_2012Metric                 | C17673 |


