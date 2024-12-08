### Проект FpgaNetHXDP

Данный проект - исследовательский проект по построенияю межсетевого экрана на базе проекта [hXDP](https://github.com/axbryd/hXDP-Artifacts), суть hXDP - использование технологии `XDP` для ускорения обработки пакетов (выполнения операций параллельно на `FPGA`). `hXDP` построен на базе платы [`SUME`](https://netfpga.org/NetFPGA-SUME.html), стоимость такой платы `7000$`, вместо этого мы пытаемся организовать обработку пакетов на железке стоимостью `300$`. 

#### 1. Ресурсы
* [Глоссарий с терминами и сокращениями](https://github.com/Wissance/FpgaNetHXDP/wiki/%D0%93%D0%BB%D0%BE%D1%81%D1%81%D0%B0%D1%80%D0%B8%D0%B9)
* [Отличия SUME и проекта под нее от проекта под Kintex 7 Base C](https://github.com/Wissance/FpgaNetHXDP/wiki/%D0%9E%D1%82%D0%BB%D0%B8%D1%87%D0%B8%D1%8F-SUME--%D0%B8-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0-%D0%BF%D0%BE%D0%B4-%D0%BD%D0%B5%D0%B5-%D0%BE%D1%82-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0-%D0%BF%D0%BE%D0%B4-Kintex-7-Base-C)
* [Материалы к статье по hXDP](https://github.com/Wissance/FpgaNetHXDP/wiki/%D0%A0%D0%B5%D1%81%D1%83%D1%80%D1%81%D1%8B-%D0%BA-%D1%81%D1%82%D0%B0%D1%82%D1%8C%D0%B5-hXDP)

#### 2. Концепция

##### 2.1 Технологии в основе быстрой обработки пакетов
* [Технологии XDP и eBPF](https://github.com/Wissance/FpgaNetHXDP/wiki/%D0%A2%D0%B5%D1%85%D0%BD%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D0%B8-XDP-%D0%B8-eBPF)

##### 2.2 Как работает проект hXDP
* [Концепция проекта hXDP](https://github.com/Wissance/FpgaNetHXDP/wiki/%D0%9A%D0%BE%D0%BD%D1%86%D0%B5%D0%BF%D1%86%D0%B8%D1%8F-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)

#### 3. Что необходимо взять из hXDP



