Представим что нам нужна хранилка с N портами чтения и N портами записи. Создаем модуль ltv_multiport_ram:

```
module ltv_multiport_ram
#(parameter MEMD = 16, // глубина памяти (количество элементов)
  parameter DATAW = 32, // ширина элемента
  parameter nRPORTS = 2, // количество портов для чтения
  parameter nWPORTS = 2) // количество портов для записи
(
 input clk,  // клок
 input [nWPORTS - 1:0] WEnb , // включатели записи (по одному для каждого порта)
 input [`log2(MEMD) * nWPORTS-1:0] WAddr,  // адреса для записи (по одному для каждого порта)
 input [DATAW * nWPORTS - 1:0] WData,  // данные для записи (по одному элементу на адрес / порт)
 input [`log2(MEMD) * nRPORTS - 1:0] RAddr,  // адреса для чтения (по одному для каждого порта)
 output reg [DATAW * nRPORTS - 1:0] RData); // данные для чтения (по одному элементу на адрес / порт)
 endmodule
```

Создаем экземпляр:
```
ltv_multiport_ram
#(.MEMD (MEMD),
  .DATAW  (DATAW),
  .nRPORTS(nRPORTS),
  .nWPORTS(nWPORTS))
ltv_multiport_ram_i
(.clk(clk),
 .WEnb(WEnb),
 .WAddr(WAddr),
 .WData(WData),
 .RAddr(RAddr),
 .RData(RData));
```