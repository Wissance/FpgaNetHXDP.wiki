### Проект FpgaNetHXDP

Данный проект - исследовательский проект по построенияю межсетевого экрана на базе проекта [hXDP](https://github.com/axbryd/hXDP-Artifacts), суть hXDP - использование технологии `XDP` для ускорения обработки пакетов (выполнения операций параллельно на `FPGA`). `hXDP` построен на базе платы [`SUME`](https://netfpga.org/NetFPGA-SUME.html), стоимость такой платы `7000$`, вместо этого мы пытаемся организовать обработку пакетов на железке стоимостью `300$`.

#### 1. Ресурсы
* [Глоссарий с терминами и сокращениями](https://github.com/Wissance/FpgaNetHXDP/wiki/%D0%93%D0%BB%D0%BE%D1%81%D1%81%D0%B0%D1%80%D0%B8%D0%B9)

#### 2. Концепция


--------- Реконструкция ----------

* [BPF instruction set](https://github.com/Wissance/FpgaNetHXDP/wiki/BPF-instruction-set)
* [BPF opcodes](https://github.com/Wissance/FpgaNetHXDP/wiki/BPF-opcodes)
* [eBPF instruction set](https://github.com/Wissance/FpgaNetHXDP/wiki/eBPF-instruction-set)
* [eBPF opcodes](https://github.com/Wissance/FpgaNetHXDP/wiki/eBPF-opcodes)
* [Компиляция eBPF](https://github.com/Wissance/FpgaNetHXDP/wiki/%D0%9A%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D1%8F-eBPF-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B)
* [Отличия SUME и проекта под нее от проекта под Kintex 7 Base C](https://github.com/Wissance/FpgaNetHXDP/wiki/%D0%9E%D1%82%D0%BB%D0%B8%D1%87%D0%B8%D1%8F-SUME--%D0%B8-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0-%D0%BF%D0%BE%D0%B4-%D0%BD%D0%B5%D0%B5-%D0%BE%D1%82-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0-%D0%BF%D0%BE%D0%B4-Kintex-7-Base-C)
* [Концепция проекта](https://github.com/Wissance/FpgaNetHXDP/wiki/%D0%9A%D0%BE%D0%BD%D1%86%D0%B5%D0%BF%D1%86%D0%B8%D1%8F-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)
* [Ресурсы к статье по hXDP](https://github.com/Wissance/FpgaNetHXDP/wiki/%D0%A0%D0%B5%D1%81%D1%83%D1%80%D1%81%D1%8B-%D0%BA-%D1%81%D1%82%D0%B0%D1%82%D1%8C%D0%B5-hXDP)