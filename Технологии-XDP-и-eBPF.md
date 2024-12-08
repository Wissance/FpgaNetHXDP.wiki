### 1. BPF и eBPF

#### 1.1 Общая информация по технологии BPF и eBPF

`BPF` и `eBPF` - технологии, позволяющие обеспечить _**высокопроизводительную обработку пакетов**_ в обход ограничений ядра `Linux`. _Обход ядра_ (`kernel bypass`) возможен при _запуске программ_, **управляющих сетевой картой (`NIC`) в пользовательском режиме**. Поскольку обрботка сетевых пакетов идет в обход сетевого стэка `Linux`, то пользовательским программам приходится реализовывать сетевой стэк Linux, а также сталкиваться с ограничениями песочницы (нет возможности взаимодействовать с другими подсистемами ядра `Linux`). **`XDP` работает обратным образом** - _переносит работу пользовательских программ в режим ядра_.

Фактически `eBPF` - _**виртуальная машина**_, примером такой виртуальной машины является утилита `tcpdump`

#### 1.2 Ресурсы

* [BPF набор инструкций](https://github.com/Wissance/FpgaNetHXDP/wiki/BPF-instruction-set)
* [BPF коды операций](https://github.com/Wissance/FpgaNetHXDP/wiki/BPF-opcodes)
* [eBPF набор инструкций](https://github.com/Wissance/FpgaNetHXDP/wiki/eBPF-instruction-set)
* [eBPF коды операций](https://github.com/Wissance/FpgaNetHXDP/wiki/eBPF-opcodes)
* [Компиляция eBPF](https://github.com/Wissance/FpgaNetHXDP/wiki/%D0%9A%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D1%8F-eBPF-%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D1%8B)

### 2. XDP