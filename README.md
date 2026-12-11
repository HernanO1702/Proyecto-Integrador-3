# SmartHome Bridge · KNX–DALI lighting gateway

**STM32F103 · FreeRTOS · Python · ESP32 · DALI**  
[Documentación en español](#guía-técnica-en-español) · [Firmware](Software/firmware/stm32/App/) · [Bench evidence](tests/results/knx-dimming-mantenido-20261126.json) · [Original repository](https://github.com/manueloyh/Proyecto-Integrador-3)

Two luminaires share a physical DALI bus. An operator can dim either light from KNX Virtual or take local control with a selector and a shared potentiometer. The panel remains usable when the host PC is disconnected.

![Two-luminaire test panel with independent selectors and a shared brightness knob](informe/figuras/montaje-frente.jpg)

*Laboratory panel · November 24, 2026.*

## How the controller resolves competing commands

The Python adapter receives KNXnet/IP traffic from KNX Virtual. An ESP32 bridges USB serial to the board’s single-wire UART. The STM32 interprets group addresses, decides which input controls each light and schedules DALI transactions. Keeping that decision on the board lets one light operate locally while the other follows remote commands.

Four FreeRTOS tasks handle input sampling, KNX traffic, gateway decisions and DALI execution. The gateway task owns the logical state. The DALI executor distinguishes a requested change from a driver observation, so the firmware can report what it actually observed.

| Design question | Decision and evidence |
| --- | --- |
| How does an operator take control? | Each selector assigns one channel to the local knob. Releasing it preserves the setpoint. [Local arbitration](docs/decisions/0005-control-local-por-seleccion.md) |
| Why change the dimming behavior? | Finite steps were difficult to see on the bench. The KNX Virtual receiver profile starts a bounded ramp on a nonzero step and stops on release. [Dimming policy](docs/decisions/0008-dimming-mantenido-knx-virtual.md) |
| What did the team verify? | Two LCM-40DA drivers switched and dimmed independently. The November 26 capture recorded 195 and 178 feedback frames for the two channels. These counts describe traffic. They cannot establish a one-to-one match between a command, a DALI response and a KNX update. [Validation report](informe/capitulos/09_validacion.tex) |

The setup uses KNX Virtual on the input side. Physical KNX TP1 integration, full fault-recovery testing and optical characterization remain outside the demonstrated scope.

## Team and contribution

This portfolio copy preserves the shared project history from Universidad ORT Uruguay. The team developed the electronics, firmware, host software and test setup together. The [original commit history](https://github.com/manueloyh/Proyecto-Integrador-3/commits/main/) records authorship.

**My work · Hernán Ochoteco**  
[RF and embedded systems portfolio](https://github.com/HernanO1702/Proyecto-3/tree/docs/engineering-portfolio/portfolio) · [LinkedIn](https://www.linkedin.com/in/hernan-ochoteco-2b78a031bz/)

I worked on the [Python KNX interface](https://github.com/manueloyh/Proyecto-Integrador-3/commit/1cf0825148475b18ec8857c7cf622c079fc2f2fe), [STM32 and FreeRTOS integration](https://github.com/manueloyh/Proyecto-Integrador-3/commit/ac3c4022c94c3aa16847674309deb2640ea61623) and [end-to-end KNX Virtual and DALI integration](https://github.com/manueloyh/Proyecto-Integrador-3/commit/443ef1328564646873eefcc8da4298192b0a43ba). I also contributed to the [technical report and test evidence](https://github.com/manueloyh/Proyecto-Integrador-3/commit/eb8dd3f1edb3efe34dc224defbb71fe7ea0adf2c).

---

## Guía técnica en español

**Gateway KNX–DALI para dos luminarias con control local autónomo.**

Proyecto Integrador 3 · Ingeniería en Electrónica y Telecomunicaciones · Universidad ORT Uruguay

SmartHome Bridge conecta una instalación simulada en KNX Virtual con un bus DALI físico. Permite encender, apagar y regular cada luminaria desde KNX. Dos selectores y un potenciómetro permiten ajustar las luces desde el panel, incluso con la PC desconectada.

**[Informe técnico](informe/README.md)** · **[Bitácora de desarrollo en PDF](output/pdf/SmartHome-Bridge-Bitacora.pdf)** · **[Puesta en marcha](docs/firmware/knx-virtual-serial.md)**

## Cómo funciona

~~~mermaid
flowchart LR
    KV["KNX Virtual · D4"] <-->|"KNXnet/IP"| PC["Adaptador Python"]
    PC <-->|"USB serie · SB / KVT"| ESP["ESP32-WROOM"]
    ESP <-->|"UART de un hilo · J7"| STM["STM32F103 · FreeRTOS"]
    LOCAL["Dos selectores y un potenciómetro"] --> STM
    STM <-->|"Bus DALI · J6"| LIGHTS["Dos drivers LCM-40DA"]
~~~

La PC adapta los telegramas de KNX y los envía por la ESP32. La STM32 interpreta las direcciones de grupo, aplica la prioridad local por luminaria y ejecuta las órdenes DALI. El estado de los drivers vuelve a KNX Virtual como feedback ON/OFF.

| Luz | Driver DALI | KNX Virtual | Encendido y apagado | Regulación | Estado |
| --- | --- | --- | --- | --- | --- |
| A | 0 | D4 CH4 | 0/0/2 | 0/0/14 | 0/0/3 |
| B | 1 | D4 CH5 | 0/0/6 | 0/0/7 | 0/0/8 |

## Qué se comprobó

- Control local autónomo de ambas luces. J2 selecciona A y J1 selecciona B. Al deseleccionar una luz conserva su consigna.
- Encendido, apagado y regulación independiente de A y B desde KNX Virtual. Mantener pulsado cambia el brillo y soltar detiene la consigna.
- Tráfico de feedback en ambos grupos KNX y confirmaciones de enlace, con alcance de la traza detallado en el informe.
- Regresiones automatizadas del protocolo, el enlace y el firmware. La recuperación integrada ante fallos y la caracterización eléctrica, óptica y térmica tienen cobertura parcial. El alcance usa KNX Virtual y deja KNX TP1 físico y las escenas como ampliaciones.

[Ensayo integrado y sus límites](tests/results/knx-dimming-mantenido-20261126.json) · [Resultados del informe](informe/capitulos/09_validacion.tex)

## Código y documentación

La carpeta [Software/](Software/README.md) reúne todo el código desarrollado.

| Ubicación | Contenido |
| --- | --- |
| [Software de PC](Software/python/README.md) | Arranque del puente, comunicación serie y adaptador KNX/Python en [KNXBridge](Software/python/KNXBridge/README.md). |
| [Firmware STM32](Software/firmware/stm32/) | Proyecto CubeIDE. Gateway_Debug integra el sistema, Local_Debug aísla los mandos y P3_Debug sirve para pruebas y direccionamiento DALI. |
| [Firmware ESP32](Software/firmware/esp32_bridge/README.md) | Puente USB–UART en MicroPython. |
| [Hardware KiCad](hardware/README.md) | Esquemas, PCB y librerías de SHBRIDGE1.0. [Esquemáticos en PDF](hardware/exports/recovered-20260907/SHBRIDGE1.0.pdf). |
| [Documentación técnica y de desarrollo](docs/README.md) | Guías, decisiones de ingeniería, bitácoras originales, comparación con el Gantt y evidencias. |
| [Pruebas](tests/README.md) | Regresiones, vectores y procedimientos de banco. |

El [export de ETS6](informe/evidencias/ets/KV%20v2.5%20-%20demo.knxproj) conserva la configuración de D4. Para repetir el ensayo, seguí la [guía de puesta en marcha](docs/firmware/knx-virtual-serial.md) desde el montaje hasta la verificación de ambas luces.
